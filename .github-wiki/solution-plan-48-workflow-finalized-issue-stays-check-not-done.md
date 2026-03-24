# Solution Plan — Issue #48: Finalized issue stays `check`, not updated to `done`

## Problem Summary

When a `SpecialistAgent` calls `complete_task` on an issue that is at the final `check` step, the GitHub Projects V2 board status remains stuck at `check` instead of transitioning to `done`. The issue is correctly **closed** on GitHub but the project board column is wrong.

## Root Cause

**File:** `Abo.Pm/Agents/SpecialistAgent.cs`  
**Method:** `HandleCompleteTaskAsync` (around line 348–354)

In the `reachedEndEvent = true` branch (when `nextStepInfo.StepId` is `"done"` or `"invalid"`), the call to `UpdateIssueAsync` **omits the `stepId` parameter**:

```csharp
// BUGGY — end-event branch (current code)
else
{
    await _currentIssueTracker.UpdateIssueAsync(
        _currentIssueId,
        state: "closed",
        labels: updatedLabels.ToArray(),
        project: _currentIssue.Project
        // ❌ stepId NOT passed
    );
}
```

Inside `GitHubIssueTrackerConnector.UpdateIssueAsync` (`Abo.Core/Integrations/GitHub/GitHubIssueTrackerConnector.cs`, line 222–223):

```csharp
if (stepId != null) {
    record.StepId = stepId;   // Only updates StepId when stepId is provided
}
await SyncProjectV2Async(record);
```

Because `stepId` is `null`, `record.StepId` keeps the old enriched value from the board (i.e., `"check"`), and `SyncProjectV2Async` uses `"check"` — so the board column is never changed.

The non-end-event branch (line 348) already passes `stepId: nextStepInfo.StepId` correctly.

## Fix

**File:** `Abo.Pm/Agents/SpecialistAgent.cs`

Add `stepId: nextStepInfo.StepId` to the `reachedEndEvent` branch of `UpdateIssueAsync`:

```csharp
// FIXED — end-event branch
else
{
    await _currentIssueTracker.UpdateIssueAsync(
        _currentIssueId,
        state: "closed",
        labels: updatedLabels.ToArray(),
        project: _currentIssue.Project,
        stepId: nextStepInfo.StepId   // ✅ Pass "done" or "invalid" so board status is updated
    );
}
```

## Scope

| File | Change |
|---|---|
| `Abo.Pm/Agents/SpecialistAgent.cs` | Add `stepId: nextStepInfo.StepId` to the `reachedEndEvent` branch of `UpdateIssueAsync` |

**No other files need changes.** `GitHubIssueTrackerConnector.UpdateIssueAsync` and `SyncProjectV2Async` already handle `stepId` correctly when it is provided.

## Verification

After the fix, completing an issue through the `check → done` (or `check → invalid`) transition must result in:
1. GitHub issue state = `closed` ✅ (already works)
2. GitHub Projects V2 board column = `done` (or `invalid`) ✅ (was broken, now fixed)

## Risk

**Very low.** Single-line addition using an already-existing parameter with proven handling on the non-end-event path.
