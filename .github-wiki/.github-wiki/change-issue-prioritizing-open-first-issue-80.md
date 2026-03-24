# Technical Design: Change Issue Prioritizing — Process `open` Issues First (Issue #80)

## Overview

This design addresses the requirement to **invert the existing priority rule** in the `ManagerAgent` workflow:

- **Current behavior**: Prefer issues already in-progress (`review`, `check`, `work`, `planned`) before newly triaged (`open`) issues.
- **New behavior**: Process all `open` issues first; only fall back to `planned` and further in-progress steps when no `open` issues remain.

---

## Problem Statement

The current system applies a "finish what you started" policy:

> *"Always prefer issues already in-progress (steps: `review`, `check`, `work`, `planned`) over newly triaged issues (step: `open`). Complete one in-progress issue before starting a brand new `open` request."*

This has caused `open`-status issues to accumulate (9+ as of this writing) while the system keeps cycling through previously started work. The desired behavior is to **clear the triage backlog first** so new requests receive prompt attention, then continue with in-progress work when the backlog is empty.

---

## New Priority Order

| Priority | Step | Meaning |
|---|---|---|
| 🥇 1 — **Highest** | `open` | Newly triaged — **process first** |
| 2 | `planned` | Architected, awaiting development |
| 3 | `work` | In active development |
| 4 | `check` | Awaiting release / QA complete |
| 5 | `review` | In review |
| ⚪ 6 | other | Unknown / done |

---

## Files to Change

Three files need to be updated (all are behavioral — no schema or database changes required):

| File | Change Type | Description |
|---|---|---|
| `Abo.Pm/Tools/GetOpenWorkTool.cs` | **Modified** | Invert sort order; update priority labels and banner text |
| `Abo.Pm/Agents/ManagerAgent.cs` | **Modified** | Invert the `PRIORITY RULE` in the `SystemPrompt` |
| `Abo.Pm/Services/CronjobAutoStartService.cs` | **Modified** | Update `initialMessage` to reflect new `open`-first priority |

---

## Detailed Implementation

### 1. `Abo.Pm/Tools/GetOpenWorkTool.cs`

#### 1a. Invert `GetStepPriority`

**Current:**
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

**New:**
```csharp
private static int GetStepPriority(string stepId) => stepId.ToLower() switch
{
    "open"    => 0,
    "planned" => 1,
    "work"    => 2,
    "check"   => 3,
    "review"  => 4,
    _         => 5
};
```

#### 1b. Update the priority banner in `ExecuteAsync`

**Current:**
```csharp
output.AppendLine("> ⚠️ **PRIORITY RULE**: Pick the first listed issue. Issues are sorted: `review` > `check` > `work` > `planned` > `open`.");
output.AppendLine("> Always complete an in-progress issue before picking up a new `open` issue.");
```

**New:**
```csharp
output.AppendLine("> ⚠️ **PRIORITY RULE**: Pick the first listed issue. Issues are sorted: `open` > `planned` > `work` > `check` > `review`.");
output.AppendLine("> Always process `open` (newly triaged) issues first. Only pick up `planned` or in-progress issues when no `open` issues remain.");
```

#### 1c. Update per-issue `priorityLabel` values

**Current:**
```csharp
var priorityLabel = priority switch
{
    0 => "🔴 Highest — In Review",
    1 => "🔴 High — Awaiting Release",
    2 => "🟠 High — In Development",
    3 => "🟡 Medium — Planned (needs dev)",
    4 => "🟢 Low — New Request",
    _ => "⚪ Unknown"
};
```

**New:**
```csharp
var priorityLabel = priority switch
{
    0 => "🔴 Highest — New Request (open)",
    1 => "🟠 High — Planned (needs dev)",
    2 => "🟡 Medium — In Development",
    3 => "🟢 Low — Awaiting Release",
    4 => "🟢 Low — In Review",
    _ => "⚪ Unknown"
};
```

---

