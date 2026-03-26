# Issue #211 — WorkflowEngine.cs: Add `release-planning` Step and Update `open` Transitions

## Summary

This document covers the architectural plan for implementing Issue #211, a sub-task of #179 (Separate Triage from Dev Phase with Release Planner Role).

The changes are **narrowly scoped** to a single file: `Abo.Core/Core/WorkflowEngine.cs`, with **one important side-effect**: an existing integration test (`E2E_NativeWorkflowEngine_SimulatedProgression`) must be updated to remain green.

---

## Parent Context

See: [Wiki: issue-179-workflow-release-planner-role](issue-179-workflow-release-planner-role)

---

## File to Modify: `Abo.Core/Core/WorkflowEngine.cs`

### Current State

```csharp
"open" => new List<WorkflowTransition>
{
    new WorkflowTransition { ConditionName = "Reject or Duplicate", NextStepId = "invalid", ApplyState = issue => SetProject(issue, "requested") },
    new WorkflowTransition { ConditionName = "Must-have", NextStepId = "planned", ApplyState = issue => SetProject(issue, "release-current") },
    new WorkflowTransition { ConditionName = "Should-have", NextStepId = "planned", ApplyState = issue => SetProject(issue, "release-next") },
    new WorkflowTransition { ConditionName = "Backlog", NextStepId = "planned", ApplyState = issue => SetProject(issue, "planned") }
},
```

The `GetStepInfo` switch does not have a `"release-planning"` case. The `GetTransitions` switch does not have a `"release-planning"` case.

### Required Changes

#### A) `GetStepInfo` — add `release-planning` entry

Add after the `"open"` case (or anywhere in the switch — order is arbitrary):

```csharp
"release-planning" => new ProcessStepInfo { 
    StepId = "release-planning", 
    StepName = "Release Planning", 
    RequiredRole = "Role_Releaseplanner" 
},
```

#### B) `GetTransitions("open")` — replace 4 transitions with 2

Replace the 4-entry `"open"` block with:

```csharp
"open" => new List<WorkflowTransition>
{
    new WorkflowTransition { ConditionName = "Reject or Duplicate", NextStepId = "invalid", ApplyState = issue => SetProject(issue, "requested") },
    new WorkflowTransition { ConditionName = "Triage OK", NextStepId = "release-planning", ApplyState = issue => SetProject(issue, "planned") }
},
```

#### C) `GetTransitions` — add new `release-planning` case

Add after the `"open"` case:

```csharp
"release-planning" => new List<WorkflowTransition>
{
    new WorkflowTransition { ConditionName = "Assign to current release", NextStepId = "planned", ApplyState = issue => SetProject(issue, "release-current") },
    new WorkflowTransition { ConditionName = "Assign to next release", NextStepId = "planned", ApplyState = issue => SetProject(issue, "release-next") },
    new WorkflowTransition { ConditionName = "Defer to backlog", NextStepId = "planned", ApplyState = issue => SetProject(issue, "planned") }
},
```

---

## ⚠️ Integration Test Impact — CRITICAL

File: `Abo.Tests/GitHubIssueTrackerConnectorIntegrationTests.cs`

The test `E2E_NativeWorkflowEngine_SimulatedProgression` (line ~134) currently does:

```csharp
var t1 = Abo.Core.WorkflowEngine.GetTransitions(currentIssue.StepId)
    .First(t => t.NextStepId == "planned" && t.ConditionName == "Backlog");
```

**After the `open` transition changes, `"Backlog"` no longer exists in `GetTransitions("open")`.**  
This `.First(...)` call will throw an `InvalidOperationException` — **the integration test will break**.

### Fix Required

The test must be updated to use the new two-step flow:

1. Transition from `open` → `release-planning` using `"Triage OK"`
2. Transition from `release-planning` → `planned` using `"Defer to backlog"` (or `"Assign to current release"`)

**Updated test step (replacing the old `t1` block):**

```csharp
// Step 1a: open -> release-planning (Triage OK)
currentIssue.StepId = "open";
currentIssue.Project = "requested";
var triage = Abo.Core.WorkflowEngine.GetTransitions(currentIssue.StepId)
    .First(t => t.ConditionName == "Triage OK");
triage.ApplyState?.Invoke(currentIssue); // sets Project = "planned"
var updatedTriage = await _connector.UpdateIssueAsync(currentIssue.Id, project: currentIssue.Project, stepId: triage.NextStepId); // stepId = "release-planning"
Assert.NotNull(updatedTriage);
currentIssue.StepId = triage.NextStepId;
await Task.Delay(2000);

// Step 1b: release-planning -> planned (Defer to backlog)
var t1 = Abo.Core.WorkflowEngine.GetTransitions(currentIssue.StepId)
    .First(t => t.NextStepId == "planned" && t.ConditionName == "Defer to backlog");
t1.ApplyState?.Invoke(currentIssue); // sets Project = "planned"
var updated1 = await _connector.UpdateIssueAsync(currentIssue.Id, project: currentIssue.Project, stepId: t1.NextStepId);
Assert.NotNull(updated1);
currentIssue.StepId = t1.NextStepId; // now "planned"
await Task.Delay(2000);

var verify1 = await _connector.GetIssueAsync(currentIssue.Id);
Assert.NotNull(verify1);
Assert.Equal("planned", verify1.Project);
Assert.Equal("planned", verify1.StepId);
```

> The rest of the test (steps 2–5: `planned → work → review → check → done`) is **unchanged**.

---

## Acceptance Criteria

| Criterion | Verification |
|---|---|
| `GetStepInfo("release-planning")` returns `Role_Releaseplanner` | Unit-testable inline check |
| `GetTransitions("open")` returns exactly 2 transitions: `Reject or Duplicate` and `Triage OK` | Count assert |
| `GetTransitions("release-planning")` returns 3 transitions with correct `ApplyState` project assignments | Verify `ConditionName`, `NextStepId`, and `ApplyState` side effects |
| All existing transitions (`planned`, `work`, `review`, `check`) remain unchanged | No change to those switch arms |
| Integration test `E2E_NativeWorkflowEngine_SimulatedProgression` updated and passes | Test run passes |
| `dotnet build` passes | CI/local build check |

---

## Summary of All Files to Touch

| File | Change Type | Description |
|---|---|---|
| `Abo.Core/Core/WorkflowEngine.cs` | **Modify** | Add `release-planning` to `GetStepInfo`; replace `open` transitions (4→2); add `release-planning` transitions |
| `Abo.Tests/GitHubIssueTrackerConnectorIntegrationTests.cs` | **Modify** | Update `E2E_NativeWorkflowEngine_SimulatedProgression` to use the new two-step `open → release-planning → planned` flow |

---

## Notes

- The `release-planning` step is the **insertion point** between triage (`open`) and the dev pipeline (`planned`).
- The `ResolveStepIdFallback` method does NOT need changes — it only special-cases `"requested"` project to `"open"` step. Issues at `release-planning` will have project `"planned"` and step `"release-planning"`, which is correctly recognized by `GetStepInfo`.
- All other workflow steps (`planned`, `work`, `review`, `check`, `done`, `invalid`, `waiting customer`) are untouched.

---

*Architect: Issue #211 | Ready for Developer implementation*
