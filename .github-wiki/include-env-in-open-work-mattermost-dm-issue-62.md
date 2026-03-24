# Technical Design: Include Environment Name in Open Work Mattermost DMs (Issue #62)

## Overview

When the system sends Mattermost DM notifications to the CEO listing open work, the environment (repo/env label) where each issue originates is **not included** in those messages. This is a consistency gap — all other surfaces (REST API, agent tools) already expose the environment.

This document defines the required code changes to close that gap in the two places that generate those DMs.

---

## Problem Statement

The CEO receives two types of automated DMs listing open issues:

1. **Startup greeting** — sent once when ABO starts (`Program.cs`, `ApplicationStarted` callback).
2. **Hourly cronjob summary** — sent every full hour (`CronjobAutoStartService.cs`, `RunCycleAsync`).

Both currently format each issue line as:
```
- [62] open work: when listing open work... (Status: open, Role: Role_Productmanager)
```

There is **no indication of which environment** the issue belongs to, making it impossible to distinguish issues from different repos when multiple environments are configured.

---

## Current State Analysis

| Location | Includes Env? |
|---|---|
| `GetOpenWorkTool.cs` (agent tool) | ✅ Yes — `**Environment**: \`{envName}\`` |
| `ListActiveIssuesTool.cs` (agent tool) | ✅ Yes — `Environment: \`{envName}\`` |
| `/api/open-work` REST endpoint | ✅ Yes — `EnvironmentName` field in JSON |
| `/api/issues` REST endpoint | ✅ Yes — `EnvironmentName` field in JSON |
| **`Program.cs` startup greeting DM** | ❌ **Missing** |
| **`CronjobAutoStartService.cs` hourly DM** | ❌ **Missing** |

---

## Environment Label Convention

The environment name is stored as a GitHub label with the prefix `env: `. For example:
- `env: abo`
- `env: my-project`

Extraction pattern (already used in `GetOpenWorkTool.cs` and `ListActiveIssuesTool.cs`):
```csharp
var envName = issue.Labels
    .FirstOrDefault(l => l.StartsWith("env: ", StringComparison.OrdinalIgnoreCase))
    ?.Substring(5).Trim() ?? "?";
```

---

## Required Changes

### Change 1 — `Abo.Pm/Program.cs` (Startup Greeting)

**Location:** Inside the `app.Lifetime.ApplicationStarted.Register(...)` callback, within the `foreach (var issue in group)` loop (approximately line 200).

**Current code:**
```csharp
foreach (var issue in group) {
    var step = Abo.Core.WorkflowEngine.ResolveStepIdFallback(issue);
    var role = Abo.Core.WorkflowEngine.GetStepInfo(step)?.RequiredRole ?? "Any";
    sb.AppendLine($"- [{issue.Id}] {issue.Title} (Status: {step}, Role: {role})");
}
```

**Updated code:**
```csharp
foreach (var issue in group) {
    var step = Abo.Core.WorkflowEngine.ResolveStepIdFallback(issue);
    var role = Abo.Core.WorkflowEngine.GetStepInfo(step)?.RequiredRole ?? "Any";
    var envName = issue.Labels.FirstOrDefault(l => l.StartsWith("env: ", StringComparison.OrdinalIgnoreCase))?.Substring(5).Trim() ?? "?";
    sb.AppendLine($"- [{issue.Id}] {issue.Title} (Env: {envName}, Step: {step}, Role: {role})");
}
```

**Notes:**
- The label `Status:` has been renamed to `Step:` for clarity (aligns with `CronjobAutoStartService` wording).
- `envName` defaults to `"?"` if no `env:` label is present.

---

### Change 2 — `Abo.Pm/Services/CronjobAutoStartService.cs` (Hourly Cronjob DM)

**Location:** Inside `RunCycleAsync()`, within the `foreach (var issue in group)` loop (approximately line 120).

**Current code:**
```csharp
foreach (var issue in group)
{
    var step = Abo.Core.WorkflowEngine.ResolveStepIdFallback(issue);
    var role = Abo.Core.WorkflowEngine.GetStepInfo(step)?.RequiredRole ?? "Any";
    sb.AppendLine($"- [{issue.Id}] {issue.Title} (Step: {step}, Role: {role})");
}
```

**Updated code:**
```csharp
foreach (var issue in group)
{
    var step = Abo.Core.WorkflowEngine.ResolveStepIdFallback(issue);
    var role = Abo.Core.WorkflowEngine.GetStepInfo(step)?.RequiredRole ?? "Any";
    var envName = issue.Labels.FirstOrDefault(l => l.StartsWith("env: ", StringComparison.OrdinalIgnoreCase))?.Substring(5).Trim() ?? "?";
    sb.AppendLine($"- [{issue.Id}] {issue.Title} (Env: {envName}, Step: {step}, Role: {role})");
}
```

---

## Resulting Message Format (After Fix)

```
⏰ Cronjob triggered at 2025-01-15 10:00 UTC.

**📋 Starting work on open issues:**

*release-next*:
- [62] open work: when listing open work... (Env: abo, Step: planned, Role: Role_SoftwareArchitect)
- [57] fix login redirect bug (Env: abo, Step: work, Role: Role_Developer)
```

---

## Files Changed

| File | Change |
|---|---|
| `Abo.Pm/Program.cs` | Add `envName` extraction + update `sb.AppendLine(...)` format string in startup greeting |
| `Abo.Pm/Services/CronjobAutoStartService.cs` | Add `envName` extraction + update `sb.AppendLine(...)` format string in `RunCycleAsync` |

---

## Scope Assessment

- **Scope**: Minimal — 2 one-line additions + 2 format string updates.
- **Risk**: Very low — purely additive, no architectural changes, no new dependencies.
- **No shared helper refactoring needed** — both locations already inline the `env:` label extraction pattern used everywhere else.
- **No test changes required** — existing integration tests (if any) test the REST API layer which already includes `EnvironmentName`.

---

## Related

- Issue #42 — `CronjobAutoStartService` was introduced here; see wiki page `cronjob-autostart-open-work-issue-42.md`.
- `GetOpenWorkTool.cs` — Reference for the `env:` label extraction pattern.
- `ListActiveIssuesTool.cs` — Reference for the `env:` label extraction pattern.

---
## QA Notes
✅ Verified implementation details.
- Code implemented in `Abo.Pm/Program.cs` and `Abo.Pm/Services/CronjobAutoStartService.cs`.
- Logic correctly resolves `envName` and handles missing environment with `?`.
- Build and tests pass.
- All product requirements fulfilled.