### 2. `Abo.Pm/Agents/ManagerAgent.cs`

#### Update `SystemPrompt` — the `PRIORITY RULE` sentence

**Current:**
```csharp
"- **PRIORITY RULE**: Always prefer issues already in-progress (steps: `review`, `check`, `work`, `planned`) over newly triaged issues (step: `open`). " +
"The `get_open_work` tool returns issues sorted by priority — pick the first actionable one. " +
"Complete one in-progress issue before starting a brand new `open` request.";
```

**New:**
```csharp
"- **PRIORITY RULE**: Always prefer newly triaged issues (step: `open`) over issues already in-progress (steps: `planned`, `work`, `check`, `review`). " +
"The `get_open_work` tool returns issues sorted by priority — pick the first actionable one. " +
"Process all `open` issues first. Only pick a `planned` or in-progress issue when no `open` issues are available.";
```

---

### 3. `Abo.Pm/Services/CronjobAutoStartService.cs`

#### Update `initialMessage` in `RunCycleAsync`

**Current:**
```csharp
var initialMessage =
    "Start working on open issues now. " +
    "IMPORTANT: Prioritize completing any issue that is already in-progress " +
    "(steps: review, check, work, or planned) before picking up a new issue at step 'open'. " +
    "Pick the highest-priority issue from `get_open_work` and delegate it.";
```

**New:**
```csharp
var initialMessage =
    "Start working on open issues now. " +
    "IMPORTANT: Prioritize newly triaged issues (step: 'open') first. " +
    "Only pick up a 'planned' or in-progress issue (steps: work, check, review) when no 'open' issues remain. " +
    "Pick the highest-priority issue from `get_open_work` and delegate it.";
```

---

## Design Decisions

| Decision | Rationale |
|---|---|
| Invert sort in `GetOpenWorkTool` rather than only changing prompts | The tool is the authoritative data source for the ManagerAgent LLM. Sorting `open` first ensures the LLM sees the correct ordering as data, not just as instructions. |
| Update `ManagerAgent.SystemPrompt` | The system prompt is the highest-priority persistent context window anchor. It must accurately reflect the desired policy. |
| Update `CronjobAutoStartService.initialMessage` | The cron initial message is the first user-turn message in every automated cycle. Aligning it with the system prompt prevents ambiguity. |
| No structural/database changes | Issue step data already exists in the workflow; this is purely a sort order and prompt change. Zero risk of data loss. |
| Preserve stable secondary sort by Issue ID | `ThenBy(i => i.Id)` in the sort ensures deterministic output when multiple issues share the same step. No change needed here. |

---

## Testing Checklist

- [ ] `get_open_work` returns issues sorted: `open` first, then `planned`, `work`, `check`, `review`.
- [ ] The output banner now reads: *"Issues are sorted: `open` > `planned` > `work` > `check` > `review`"*.
- [ ] Each issue's `Priority` label correctly reflects the new ordering (`open` = 🔴 Highest).
- [ ] ManagerAgent, when invoked with both `open` and in-progress issues, delegates to the `open` issue first.
- [ ] ManagerAgent, when only `planned`/in-progress issues exist, still picks one and delegates normally.
- [ ] No regressions: `list_issues` (used by ProductManager) is not affected.
- [ ] Cron cycle's initial message reflects the new `open`-first directive.

---

## Summary

This change is a **full inversion** of the priority policy implemented in Issue #65. Three complementary layers are updated:

1. **Data layer** (`GetOpenWorkTool`): `open` issues are sorted first so the LLM always sees them at the top of the list.
2. **Agent layer** (`ManagerAgent.SystemPrompt`): The persistent system prompt rule is updated to direct `open`-first selection.
3. **Invocation layer** (`CronjobAutoStartService`): The automated cron cycle's initial message explicitly states the new `open`-first policy.

The change is low-risk (prompt + sort order only), requires no database/schema changes, and has high operational value — it ensures the accumulating `open` backlog is cleared promptly each cycle.
