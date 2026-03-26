# Issue #214 — Release Completion Mattermost Alert

## Overview

This document details the architectural plan for implementing the release completion Mattermost alert, a sub-task of [#179 — Workflow: Separate Triage from Dev Phase with Release Planner Role](issue-179-workflow-release-planner-role.md).

When the **last open `release-current` issue** transitions to `done`, the system sends a Mattermost DM to the CEO alerting them that the current release is ready to ship.

---

## Scope

Three files require changes:

| File | Change Type | Summary |
|---|---|---|
| `Abo.Pm/Agents/SpecialistAgent.cs` | Feature | Add optional `MattermostClient?` + `MattermostOptions?` constructor params; add `TryNotifyReleaseCompletionAsync()` private method; call it in `HandleCompleteTaskAsync` |
| `Abo.Pm/Agents/ManagerAgent.cs` | Feature + Text | Inject `MattermostClient` + `IOptions<MattermostOptions>`; pass them to `SpecialistAgent`; update `SystemPrompt` PRIORITY RULE to include `release-planning` |
| `Abo.Pm/Services/CronjobAutoStartService.cs` | Text | Update `initialMessage` to include `release-planning` priority instruction |

---

## Architecture

### Why Post-Transition Hook (Not Cronjob)?

The release completion check is implemented as a **post-transition hook inside `HandleCompleteTaskAsync`** rather than a separate cronjob, because:
- It fires immediately when the last issue closes — no polling delay.
- It only triggers at the right moment (issue completing, not on a schedule).
- Failure is non-blocking and does not affect the issue close flow.

### `MattermostClient` Injection Pattern

`SpecialistAgent` is constructed with `new` inside `ManagerAgent.HandleDelegateTaskAsync`, not via DI. This is the same pattern already used for `IXpectoLiveWikiClient`. The solution follows the same approach:
- Add optional `MattermostClient?` and `MattermostOptions?` parameters to `SpecialistAgent`'s constructor (with `= null` defaults to maintain backward compatibility).
- Inject `MattermostClient` and `IOptions<MattermostOptions>` into `ManagerAgent`'s constructor and pass them through when constructing `SpecialistAgent`.
- `MattermostClient` is already registered in DI via `AddHttpClient<MattermostClient>()` in `Program.cs` — **no `Program.cs` changes needed**.

---

## Detailed Changes

### 1. `Abo.Pm/Agents/SpecialistAgent.cs`

#### A) New `using` statements

Add at the top (if not already present):
```csharp
using Abo.Integrations.Mattermost;
using Microsoft.Extensions.Options;
```

#### B) New private fields

```csharp
private readonly MattermostClient? _mattermostClient;
private readonly MattermostOptions? _mattermostOptions;
```

#### C) Updated constructor signature

```csharp
public SpecialistAgent(
    IEnumerable<IAboTool> globalTools,
    string roleTitle,
    string systemPrompt,
    List<string> allowedTools,
    IConfiguration configuration,
    string issueId,
    IXpectoLiveWikiClient? wikiClient = null,
    MattermostClient? mattermostClient = null,   // ← NEW
    MattermostOptions? mattermostOptions = null  // ← NEW
)
```

Assign in constructor body:
```csharp
_mattermostClient = mattermostClient;
_mattermostOptions = mattermostOptions;
```

#### D) Call in `HandleCompleteTaskAsync`

**IMPORTANT**: The call to `TryNotifyReleaseCompletionAsync()` MUST happen **before** the cleanup block that nulls `_currentIssueTracker`. Insert after the consumption stats block but before the cleanup:

```csharp
// Post-completion: check if all release-current issues are done → alert CEO
if (reachedEndEvent && string.Equals(nextStepInfo.StepId, "done", StringComparison.OrdinalIgnoreCase))
{
    await TryNotifyReleaseCompletionAsync();
}

// --- cleanup block starts here ---
var completedIssueId = _currentIssueId;
_currentIssueId = null;
_currentWorkspace = null;
_currentIssueTracker = null;   // ← must not be null yet when TryNotify runs
_currentIssue = null;
_connectorTools.Clear();
```

#### E) New private method `TryNotifyReleaseCompletionAsync`

```csharp
private async Task TryNotifyReleaseCompletionAsync()
{
    if (_mattermostClient == null || _mattermostOptions == null ||
        string.IsNullOrWhiteSpace(_mattermostOptions.CeoUserName)) return;

    if (_currentIssueTracker == null) return;

    try
    {
        var allIssues = await _currentIssueTracker.ListIssuesAsync(state: "open");
        var releaseCurrentIssues = allIssues
            .Where(i => string.Equals(i.Project, "release-current", StringComparison.OrdinalIgnoreCase))
            .ToList();

        // If there are no open release-current issues (all done or none exist),
        // also check for any that are closed/done to verify a release was in progress
        if (!releaseCurrentIssues.Any())
        {
            // Get all issues (including closed) to verify there was at least one release-current issue
            var allIssuesIncludingClosed = await _currentIssueTracker.ListIssuesAsync();
            var anyReleaseCurrent = allIssuesIncludingClosed
                .Any(i => string.Equals(i.Project, "release-current", StringComparison.OrdinalIgnoreCase));

            if (anyReleaseCurrent)
            {
                var message = "🚀 **Release Ready!**\n\nAll `release-current` issues are now in `done` state. The current release is ready to ship!";
                await _mattermostClient.SendDirectMessageAsync(_mattermostOptions.CeoUserName, message);
            }
        }
    }
    catch (Exception ex)
    {
        // Non-blocking: log but don't fail the completion
        _ = ex;
    }
}
```

> **Note**: `ListIssuesAsync()` with no state filter returns ALL issues (open + closed) for the GitHub connector, as confirmed by reviewing the implementation.

---

### 2. `Abo.Pm/Agents/ManagerAgent.cs`

#### A) New `using` statement

```csharp
using Microsoft.Extensions.Options;
```

> `Abo.Integrations.Mattermost` may already be imported — verify at implementation time.

#### B) New private fields

```csharp
private readonly MattermostClient _mattermostClient;
private readonly IOptions<MattermostOptions> _mattermostOptionsWrapper;
```

#### C) Updated constructor signature

```csharp
public ManagerAgent(
    IEnumerable<IAboTool> globalTools,
    Orchestrator orchestrator,
    IConfiguration configuration,
    ILogger<ManagerAgent> logger,
    IXpectoLiveWikiClient wikiClient,
    MattermostClient mattermostClient,            // ← NEW
    IOptions<MattermostOptions> mattermostOptions // ← NEW
)
```

Assign in constructor body:
```csharp
_mattermostClient = mattermostClient;
_mattermostOptionsWrapper = mattermostOptions;
```

#### D) Updated `SystemPrompt` — PRIORITY RULE

Replace the existing `PRIORITY RULE` line:

```csharp
"- **PRIORITY RULE**: Process all `open` issues first. Then all `release-planning` issues. " +
"When no `open` or `release-planning` issues remain, pick the in-progress issue closest to completion: " +
"prefer `review` over `check` over `work` over `planned` (release-current only). " +
"The `get_open_work` tool returns issues sorted by priority — pick the first actionable one.";
```

#### E) Updated `SpecialistAgent` instantiation in `HandleDelegateTaskAsync`

```csharp
var specialist = new SpecialistAgent(
    _globalTools,
    role.Title,
    role.SystemPrompt,
    role.AllowedTools,
    _configuration,
    issueId,
    _wikiClient,
    _mattermostClient,              // ← NEW
    _mattermostOptionsWrapper.Value // ← NEW
);
```

---

### 3. `Abo.Pm/Services/CronjobAutoStartService.cs`

#### Updated `initialMessage` in `RunCycleAsync`

Replace the existing `initialMessage` string:

```csharp
var initialMessage =
    "Start working on open issues now. " +
    "IMPORTANT: Prioritize newly triaged issues (step: 'open') first, then 'release-planning' issues second. " +
    "When no 'open' or 'release-planning' issues remain, pick the in-progress issue closest to completion: prefer 'review' > 'check' > 'work' > 'planned' (release-current only). " +
    "Pick the highest-priority issue from `get_open_work` and delegate it.";
```

---

## Acceptance Criteria

| Criterion | Details |
|---|---|
| **Release completion alert fires** | When the last open `release-current` issue transitions to `done`, a Mattermost DM is sent to the CEO |
| **No alert for empty bucket** | If there are zero `release-current` issues (no release in progress), no alert is sent |
| **Non-blocking failure** | A failure in `TryNotifyReleaseCompletionAsync` does NOT block or fail the issue completion |
| **Backward compatibility** | `SpecialistAgent` constructor optional params preserve existing call sites |
| **`ManagerAgent` DI** | `ManagerAgent` compiles with new `MattermostClient` + `IOptions<MattermostOptions>` params; auto-resolved by DI |
| **Build passes** | `dotnet build` passes without errors or warnings |

---

## DI Registration (No Changes Required)

Both `MattermostClient` and `MattermostOptions` are already registered in `Program.cs`:

```csharp
builder.Services.Configure<MattermostOptions>(builder.Configuration.GetSection("Integrations:Mattermost"));
builder.Services.AddHttpClient<MattermostClient>();
```

`ManagerAgent` is registered as `Transient`, so adding constructor parameters that are already DI-registered requires no `Program.cs` changes — ASP.NET Core's DI container will auto-resolve them.

---

## Edge Cases & Constraints

| Scenario | Handling |
|---|---|
| `MattermostClient` not configured (BotToken/BaseUrl empty) | `MattermostClient.SendDirectMessageAsync` already handles gracefully (logs warning, returns false) |
| Issue transitions to `invalid` (not `done`) | Hook only fires for `done` — `invalid` closures do not trigger notification |
| Multiple issues closing in rapid succession | Each triggers `TryNotifyReleaseCompletionAsync`; only the one that closes the last remaining open issue will result in an empty open bucket, triggering the DM |
| Race condition (two issues close simultaneously) | Both trigger a DM since both see 0 open issues. This is an acceptable edge case — a duplicate notification is better than missing one. Future improvement: deduplication with a semaphore or timestamp check. |
| `_currentIssueTracker` is null at call time | Early return guard at top of `TryNotifyReleaseCompletionAsync` |
| `CeoUserName` not configured | Early return guard at top of `TryNotifyReleaseCompletionAsync` |

---

## Implementation Notes for Developer

1. The `TryNotifyReleaseCompletionAsync` call in `HandleCompleteTaskAsync` must be inserted **before** the `_currentIssueTracker = null` cleanup line.
2. `ListIssuesAsync()` with no arguments returns all issues (open + closed) based on the current GitHub connector implementation.
3. `ListIssuesAsync(state: "open")` returns only open issues.
4. The `_ = ex;` suppression pattern in the catch block is the existing pattern in this codebase — follow it.
5. After adding `MattermostClient` to `ManagerAgent`'s constructor, verify the DI container resolves it correctly by running `dotnet build` and a quick smoke test if possible.

---

*Architect: Issue #214 | Part of #179*
