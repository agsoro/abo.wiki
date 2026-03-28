# Technical Design: Prioritize In-Progress Issues in Cronjob Cycle (Issue #65)

## Overview

This design addresses the requirement that the `CronjobAutoStartService` (originally designed in Issue #42) should prefer completing an already in-progress issue before picking up a brand new one. This enforces a "finish what you started" policy during automated hourly runs.

---

## Problem Statement

Currently the `CronjobAutoStartService` invokes the `ManagerAgent` with the generic message:

> "Start working on open issues now."

The `ManagerAgent` then calls `get_open_work`, which returns all open issues in an unordered list (as fetched from the issue tracker). The LLM can choose any issue to delegate — it has no explicit instruction or data signal to prefer issues already mid-workflow over newly requested ones.

**Workflow step ordering (highest → lowest priority):**

| Step | Meaning | Priority |
|---|---|---|
| `review` | Implementation done, awaiting QA | 🔴 Highest |
| `check` | QA passed, awaiting release | 🔴 Highest |
| `work` | In active development | 🟠 High |
| `planned` | Architected, awaiting developer | 🟡 Medium |
| `open` | Newly triaged | 🟢 Lowest |

---

## Solution Design

The fix spans two layers:

### Layer 1 — `GetOpenWorkTool`: Sort and annotate issues by in-progress priority

**File:** `Abo.Pm/Tools/GetOpenWorkTool.cs`

Sort the `activeIssues` list before rendering, using the following priority function (lower number = higher priority):

```csharp
private static int GetStepPriority(string stepId) => stepId.ToLower() switch
{
    "review" => 0,
    "check"  => 1,
    "work"   => 2,
    "planned"=> 3,
    "open"   => 4,
    _        => 5
};
```

Apply sort before the rendering loop:

```csharp
activeIssues = activeIssues
    .OrderBy(i => GetStepPriority(Abo.Core.WorkflowEngine.ResolveStepIdFallback(i)))
    .ToList();
```

Additionally, prepend a **priority banner** to the output header that explicitly tells the consuming agent what to do:

```markdown
> ⚠️ **PRIORITY RULE**: Always pick the issue with the highest priority (lowest Priority number) to work on first.
> Issues with steps `review`, `check`, `work`, or `planned` are in-progress and MUST be completed before picking up new `open` issues.
```

Add a `Priority` field per issue in the rendered output:

```markdown
- **Priority**: `🔴 1 — In Progress (review)`
```

---

### Layer 2 — `ManagerAgent`: Reinforce the selection rule in the system prompt

**File:** `Abo.Pm/Agents/ManagerAgent.cs`

Update the `SystemPrompt` property to add an explicit rule about issue selection priority:

**Current:**
```
### RULES:
- You must use `delegate_task` to get the actual work done.
```

**Updated:**
```
### RULES:
- You must use `delegate_task` to get the actual work done.
- **PRIORITY**: Always prefer issues already in-progress (steps: `review`, `check`, `work`, `planned`) over newly requested issues (step: `open`). 
  Complete one in-progress issue before starting a brand new one.
```

---

### Layer 3 (Optional Enhancement) — `CronjobAutoStartService`: Pass a more directive initial message

**File:** `Abo.Pm/Services/CronjobAutoStartService.cs`

Change the `initialMessage` passed to the `ManagerAgent` from the generic:

```csharp
"Start working on open issues now."
```

To a more directive instruction that reinforces the priority policy:

```csharp
"Start working on open issues now. IMPORTANT: Prioritize completing any issue that is already in-progress (steps: review, check, work, or planned) before picking up a new issue that is just at step 'open'."
```

This is a low-cost but impactful change that gives the model a clear directive at the top of its context.

---

## File Change Summary

| File | Change Type | Description |
|---|---|---|
| `Abo.Pm/Tools/GetOpenWorkTool.cs` | **Modified** | Sort issues by step priority; add priority annotation in output; add priority rule banner |
| `Abo.Pm/Agents/ManagerAgent.cs` | **Modified** | Add priority selection rule to `SystemPrompt` |
| `Abo.Pm/Services/CronjobAutoStartService.cs` | **Modified** | Update `initialMessage` to include priority directive |

---

## Detailed Implementation Notes

### `GetOpenWorkTool.cs` — Sorting

Place the sort **after** all issues are collected from all environments and **before** the rendering loop:

```csharp
// Sort issues: in-progress steps first, then newly opened
activeIssues = activeIssues
    .OrderBy(i => GetStepPriority(Abo.Core.WorkflowEngine.ResolveStepIdFallback(i)))
    .ThenBy(i => i.Id)          // stable secondary sort by ID for determinism
    .ToList();
```

Add the static helper method to the class:

```csharp
private static int GetStepPriority(string stepId) => stepId.ToLower() switch
{
    "review"  => 0,
    "check"   => 1,
    "work"    => 2,
    "planned" => 3,
    "open"    => 4,
    _         => 5
};
```

### `GetOpenWorkTool.cs` — Output Banner and Per-Issue Priority Field

At the top of the output (after `# Open Work Items\n`), add:

```csharp
output.AppendLine("> ⚠️ **PRIORITY RULE**: Pick the first listed issue. Issues are sorted: `review` > `check` > `work` > `planned` > `open`.");
output.AppendLine("> Always complete an in-progress issue before picking up a new `open` issue.");
output.AppendLine();
```

Inside the per-issue rendering block, add a `Priority` line immediately after the issue heading:

```csharp
var priority = GetStepPriority(stepId);
var priorityLabel = priority switch
{
    0 => "🔴 Highest — In Review",
    1 => "🔴 High — Awaiting Release",
    2 => "🟠 High — In Development",
    3 => "🟡 Medium — Planned (needs dev)",
    4 => "🟢 Low — New Request",
    _ => "⚪ Unknown"
};
output.AppendLine($"- **Priority**: `{priorityLabel}`");
```

### `ManagerAgent.cs` — System Prompt Update

Replace the current `RULES` section:

```csharp
public string SystemPrompt =>
    "You are the ManagerAgent (Project Lead). Your goal is to oversee running issues and assign tasks to the correct specialists.\n\n" +
    "### WORKFLOW:\n" +
    "1. **Find Work**: Use `get_open_work` to see all active issues, their current step, and status. Find a issue that has work to do.\n" +
    "2. **Delegate Task**: Once you know the issue, use `delegate_task` to assign the work to a SpecialistAgent. You must provide the `issueId`.\n" +
    "3. **Completion**: The `delegate_task` tool will synchronously execute the specialist. Calling this tool will terminate your current manager assignment, since you have successfully handed the work off.\n\n" +
    "### RULES:\n" +
    "- You must use `delegate_task` to get the actual work done.\n" +
    "- **PRIORITY RULE**: Always prefer issues already in-progress (steps: `review`, `check`, `work`, `planned`) over newly triaged issues (step: `open`). " +
    "The `get_open_work` tool returns issues sorted by priority — pick the first actionable one. " +
    "Complete one in-progress issue before starting a brand new `open` request.";
```

### `CronjobAutoStartService.cs` — Initial Message Update

In `RunCycleAsync`, find the line where `initialMessage` is set (currently around line 127):

```csharp
// Before:
var initialMessage = "Start working on open issues now.";  // This line doesn't exist explicitly; it's inlined in the orchestrator call

// Actually the current code passes:
await orchestrator.RunAgentLoopAsync(
    managerAgent,
    "Start working on open issues now.",
    subSessionId,
    "CronjobAutoStartService");
```

Replace with:

```csharp
var initialMessage =
    "Start working on open issues now. " +
    "IMPORTANT: Prioritize completing any issue that is already in-progress " +
    "(steps: review, check, work, or planned) before picking up a new issue at step 'open'. " +
    "Pick the highest-priority issue from `get_open_work` and delegate it.";

await orchestrator.RunAgentLoopAsync(
    managerAgent,
    initialMessage,
    subSessionId,
    "CronjobAutoStartService");
```

---

## Design Decisions

| Decision | Rationale |
|---|---|
| Sorting in `GetOpenWorkTool` rather than `CronjobAutoStartService` | The tool is used by the ManagerAgent itself (via LLM tool call); sorting here means all consumers — including manually triggered manager runs — benefit from the priority ordering, not just cron. |
| Prompt-level reinforcement in `ManagerAgent.SystemPrompt` | LLMs can drift; having the rule in the system prompt (highest-priority context) provides a persistent anchor across all invocations (cron, manual, etc.). |
| Also updating `CronjobAutoStartService` initial message | Provides a third, explicit enforcement layer specifically for the automated cron path — belt-and-suspenders approach. |
| No structural/database changes | Issue step data already exists. This is purely a presentation + prompt change. Low risk. |
| Deterministic secondary sort by Issue ID | Ensures stable output ordering when multiple issues share the same step, making behavior reproducible. |

---

## Testing Checklist

- [ ] `get_open_work` returns issues sorted: `review` first, then `check`, `work`, `planned`, `open`.
- [ ] The output banner ("PRIORITY RULE") appears at the top of the tool response.
- [ ] Each issue shows a `Priority` label.
- [ ] ManagerAgent, when invoked via cron with both in-progress and open issues present, delegates to the in-progress issue first (verify via logs/LLM traffic).
- [ ] ManagerAgent, when only `open` issues exist, still picks one and delegates normally.
- [ ] No regressions: the `list_issues` tool (used by ProductManager) is not affected.

---

## Summary

This design enforces the "finish what you started" policy through three complementary, low-risk changes:

1. **Data layer** (`GetOpenWorkTool`): Issues are sorted by workflow step priority so the most advanced in-progress issue always appears first.
2. **Agent layer** (`ManagerAgent.SystemPrompt`): A persistent rule in the system prompt instructs the LLM to always prefer in-progress issues.
3. **Invocation layer** (`CronjobAutoStartService`): The cron cycle's initial message explicitly states the priority policy as a directive.

Together, these ensure the automated system reliably finishes ongoing work before starting new issues.
