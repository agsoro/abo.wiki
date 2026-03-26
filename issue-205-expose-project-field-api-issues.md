# Technical Design: Expose `project` Field in `/api/issues` (Issue #205)

## Overview

Add the `Project = issue.Project` field to the anonymous object returned by the `GET /api/issues` endpoint in `Abo.Pm/Program.cs`. This is a **prerequisite for issue #206** (environment dashboard frontend).

---

## Context

The `/dashboard/` page (issue #180) groups issues by their `project` field (`requested`, `release-current`, `release-next`, `planned`). The `IssueRecord.Project` property is already populated by the issue tracker connectors (GitHub and FileSystem), but the `GET /api/issues` response mapping does **not** include it.

The `architecture-web-api.md` wiki already documents `project` as part of the expected response — the implementation just needs to catch up.

---

## Affected Files

| File | Change Type | Description |
|------|-------------|-------------|
| `Abo.Pm/Program.cs` | **MODIFY** | Add `Project = issue.Project` to the anonymous object in the `/api/issues` handler |

No other files need to change.

---

## Required Code Change

**File**: `Abo.Pm/Program.cs`  
**Handler**: `app.MapGet("/api/issues", ...)` (~line 103–124)

### Before

```csharp
var mapped = issues.Select(issue => new
{
    Id = issue.Id,
    Title = issue.Title,
    TypeId = issue.Labels.FirstOrDefault(l => l.StartsWith("type: ", StringComparison.OrdinalIgnoreCase))?.Substring(6).Trim() ?? "",
    CurrentStep = new {
        StepId = Abo.Core.WorkflowEngine.ResolveStepIdFallback(issue),
        StepName = Abo.Core.WorkflowEngine.GetStepInfo(Abo.Core.WorkflowEngine.ResolveStepIdFallback(issue))?.StepName ?? "",
        RequiredRole = Abo.Core.WorkflowEngine.GetStepInfo(Abo.Core.WorkflowEngine.ResolveStepIdFallback(issue))?.RequiredRole ?? ""
    },
    EnvironmentName = issue.Labels.FirstOrDefault(l => l.StartsWith("env: ", StringComparison.OrdinalIgnoreCase))?.Substring(5).Trim() ?? "",
    Status = issue.State,
    ParentId = issue.Labels.FirstOrDefault(l => l.StartsWith("parent: ", StringComparison.OrdinalIgnoreCase))?.Substring(8).Trim()
}).ToList();
```

### After

```csharp
var mapped = issues.Select(issue => new
{
    Id = issue.Id,
    Title = issue.Title,
    TypeId = issue.Labels.FirstOrDefault(l => l.StartsWith("type: ", StringComparison.OrdinalIgnoreCase))?.Substring(6).Trim() ?? "",
    Project = issue.Project,   // ← ADDED (Issue #205)
    CurrentStep = new {
        StepId = Abo.Core.WorkflowEngine.ResolveStepIdFallback(issue),
        StepName = Abo.Core.WorkflowEngine.GetStepInfo(Abo.Core.WorkflowEngine.ResolveStepIdFallback(issue))?.StepName ?? "",
        RequiredRole = Abo.Core.WorkflowEngine.GetStepInfo(Abo.Core.WorkflowEngine.ResolveStepIdFallback(issue))?.RequiredRole ?? ""
    },
    EnvironmentName = issue.Labels.FirstOrDefault(l => l.StartsWith("env: ", StringComparison.OrdinalIgnoreCase))?.Substring(5).Trim() ?? "",
    Status = issue.State,
    ParentId = issue.Labels.FirstOrDefault(l => l.StartsWith("parent: ", StringComparison.OrdinalIgnoreCase))?.Substring(8).Trim()
}).ToList();
```

---

## Data Model Reference

`IssueRecord.Project` is defined in `Abo.Core/Contracts/Models/IssueRecord.cs`:

```csharp
public string Project { get; set; } = string.Empty;
```

Possible values: `"requested"`, `"release-current"`, `"release-next"`, `"planned"`, or `""` (empty string).

---

## Acceptance Criteria

- `GET /api/issues` returns a `project` field on each issue object
- Value is the raw `IssueRecord.Project` string (e.g., `"requested"`, `"release-current"`, `"release-next"`, `""`)
- No other behavior changed

---

## Risk Assessment

| Aspect | Assessment |
|--------|------------|
| Risk | **Very Low** — one-line addition to an anonymous projection |
| Breaking Changes | **None** — additive only; existing consumers receive a new field, nothing removed |
| Tests | Verify manually that `GET /api/issues` JSON includes `"project"` on each item |

---

## Dependencies

- **Prerequisite for**: Issue #206 (Environment Dashboard frontend — groups issues by `project`)
- **Parent**: Issue #180 (Environment Dashboard initiative)

---

*See also: [Web API](architecture-web-api) | [Architecture Plan: Environment Dashboard](issue-180-environment-dashboard)*
