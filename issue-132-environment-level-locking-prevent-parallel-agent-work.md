# Issue #132 — Environment-Level Locking: Prevent Parallel Agent Work on the Same Environment

## Problem Statement

Two or more agent sessions can concurrently target issues belonging to the **same environment** (e.g., both working in `C:\src\agsoro\abo`). This results in:

- Concurrent git workspace writes → conflicting commits, merge conflicts, corrupted git state
- Competing file writes to the same directory tree
- Interleaved workflow updates / duplicate PRs

### The Gap

The existing guards do **not** fully prevent this:

| Guard | What it protects | Gap |
|---|---|---|
| `CronjobAutoStartService._cycleSemaphore` | Cronjob-vs-cronjob concurrency | Does not guard Mattermost-triggered agents |
| Issue #131 `_issueWorkLocks` | Two agents on the **same issue** | Does not guard two agents on **different issues in the same environment** |
| _(new — this issue)_ | Two agents on the **same environment** | — |

The real risk: a `MattermostListenerService`-triggered `ManagerAgent` and a `CronjobAutoStartService`-triggered `ManagerAgent` can run near-simultaneously, pick up two **different** open issues that both belong to the same environment (e.g., `abo`), and both invoke `SpecialistAgent` concurrently — both writing to the same git workspace directory.

---

## Solution Design

### Single Layer: In-Memory Per-Environment Lock in `ManagerAgent.HandleDelegateTaskAsync`

A static `ConcurrentDictionary<string, SemaphoreSlim>` in `ManagerAgent`, keyed by **environment name** (`env.Name`).

**Flow:**
1. `HandleDelegateTaskAsync` resolves the issue across configured environments (already done today).
2. **NEW**: Also capture the matched `ConnectorEnvironment` (`targetEnv`) during that lookup.
3. **NEW**: Acquire the per-environment semaphore (non-blocking `WaitAsync(TimeSpan.Zero)`) keyed by `targetEnv.Name`.
4. If the semaphore is already held → immediately return a descriptive skip message (no blocking, no work done).
5. All existing delegation logic (specialist instantiation, `InitializeWorkspaceAsync`, `RunAgentLoopAsync`) runs inside the `try` block.
6. `finally` block releases the environment semaphore unconditionally.

---

## Implementation

### File Modified: `Abo.Pm/Agents/ManagerAgent.cs`

Only **one file** needs to change. No new files, interfaces, DI registrations, or configuration entries are needed.

---

#### Change 1 — Add `using` Directive (if not already present)

```csharp
using System.Collections.Concurrent;
```

---

#### Change 2 — Add Static Environment Lock Dictionary

