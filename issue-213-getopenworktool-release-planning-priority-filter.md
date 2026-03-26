# Issue #213 — GetOpenWorkTool: Add `release-planning` Priority & `planned` Step Scoping Filter

## Overview

This page documents the architectural plan for implementing Issue #213, a sub-task of parent issue #179 (Separate Triage from Dev Phase with Release Planner Role).

**Target File**: `Abo.Pm/Tools/GetOpenWorkTool.cs`

**See also**: [issue-179-workflow-release-planner-role](issue-179-workflow-release-planner-role.md)

---

## Current State

The current `GetOpenWorkTool.cs` has the following relevant code:

### Current `GetStepPriority`
```csharp
private static int GetStepPriority(string stepId) => stepId.ToLower() switch
{
    "open"    => 0,
    "review"  => 1,
    "check"   => 2,
    "work"    => 3,
    "planned" => 4,
    _         => 5
};
```

### Current Priority Banner Text
```csharp
output.AppendLine("> ⚠️ **PRIORITY RULE**: Pick the first listed issue. Issues are sorted: `open` > `review` > `check` > `work` > `planned`.");
output.AppendLine("> Always process open (newly triaged) issues first. Among in-progress issues, prefer those closest to completion: review first, then check, work, planned.");
```

### Current Priority Label Mapping
```csharp
var priorityLabel = priority switch
{
    0 => "🔴 Highest — New Request (open)",
    1 => "🟠 High — In QA Review (almost done)",
    2 => "🟡 Medium-High — Awaiting Release Documentation",
    3 => "🟡 Medium — In Development",
    4 => "🟢 Low — Planned (not yet in dev)",
    _ => "⚪ Unknown"
};
```

**No scoping filter** for the `planned` step currently exists. All `planned` issues are surfaced regardless of their project.

---

## Required Changes

### A) Update `GetStepPriority`

Insert `release-planning` at priority `1`, shifting all others up by 1:

```csharp
private static int GetStepPriority(string stepId) => stepId.ToLower() switch
{
    "open"             => 0,
    "release-planning" => 1,   // ← NEW
    "review"           => 2,
    "check"            => 3,
    "work"             => 4,
    "planned"          => 5,
    _                  => 6
};
```

### B) Add Scoping Filter for `planned` Step

This filter must be applied **before** the `blockedIssueIds` filter in `ExecuteAsync`. Insert it after `activeIssues` is populated but before the existing `OrderBy` + `blockedIssueIds` filter chain.

```csharp
// Filter: For 'planned' step, only surface issues with project = 'release-current'
// Issues with project 'planned' or 'release-next' at 'planned' step are deferred/backlog.
activeIssues = activeIssues
    .Where(i =>
    {
        var step = Abo.Core.WorkflowEngine.ResolveStepIdFallback(i).ToLower();
        if (step == "planned")
            return string.Equals(i.Project, "release-current", StringComparison.OrdinalIgnoreCase);
        return true; // all other steps are always surfaced
    })
    .ToList();
```

> **Placement**: Insert this block after the `childrenByParentId` / `blockedIssueIds` computation section but **before** the line:
> ```csharp
> activeIssues = activeIssues
>     .Where(i => !blockedIssueIds.Contains(i.Id))
>     .OrderBy(...)
> ```

### C) Update Priority Rule Banner Text

Replace the two existing `output.AppendLine` banner lines with:

```csharp
output.AppendLine("> ⚠️ **PRIORITY RULE**: Pick the first listed issue. Issues are sorted: `open` > `release-planning` > `review` > `check` > `work` > `planned` (release-current only).");
output.AppendLine("> Always process open (newly triaged) issues first, then release-planning. Among in-progress issues, prefer those closest to completion: review first, then check, work, planned.");
```

### D) Update Priority Label Mapping

Replace the existing `priorityLabel` switch with:

```csharp
var priorityLabel = priority switch
{
    0 => "🔴 Highest — New Request (open)",
    1 => "🟠 High — Awaiting Release Planning",
    2 => "🟡 Medium-High — In QA Review (almost done)",
    3 => "🟡 Medium — Awaiting Release Documentation",
    4 => "🟢 Medium-Low — In Development",
    5 => "🟢 Low — Planned (release-current, not yet in dev)",
    _ => "⚪ Unknown"
};
```

---

## Placement Map in `ExecuteAsync`

Here is the logical order of operations in `ExecuteAsync` after the changes:

1. Load environments & collect `activeIssues` from all trackers ✅ (unchanged)
2. Early exit if no issues ✅ (unchanged)
3. Build `childrenByParentId` map ✅ (unchanged)
4. Compute `blockedIssueIds` ✅ (unchanged)
5. **[NEW — Change B]** Apply `planned` step scoping filter (filter out non-`release-current` planned issues)
6. Apply `blockedIssueIds` filter + `OrderBy(GetStepPriority)` ✅ (unchanged logic, updated priorities via Change A)
7. Early exit if nothing left ✅ (unchanged)
8. Build output — banner text **[Change C]**, per-issue priority labels **[Change D]**

---

## Acceptance Criteria

| Criterion | Expected |
|---|---|
| `GetStepPriority("release-planning")` | returns `1` |
| `GetStepPriority("review")` | returns `2` (shifted from `1`) |
| `GetStepPriority("check")` | returns `3` (shifted from `2`) |
| `GetStepPriority("work")` | returns `4` (shifted from `3`) |
| `GetStepPriority("planned")` | returns `5` (shifted from `4`) |
| Issues at `planned` step with `release-next` project | NOT shown in output |
| Issues at `planned` step with `planned` project | NOT shown in output |
| Issues at `planned` step with `release-current` project | Shown in output |
| Issues at `release-planning` step | Always shown (regardless of project) |
| `dotnet build` | Passes without errors |

---

## Dependencies

- **WorkflowEngine.cs** must already recognize `release-planning` as a valid step (Issue #211). Verify `Abo.Core.WorkflowEngine.ResolveStepIdFallback(i)` can return `"release-planning"` for issues at that step.
- `IssueRecord.Project` property must be populated (it is, as confirmed by existing project checks in the codebase).

---

## Notes

- The `release-planning` step issues are **always surfaced** regardless of project value — they are waiting to be assigned a release bucket and are actively actionable by the Release Planner.
- The scoping filter is a one-line conditional on `step == "planned"` — it does not affect any other step.
- No new dependencies or interfaces are introduced by these changes.
- All changes are contained within `GetOpenWorkTool.cs` — single file modification.

---

*Architect: Issue #213 | Part of parent #179*
