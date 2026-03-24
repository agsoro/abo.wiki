# Issue #131 — Issue-Level Locking: Prevent Parallel Agent Work

## Problem Statement

Two or more agent sessions can concurrently pick up the **same issue** and work on it simultaneously. This results in:

- Duplicate issue comments
- Conflicting file writes / double git commits
- Corrupted workflow state (e.g., both agents advance the step)

### The Race Condition Gap

The existing `CronjobAutoStartService._cycleSemaphore` only guards **cronjob-vs-cronjob** concurrency (one cron cycle at a time). It does **not** prevent:

- A `MattermostListenerService`-triggered `ManagerAgent` running in parallel with the cronjob-triggered `ManagerAgent`.
- Both calling `get_open_work` near-simultaneously, receiving the same issue, and both executing `delegate_task` for that issue.

---

## Solution Design

### Two-Layer Approach

#### Layer 1 — In-Memory Per-Issue Lock (Primary, Reliable)

A static `ConcurrentDictionary<string, SemaphoreSlim>` in `ManagerAgent`, keyed by `issueId`.

- When `HandleDelegateTaskAsync` is called for an issue, it attempts a **non-blocking** `WaitAsync(TimeSpan.Zero)` on the per-issue semaphore.
- If the semaphore is already held (another agent session is working on this issue), the method **immediately returns** a descriptive message without doing any work.
- The semaphore is released in a `finally` block after the specialist completes or fails.

This ensures that within a single process (which ABO is), only one agent can ever work on a given issue at a time.

#### Layer 2 — Step Re-Validation Before Specialist Start (Secondary, Best-Effort)

Before instantiating the `SpecialistAgent`, the issue is **re-fetched** from the issue tracker to confirm:

- The issue's current `stepId` still maps to the same `RequiredRole` that was determined when `delegate_task` was called.
- If the step has changed (because another agent already advanced it), delegation is aborted with a descriptive message.

This provides defense-in-depth for scenarios where the in-memory lock was not yet held (e.g., two fresh process restarts at the same moment — extremely rare but theoretically possible).

---

## Implementation

### File Modified: `Abo.Pm/Agents/ManagerAgent.cs`

#### 1. Add Static Lock Dictionary

```csharp
/// <summary>
/// Per-issue in-memory lock to prevent two agent sessions from working on the same issue simultaneously.
/// Keyed by issueId. Each entry is a SemaphoreSlim(1,1) — only one holder at a time.
/// </summary>
private static readonly ConcurrentDictionary<string, SemaphoreSlim> _issueWorkLocks = new();
```

#### 2. Acquire Lock at Start of `HandleDelegateTaskAsync`

```csharp
// Prevent parallel work on the same issue
var issueLock = _issueWorkLocks.GetOrAdd(issueId, _ => new SemaphoreSlim(1, 1));
if (!await issueLock.WaitAsync(TimeSpan.Zero))
{
    _logger.LogWarning($"Issue '{issueId}' is already being worked on by another agent session. Skipping.");
    return $"Issue '{issueId}' is currently being worked on by another agent session. Skipping to avoid parallel work.";
}

try
{
    // ... all existing delegation logic ...
}
finally
{
    issueLock.Release();
}
```

#### 3. Step Re-Validation After Issue Fetch

After fetching the issue and resolving the step/role (before instantiating `SpecialistAgent`), add:

```csharp
// Re-validate that the issue step hasn't changed since get_open_work was called
var freshStepId = Abo.Core.WorkflowEngine.ResolveStepIdFallback(targetIssue);
var freshStepInfo = Abo.Core.WorkflowEngine.GetStepInfo(freshStepId);

if (freshStepInfo == null || !string.Equals(freshStepInfo.RequiredRole, roleId, StringComparison.OrdinalIgnoreCase))
{
    return $"Issue '{issueId}' step state has changed (step: '{freshStepId}', role: '{freshStepInfo?.RequiredRole}'). " +
           $"Another agent may have already advanced this issue. Skipping delegation.";
}
```

---

## Design Decisions

### Why In-Memory Lock (Not GitHub Label Lock)?

| Approach | Pros | Cons |
|---|---|---|
| **In-memory `SemaphoreSlim`** | Zero latency, no external API calls, automatic cleanup on process exit | Only works within a single process |
| GitHub label "in-progress" | Survives restarts, visible externally | API latency + rate limits; still has a race window between read and write; stale labels if agent crashes |

Since ABO runs as a **single process**, the in-memory lock is the correct and complete solution. GitHub label locking would add API cost and complexity without meaningfully improving safety.

### Static vs. Instance-Level Lock Dictionary

The lock dictionary is **static** because `ManagerAgent` is registered as `Transient` (new instance per request). A static dictionary ensures all instances share the same locks, which is essential for the pattern to work.

---

## Scope

| File | Change Type |
|---|---|
| `Abo.Pm/Agents/ManagerAgent.cs` | Modify — add lock dict, acquire/release in `HandleDelegateTaskAsync`, add step re-validation |

No new files, interfaces, DI registrations, or configuration entries are required.

---

## Related

- Issue #132: Environment-level locking (broader scope, separate concern)
- `CronjobAutoStartService._cycleSemaphore`: Existing cronjob-only guard (complementary)
