# Technical Design: Priority Order — Open First, Then Completion Order (Issue #84)

## Overview

Issue #84 requests an update to the issue priority system to enforce the following sort order:

| Priority Number | Step | Meaning |
|---|---|---|
| **0** (highest) | `open` | Newly triaged — process first |
| **1** | `planned` | Solution planned, awaiting developer |
| **2** | `work` | In active development |
| **3** | `check` | Release documentation |
| **4** (lowest) | `review` | QA Review |

> **Note on interpretation:** The numbers in the issue title (`open (0)`, `planned (4)`, `work (3)`, `check (2)`, `review (1)`) represent the *sort priority weights* where **lower number = processed first**. `open` at 0 means triage first. The remaining values `planned (4) > work (3) > check (2) > review (1)` mean: among in-progress issues, prefer `review` over `check` over `work` over `planned` (i.e., finish what is closest to completion first).

---

## Problem Statement

The current `GetStepPriority` method (post issue #80 fix) sorts as:

```csharp
"open"    => 0,   // ✅ Correct
"planned" => 1,   // ❌ Should be 4
"work"    => 2,   // ❌ Should be 3
"check"   => 3,   // ❌ Should be 2
"review"  => 4,   // ❌ Should be 1
```

The in-progress issue order is wrong. Among non-open issues, the system should prefer completing work that is **closest to done** (`review` → `check` → `work` → `planned`), not furthest (`planned` → `work` → `check` → `review`).

---

## Solution Design

### Target Priority Mapping

```csharp
private static int GetStepPriority(string stepId) => stepId.ToLower() switch
{
    "open"    => 0,   // 🔴 Highest — Triage first
    "review"  => 1,   // 🟠 High — Almost done (QA)
    "check"   => 2,   // 🟡 Medium-High — Release documentation
    "work"    => 3,   // 🟡 Medium — In development
    "planned" => 4,   // 🟢 Low — Planned, not yet in dev
    _         => 5
};
```

This produces sort order: `open` → `review` → `check` → `work` → `planned`

**Rationale:**
1. Always drain the triage backlog first (`open`)
2. Among in-progress issues, prefer those closest to completion to maximise throughput (pull-model WIP reduction)

---

## Files to Modify

| File | Change Type | Description |
|---|---|---|
| `Abo.Pm/Tools/GetOpenWorkTool.cs` | **Modified** | Update `GetStepPriority()` return values; update priority banner text; update `priorityLabel` switch |
| `Abo.Pm/Agents/ManagerAgent.cs` | **Modified** | Update `SystemPrompt` PRIORITY RULE text to reflect new order |
| `Abo.Pm/Services/CronjobAutoStartService.cs` | **Modified** | Update `initialMessage` to reflect new priority order |

---

## Detailed Implementation

### 1. `Abo.Pm/Tools/GetOpenWorkTool.cs`

#### 1a. Update `GetStepPriority`

**Before:**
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

**After:**
```csharp
private static int GetStepPriority(string stepId) => stepId.ToLower() switch
{
    "open"    => 0,   // Triage first
    "review"  => 1,   // Closest to done — finish it
    "check"   => 2,   // Release documentation
    "work"    => 3,   // In development
    "planned" => 4,   // Least started
    _         => 5
};
```

#### 1b. Update priority banner text

**Before:**
```csharp
output.AppendLine("> ⚠️ **PRIORITY RULE**: Pick the first listed issue. Issues are sorted: `open` > `planned` > `work` > `check` > `review`.");
output.AppendLine("> Always process open (newly triaged) issues first. Only pick up planned or in-progress issues when no open issues remain.");
```

**After:**
```csharp
output.AppendLine("> ⚠️ **PRIORITY RULE**: Pick the first listed issue. Issues are sorted: `open` > `review` > `check` > `work` > `planned`.");
output.AppendLine("> Always process open (newly triaged) issues first. Among in-progress issues, prefer those closest to completion (review > check > work > planned).");
```

#### 1c. Update `priorityLabel` switch

**Before:**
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

**After:**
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

---

### 2. `Abo.Pm/Agents/ManagerAgent.cs`

#### Update SystemPrompt PRIORITY RULE

**Before:**
```csharp
"- **PRIORITY RULE**: Always prefer newly triaged issues (step: `open`) over issues already in-progress (steps: `planned`, `work`, `check`, `review`). " +
"The `get_open_work` tool returns issues sorted by priority — pick the first actionable one. " +
"Process all `open` issues first. Only pick a `planned` or in-progress issue when no `open` issues are available.";
```

**After:**
```csharp
"- **PRIORITY RULE**: Process all `open` (newly triaged) issues first. When no `open` issues remain, pick the in-progress issue closest to completion: prefer `review` over `check` over `work` over `planned`. " +
"The `get_open_work` tool returns issues sorted by priority — always pick the first actionable one.";
```

---

### 3. `Abo.Pm/Services/CronjobAutoStartService.cs`

#### Update `initialMessage`

**Before:**
```csharp
var initialMessage =
    "Start working on open issues now. " +
    "IMPORTANT: Prioritize newly triaged issues (step: 'open') first. " +
    "Only pick up a 'planned' or in-progress issue (steps: work, check, review) when no 'open' issues remain. " +
    "Pick the highest-priority issue from `get_open_work` and delegate it.";
```

**After:**
```csharp
var initialMessage =
    "Start working on open issues now. " +
    "IMPORTANT: Prioritize newly triaged issues (step: 'open') first. " +
    "When no 'open' issues remain, pick the in-progress issue closest to completion: review > check > work > planned. " +
    "Pick the highest-priority issue from `get_open_work` and delegate it.";
```

---

## Priority Label Reference (Updated)

| Priority Value | Step | Label |
|---|---|---|
| 0 | `open` | 🔴 Highest — New Request (open) |
| 1 | `review` | 🟠 High — In QA Review (almost done) |
| 2 | `check` | 🟡 Medium-High — Awaiting Release Documentation |
| 3 | `work` | 🟡 Medium — In Development |
| 4 | `planned` | 🟢 Low — Planned (not yet in dev) |
| 5 | other | ⚪ Unknown |

---

## Testing Checklist

- [ ] `get_open_work` returns issues sorted: `open` first, then `review`, `check`, `work`, `planned`.
- [ ] The priority banner reflects the new order: `open > review > check > work > planned`.
- [ ] Each issue shows a correct `Priority` label matching the new labels above.
- [ ] ManagerAgent with a mix of `open` and `review` issues delegates to `open` first.
- [ ] ManagerAgent with only `review` and `planned` issues delegates to `review` first.
- [ ] ManagerAgent with only `planned` issues delegates to `planned` normally.
- [ ] No regressions in other tools (`list_issues`, etc.).

---

## Design Decisions

| Decision | Rationale |
|---|---|
| Keep `open` at priority 0 (highest) | Maintains triage-first behavior from issue #80 — new requests always get attention promptly |
| `review` at priority 1 (before `check`, `work`, `planned`) | Finishing what is almost done maximises throughput and reduces WIP; issues in QA are one step from release |
| `check` at priority 2 | Release documentation is nearly the end of the pipeline |
| `work` at priority 3 | Active development in the middle |
| `planned` at priority 4 (lowest in-progress) | Least progress made — start this only when nothing else is more advanced |
| Only sorting/prompt changes, no structural changes | Low risk, no DB/model migration needed |

---

## Summary

This design implements the priority model requested in issue #84:

- **Open (triage) issues always first** — drain the backlog before anything else
- **Among in-progress issues, prefer closest-to-done** — `review` → `check` → `work` → `planned`

Three files require changes, all confined to sort logic, label strings, and prompt text. No structural or database changes are needed.
