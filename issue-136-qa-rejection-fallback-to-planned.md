# Issue #136 — QA Rejection Should Fall Back to `planned` Instead of `work`

## Summary

When a QA Engineer (`Role_QA`) rejects the solution in the `review` step, the workflow currently routes back to `work` (Developer). This issue changes that fallback to `planned` (Software Architect), ensuring rejected solutions are re-assessed architecturally before re-implementation.

## Rationale

Returning to `planned` on QA rejection means the Software Architect re-evaluates the approach before the Developer re-implements. This is appropriate when a solution is fundamentally flawed — not just missing minor fixes. It closes a gap in the process where a broken implementation could keep cycling between `work` and `review` without any architectural oversight.

## Scope

- **Small / isolated** — single line change in `WorkflowEngine.cs` + wiki documentation update.
- **No role changes** — `planned` already maps to `Role_Architect`.
- **No test changes** — the E2E integration test (`E2E_NativeWorkflowEngine_SimulatedProgression`) only covers the happy path (`review → check`); the rejection path is not tested.

---

## Files to Change

### 1. `Abo.Core/Core/WorkflowEngine.cs`

In the `GetTransitions("review")` switch case, change the rejection transition's `NextStepId` from `"work"` to `"planned"`:

**Before:**
```csharp
"review" => new List<WorkflowTransition>
{
    new WorkflowTransition { ConditionName = "Should the solution be rejected?", NextStepId = "work" },
    new WorkflowTransition { ConditionName = "Solution Accepted", NextStepId = "check" }
},
```

**After:**
```csharp
"review" => new List<WorkflowTransition>
{
    new WorkflowTransition { ConditionName = "Should the solution be rejected?", NextStepId = "planned" },
    new WorkflowTransition { ConditionName = "Solution Accepted", NextStepId = "check" }
},
```

### 2. `.github-wiki/workflows-overview.md`

In **Section 4 — QA Flow**, update the rejection transition description:

**Before:**
> - **Should the solution be rejected?** → Goes back to `work` (returns to the developer).

**After:**
> - **Should the solution be rejected?** → Goes back to `planned` (returns to the Architect for re-planning).

---

## Impact Analysis

| Area | Impact |
|---|---|
| `WorkflowEngine.cs` | One-line change: `NextStepId = "work"` → `"planned"` |
| `workflows-overview.md` | One sentence update in QA Flow section |
| Integration tests | No change needed — rejection path not covered by existing E2E test |
| Role definitions | No change — `planned` already uses `Role_Architect` |
| `SpecialistAgent` / `ManagerAgent` | No change — they resolve steps dynamically via `WorkflowEngine` |

---

## Notes for Developer

- The change is intentionally minimal. Do NOT add `ApplyState` to the rejection transition — the project label does not need to change when going from `review` back to `planned`.
- The `planned` step is handled by `Role_Architect`, which is correct per `GetStepInfo("planned")`.
- After the change, the full rejection cycle is: `review` → `planned` (Architect re-plans) → `work` (Developer re-implements) → `review` (QA re-tests).
