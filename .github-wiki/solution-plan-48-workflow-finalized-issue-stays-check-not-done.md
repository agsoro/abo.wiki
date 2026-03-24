# Solution Plan — Issue #48: Finalized issue stays `check`, not updated to `done`

## Problem Summary

When a `SpecialistAgent` calls `complete_task` on an issue that is at the final `check` step, the GitHub Projects V2 board status remains stuck at `check` instead of transitioning to `done`. The issue is correctly **closed** on GitHub but the project board column is wrong.

## Root Cause (Part 1 — `SpecialistAgent.cs`) — **Already Fixed**

**File:** `Abo.Pm/Agents/SpecialistAgent.cs`  
**Method:** `HandleCompleteTaskAsync`

In the `reachedEndEvent = true` branch, the call to `UpdateIssueAsync` was omitting the `stepId` parameter. This has already been corrected — both branches now pass `stepId: nextStepInfo.StepId`.

**Current code (verified fixed):**
```csharp
// Non-end-event branch
await _currentIssueTracker.UpdateIssueAsync(
    _currentIssueId,
    state: "open",
    labels: updatedLabels.ToArray(),
    project: _currentIssue.Project,
    stepId: nextStepInfo.StepId  // ✅ already correct
);

// End-event branch (was buggy, now fixed)
else
{
    await _currentIssueTracker.UpdateIssueAsync(
        _currentIssueId,
        state: "closed",
        labels: updatedLabels.ToArray(),
        project: _currentIssue.Project,
        stepId: nextStepInfo.StepId  // ✅ fixed
    );
}
```

## Remaining Blocking Issue — Failing Integration Test

After the `SpecialistAgent.cs` fix, `dotnet test` still fails with:

```
Assert.Equal() Failure: Strings differ
        ↓ (pos 0)
Expected: "requested"
Actual:   "open"
        ↑ (pos 0)
at Abo.Tests.GitHubIssueTrackerConnectorIntegrationTests.E2E_IssueLifecycle_Create_UpdateProjectStatus_Delete()
  in Abo.Tests\GitHubIssueTrackerConnectorIntegrationTests.cs:line 87
```

### Root Cause of Test Failure

The failing assertion is in **Chain 3** of the test:

```csharp
// 5. Chain 3: Restore to 'open'
await _connector.UpdateIssueAsync(createdIssue.Id, project: "requested", stepId: "open");
await Task.Delay(2000);
var verify3 = await _connector.GetIssueAsync(createdIssue.Id);
Assert.NotNull(verify3);

// As our ResolveStepIdFallback enforces requested states intrinsically:
if (!string.IsNullOrWhiteSpace(verify3.Project)) {
    Assert.Equal("requested", verify3.Project);
    Assert.Equal("requested", verify3.StepId);  // ❌ WRONG — actual is "open"
}
```

**Why this assertion is wrong:**

The test comment references `ResolveStepIdFallback`, but that function is a **logic helper used by consumers** (e.g., `ManagerAgent`, `Program.cs`) — it is **NOT** called inside `GetIssueAsync`. The connector's `GetIssueAsync` enriches issues via `EnrichIssuesWithProjectFieldsAsync`, which reads the **raw GitHub Projects V2 board status field name** directly from the API.

The call flow is:
1. `UpdateIssueAsync(..., project: "requested", stepId: "open")` → sets the GitHub Projects V2 board status column to `"open"`
2. `GetIssueAsync(...)` → reads back via `EnrichIssuesWithProjectFieldsAsync` → returns `StepId = "open"` (the actual board column)
3. Test asserts `StepId == "requested"` ← **incorrect expectation**

`ResolveStepIdFallback` only comes into play for callers that want normalized step logic — it is irrelevant to what the connector returns from the board.

The **correct behavior** is: after `UpdateIssueAsync(..., stepId: "open")`, `GetIssueAsync` returns `StepId = "open"`. The test assertion must reflect reality.

## Fix Required (Part 2)

**File:** `Abo.Tests/GitHubIssueTrackerConnectorIntegrationTests.cs`  
**Method:** `E2E_IssueLifecycle_Create_UpdateProjectStatus_Delete`  
**Line:** ~87

**Change:**
```csharp
// BEFORE (wrong):
Assert.Equal("requested", verify3.StepId);

// AFTER (correct):
Assert.Equal("open", verify3.StepId);
```

Also update the comment on the line above to be accurate:
```csharp
// As our connector reads the raw board status field, StepId reflects what was set via stepId parameter:
if (!string.IsNullOrWhiteSpace(verify3.Project)) {
    Assert.Equal("requested", verify3.Project);
    Assert.Equal("open", verify3.StepId);   // ✅ "open" was set via stepId on UpdateIssueAsync
}
```

## Complete Scope of Changes

| File | Action |
|---|---|
| `Abo.Pm/Agents/SpecialistAgent.cs` | ✅ Already fixed — `stepId: nextStepInfo.StepId` passed in `reachedEndEvent` branch |
| `Abo.Tests/GitHubIssueTrackerConnectorIntegrationTests.cs` | Fix line ~87: change `Assert.Equal("requested", verify3.StepId)` → `Assert.Equal("open", verify3.StepId)` |

## Verification

After the test fix:
1. `dotnet test` must pass with 0 failures
2. The `E2E_IssueLifecycle_Create_UpdateProjectStatus_Delete` test validates the full project-board lifecycle
3. Completing an issue through `check → done` sets board column to `done` (covered by `E2E_NativeWorkflowEngine_SimulatedProgression`)

## Risk

**Very low.** The test assertion was simply incorrect — it expected a value from a method (`ResolveStepIdFallback`) that is not actually called by `GetIssueAsync`. No production code changes required beyond what was already applied.