Add after the existing class declaration (alongside any other static fields added by issue #131):

```csharp
/// <summary>
/// Per-environment in-memory lock to prevent two agent sessions from concurrently operating
/// on the same git workspace / environment directory.
/// Keyed by environment name (env.Name). Each entry is a SemaphoreSlim(1,1).
/// Static because ManagerAgent is Transient — all instances must share the same locks.
/// </summary>
private static readonly ConcurrentDictionary<string, SemaphoreSlim> _envWorkLocks = new();
```

---

#### Change 3 — Capture `targetEnv` During Issue Lookup in `HandleDelegateTaskAsync`

The existing issue-lookup loop already finds `targetIssue` but discards the matched `ConnectorEnvironment`. Extend it to also capture the matched environment.

**Find this existing pattern in `HandleDelegateTaskAsync`:**

```csharp
Abo.Contracts.Models.IssueRecord? targetIssue = null;
foreach (var env in envs.Where(e => e.IssueTracker != null))
{
    // ... tracker creation ...
    if (tracker != null)
    {
        try
        {
            var issue = await tracker.GetIssueAsync(issueId);
            if (issue != null)
            {
                targetIssue = issue;
                break;
            }
        }
        catch { /* Ignore */ }
    }
}
```

**Replace with:**

```csharp
Abo.Contracts.Models.IssueRecord? targetIssue = null;
Abo.Core.Connectors.ConnectorEnvironment? targetEnv = null;
foreach (var env in envs.Where(e => e.IssueTracker != null))
{
    // ... tracker creation (unchanged) ...
    if (tracker != null)
    {
        try
        {
            var issue = await tracker.GetIssueAsync(issueId);
            if (issue != null)
            {
                targetIssue = issue;
                targetEnv = env;   // <-- NEW: capture matching environment
                break;
            }
        }
        catch { /* Ignore */ }
    }
}
```

---

#### Change 4 — Acquire Environment Lock Before Specialist Start

After the existing `if (targetIssue == null) return ...` guard and after the role/step resolution (but before `new SpecialistAgent(...)`), add the environment lock acquisition:

```csharp
// Guard: prevent parallel work on the same environment (git workspace)
// targetEnv is guaranteed non-null here because targetIssue != null implies a match was found.
var envName = targetEnv!.Name;
var envLock = _envWorkLocks.GetOrAdd(envName, _ => new SemaphoreSlim(1, 1));
if (!await envLock.WaitAsync(TimeSpan.Zero))
{
    _logger.LogWarning($"Environment '{envName}' is currently busy with another agent session. Skipping issue '{issueId}'.");
    return $"Environment '{envName}' is currently busy — skipping issue '{issueId}' to avoid parallel workspace conflicts.";
}

try
{
    // Instantiate SpecialistAgent
    var specialist = new SpecialistAgent(...);
    var initResult = await specialist.InitializeWorkspaceAsync();
    if (initResult.StartsWith("Error")) return $"Task delegation failed during environment setup: {initResult}";

    // ... existing RunAgentLoopAsync call and [TERMINATE_MANAGER_LOOP] return ...
}
finally
{
    envLock.Release();
}
```

> **Important:** The existing `try/catch` block wrapping the entire `HandleDelegateTaskAsync` body must be restructured so that:
> - The outer `try/catch` still catches top-level parse errors (e.g., `issueId` missing).
> - The environment lock `try/finally` lives **inside** the outer `try/catch`, after `targetEnv` is resolved.

---

### Full Structural View of `HandleDelegateTaskAsync` After Changes

```csharp
private async Task<string> HandleDelegateTaskAsync(string argsJson)
{
    try
    {
        // 1. Parse args
        var args = JsonSerializer.Deserialize<Dictionary<string, string>>(argsJson);
        if (args == null || !args.TryGetValue("issueId", out var issueId))
            return "Error: issueId is required.";

        // (Issue #131) Per-issue lock
        var issueLock = _issueWorkLocks.GetOrAdd(issueId, _ => new SemaphoreSlim(1, 1));
        if (!await issueLock.WaitAsync(TimeSpan.Zero))
        {
            _logger.LogWarning($"Issue '{issueId}' is already being worked on by another agent session. Skipping.");
            return $"Issue '{issueId}' is currently being worked on by another agent session. Skipping to avoid parallel work.";
        }

        try
        {
            // 2. Load environments file
            // ... (unchanged) ...

            // 3. Find issue across environments (now also captures targetEnv)
            Abo.Contracts.Models.IssueRecord? targetIssue = null;
            Abo.Core.Connectors.ConnectorEnvironment? targetEnv = null;
            foreach (var env in envs.Where(e => e.IssueTracker != null))
            {
                // ... tracker creation (unchanged) ...
                if (tracker != null)
                {
                    try
                    {
                        var issue = await tracker.GetIssueAsync(issueId);
                        if (issue != null)
                        {
                            targetIssue = issue;
                            targetEnv = env;  // <-- NEW
                            break;
                        }
                    }
                    catch { /* Ignore */ }
                }
            }

            if (targetIssue == null) return $"Error: Issue '{issueId}' not found.";

            // 4. Resolve step / role (unchanged)
            var stepId = Abo.Core.WorkflowEngine.ResolveStepIdFallback(targetIssue);
            var stepInfo = Abo.Core.WorkflowEngine.GetStepInfo(stepId);
            if (stepInfo == null || string.IsNullOrWhiteSpace(stepInfo.RequiredRole))
                return $"Error: Could not determine RequiredRole for step '{stepId}'.";
            var roleId = stepInfo.RequiredRole;
            var roles = Abo.Core.Core.AvailableRoles.AllRoles;
            var role = roles?.FirstOrDefault(r => r.RoleId.Equals(roleId, StringComparison.OrdinalIgnoreCase));
            if (role == null) return $"Error: Role '{roleId}' not found.";

            // 5. (Issue #131) Step re-validation (optional, best-effort secondary guard)
            //    Already designed in issue #131 architecture plan — insert here if implemented.

            // 6. (Issue #132) Per-environment lock
            var envName = targetEnv!.Name;
            var envLock = _envWorkLocks.GetOrAdd(envName, _ => new SemaphoreSlim(1, 1));
            if (!await envLock.WaitAsync(TimeSpan.Zero))
            {
                _logger.LogWarning($"Environment '{envName}' is currently busy with another agent session. Skipping issue '{issueId}'.");
                return $"Environment '{envName}' is currently busy — skipping issue '{issueId}' to avoid parallel workspace conflicts.";
            }

            try
            {
                // 7. Instantiate and run SpecialistAgent (unchanged logic)
                var specialist = new SpecialistAgent(_globalTools, role.Title, role.SystemPrompt, role.AllowedTools, _configuration, issueId, _wikiClient);
                var initResult = await specialist.InitializeWorkspaceAsync();
                if (initResult.StartsWith("Error")) return $"Task delegation failed during environment setup: {initResult}";

                _logger.LogInformation($"Manager delegating task to SpecialistAgent ({role.Title}) for issue {issueId}.");

                var subSessionId = $"sub-{Guid.NewGuid():N}";
                var result = await _orchestrator.RunAgentLoopAsync(specialist, $"Issue ID: {issueId}", subSessionId, "ManagerAgent", issueId: issueId);

                return $"[TERMINATE_MANAGER_LOOP] Specialist output:\n{result}";
            }
            finally
            {
                envLock.Release();   // always release env lock
            }
        }
        finally
        {
            issueLock.Release();     // always release issue lock
        }
    }
    catch (Exception ex)
    {
        _logger.LogError(ex, "Error delegating task.");
        return $"Error delegating task: {ex.Message}";
    }
}
```

> **Note on lock ordering:** Issue lock is acquired first, environment lock second. This ordering must remain consistent to prevent deadlocks (there is only ever one lock of each type per call, so deadlock is not a practical concern here, but consistency is good practice).

---

## Design Decisions

### Lock Key: `env.Name` vs. `env.Dir`

| Key | Pros | Cons |
|---|---|---|
| `env.Name` (e.g., `"abo"`) | Stable, human-readable, always unique in `environments.json` | Relies on correct config; different env name with same dir would not be deduplicated |
| `env.Dir` (e.g., `C:\src\agsoro\abo`) | Directly maps to the physical resource being protected | Path normalization needed; case-sensitive on Linux |

**Decision: Use `env.Name`.**

Rationale:
- `env.Name` is already the canonical identifier used throughout the system (labels like `env: abo` use this).
- In practice, each environment name maps to a unique directory; no config should have two names pointing to the same dir.
- No path normalization edge cases.

### Why In-Memory Lock (Not File System Lock)?

Since ABO is a **single process**, an in-memory `SemaphoreSlim` is the correct and complete solution:
- Zero latency — no I/O
- Automatic cleanup when the process exits
- No stale-lock recovery needed

A file-based lock would add complexity without benefit in a single-process architecture.

### Static vs. Instance-Level Lock Dictionary

`ManagerAgent` is registered as `Transient` in DI. A **static** dictionary ensures all instances share the same environment locks, which is essential for the guard to work correctly across concurrent DI-resolved instances.

---

## Interaction with Issue #131 (Issue-Level Lock)

These two locks are **complementary**, not redundant:

| Lock | Key | Prevents |
|---|---|---|
| `_issueWorkLocks` (Issue #131) | `issueId` | Two agents working on the same issue |
| `_envWorkLocks` (Issue #132) | `env.Name` | Two agents writing to the same git workspace concurrently |

**Lock acquisition order** in `HandleDelegateTaskAsync`:
1. Issue lock (from #131) — acquired first
2. Environment lock (from #132) — acquired second, after the issue is found and env is known

Both locks are released in `finally` blocks in reverse acquisition order (env first, then issue), ensuring proper cleanup.

---

## Scope

| File | Change Type |
|---|---|
| `Abo.Pm/Agents/ManagerAgent.cs` | Modify — add `_envWorkLocks` static field; extend issue-lookup to capture `targetEnv`; add env lock acquire/release around specialist instantiation and `RunAgentLoopAsync` |

No other files require modification.

---

## Acceptance Criteria

1. A static `ConcurrentDictionary<string, SemaphoreSlim> _envWorkLocks` exists in `ManagerAgent`.
2. `HandleDelegateTaskAsync` captures `targetEnv` during the issue-lookup loop.
3. Before instantiating `SpecialistAgent`, a non-blocking `WaitAsync(TimeSpan.Zero)` is attempted on the per-environment semaphore.
4. If the environment semaphore is held, a `LogWarning` is emitted and a descriptive skip message is returned immediately.
5. The environment semaphore is released in a `finally` block that wraps the specialist instantiation and `RunAgentLoopAsync` call.
6. Existing issue-lookup, step/role resolution, and specialist invocation logic is otherwise unchanged.
7. If issue #131's issue-level lock is implemented in the same file, the issue lock wraps the environment lock (issue lock is the outer `try/finally`; env lock is the inner `try/finally`).
8. The project builds without errors (`dotnet build`).

---

## Related

- **Issue #131**: Per-issue locking (wiki: `issue-131-issue-level-locking-prevent-parallel-agent-work.md`)
- **Issue #88**: Cronjob concurrency guard (`CronjobAutoStartService._cycleSemaphore`)
- `Abo.Pm/Agents/ManagerAgent.cs`: The only file to modify
