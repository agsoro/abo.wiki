# Issue #179 — Workflow: Separate Triage from Dev Phase with Release Planner Role

## Summary

This document describes the architectural plan for separating the triage phase from the dev phase and introducing a new `Role_Releaseplanner` that is responsible for assigning `planned` issues to `release-current` or `release-next` buckets.

---

## Problem Statement

Currently, the Product Manager (`Role_Productmanager`) assigns release buckets (`release-current`, `release-next`, `planned`) at triage time. This has two problems:

1. **Scope creep**: Assigning issues to `release-current` at triage causes uncontrolled growth of the current release bucket.
2. **No dedicated prioritization pass**: There is no gated step between "this is a valid issue" and "this is important enough to work on now."

---

## Proposed Solution: Two-Phase Work Intake

### Phase 1: Triage (Product Manager)
- All valid issues go to `planned` with project = `planned` only.
- The `release-current` / `release-next` assignment is **removed** from triage.
- Invalid/duplicate issues still go to `invalid` with project = `requested`.

### Phase 2: Release Planning (Release Planner) — NEW
- A new `release-planning` step is inserted in the workflow.
- After triage, issues in `planned` project (step = `planned`) wait for a Release Planner pass.
- The Release Planner (`Role_Releaseplanner`) reviews all `planned` issues and assigns them to either `release-current` or `release-next`.
- Only after this pass does the issue become a candidate for the Architect to pick up (`planned` step + `release-current` project).

### Phase 3: Dev Phase (Unchanged except scoping)
- Only issues with `release-current` and step = `planned` are picked up by the Architect → Developer → QA → Release Engineer pipeline.

### Phase 4: Release Completion Alert — NEW
- When all `release-current` issues are in state `done`, the system sends a Mattermost DM to the CEO alerting that a release is ready to ship.

---

## Workflow State Machine Changes

### New Step: `release-planning`

```
"open"  →  (Reject/Duplicate) → "invalid"   [project = "requested"]
"open"  →  (Triage OK)        → "release-planning" [project = "planned"]   ← CHANGED

"release-planning"  →  (Release assigned)  → "planned"  [project = "release-current" | "release-next"]  ← NEW STEP
"release-planning"  →  (Defer to backlog)  → "planned"  [project = "planned"]  ← NEW STEP

"planned"           →  (Needs input)       → "waiting customer"
"planned"           →  (Solution planned)  → "work"
... (rest unchanged)
```

### Key Design Decisions

#### Batch vs. Per-Issue Delegation
The Release Planner is conceptually a **batch processor** (it reviews all `planned` issues at once and prioritizes them together). However, the current ManagerAgent system delegates **one issue at a time**. 

**Decision**: Implement the Release Planner as a **per-issue step** (like all other roles), triggered by the `release-planning` step, with the following twist:
- The Release Planner agent, when invoked for a single issue, is prompted to also check the broader backlog context (using `list_issues`) to make relative prioritization decisions.
- This keeps the existing per-issue delegation model intact while still allowing contextual prioritization.
- A batch-mode is achievable in a future improvement by introducing a special "batch trigger" in the ManagerAgent.

#### Release Completion Detection
**Decision**: Implement as a **post-transition hook** inside `HandleCompleteTaskAsync` in `SpecialistAgent.cs`.
- When an issue transitions to `done`, check if all open `release-current` issues are now `done`.
- If yes, send a Mattermost DM to the CEO via `MattermostClient`.
- This is cleaner and more immediate than a separate cronjob.
- Use a `try/catch` wrapper so that a failure to notify does not break the completion flow.

---

## Files to Modify

### 1. `Abo.Core/Core/WorkflowEngine.cs`

**Changes**:

**A) `GetStepInfo` switch** — add `release-planning` step:
```csharp
"release-planning" => new ProcessStepInfo { 
    StepId = "release-planning", 
    StepName = "Release Planning", 
    RequiredRole = "Role_Releaseplanner" 
},
```

**B) `GetTransitions` switch** — change `open` transitions (remove `release-current`/`release-next` from triage, always route to `release-planning`):
```csharp
"open" => new List<WorkflowTransition>
{
    new WorkflowTransition { ConditionName = "Reject or Duplicate", NextStepId = "invalid", ApplyState = issue => SetProject(issue, "requested") },
    new WorkflowTransition { ConditionName = "Triage OK", NextStepId = "release-planning", ApplyState = issue => SetProject(issue, "planned") }
},
```

**C) `GetTransitions` switch** — add `release-planning` transitions:
```csharp
"release-planning" => new List<WorkflowTransition>
{
    new WorkflowTransition { ConditionName = "Assign to current release", NextStepId = "planned", ApplyState = issue => SetProject(issue, "release-current") },
    new WorkflowTransition { ConditionName = "Assign to next release", NextStepId = "planned", ApplyState = issue => SetProject(issue, "release-next") },
    new WorkflowTransition { ConditionName = "Defer to backlog", NextStepId = "planned", ApplyState = issue => SetProject(issue, "planned") }
},
```

> ⚠️ **Important**: After `release-planning`, all three paths move to `planned` step. The Project label (`release-current`, `release-next`, or `planned`) controls whether the Architect will pick it up. The `GetOpenWorkTool` will need to be aware of this.

---

### 2. `Abo.Core/Core/AvailableRoles.cs`

**Changes**: Add `Role_Releaseplanner` to `AllRoles`:

```csharp
new RoleDefinition
{
    RoleId = "Role_Releaseplanner",
    Title = "Release Planner",
    SystemPrompt =
        "You are the Release Planner. Your responsibility is to prioritize issues from the planning backlog and assign them to the correct release bucket.\n\n" +
        "### YOUR TASK:\n" +
        "You are given a single issue at the `release-planning` step. Your job is to decide whether this issue belongs in:\n" +
        "- `release-current` — work should be done in the current release sprint\n" +
        "- `release-next` — work should be scheduled for the next release\n" +
        "- `planned` (backlog) — work is deferred with no scheduled release\n\n" +
        "### HOW TO DECIDE:\n" +
        "1. Read the issue carefully using `get_issue`.\n" +
        "2. Use `list_issues` to check the current size and state of `release-current`. If it is large (>5 open issues), prefer assigning to `release-next` or backlog unless the issue is critical.\n" +
        "3. Consult `get_wiki_page` or `search_wiki` for any release planning guidelines or documentation.\n" +
        "4. Use `add_issue_comment` to document your rationale before completing the task.\n" +
        "5. When ready, call `complete_task` with the appropriate keyword:\n" +
        "   - `'Assign to current release'` → places in `release-current`\n" +
        "   - `'Assign to next release'` → places in `release-next`\n" +
        "   - `'Defer to backlog'` → keeps in `planned` project\n\n" +
        "### RULES:\n" +
        "- DO NOT write code or modify source files.\n" +
        "- DO NOT reassign issues that already have `release-current` — those were already prioritized.\n" +
        "- Keep `release-current` focused: prefer quality over quantity.",
    AllowedTools = new List<string> { "list_issues", "get_issue", "update_issue", "add_issue_comment", "search_wiki", "get_wiki_page" }
},
```

---

### 3. `Abo.Pm/Tools/GetOpenWorkTool.cs`

**Changes**: 

**A) Priority ordering** — add `release-planning` step priority between `open` and `review`:
```csharp
private static int GetStepPriority(string stepId) => stepId.ToLower() switch
{
    "open"             => 0,
    "release-planning" => 1,   // ← NEW: process after triage, before dev work
    "review"           => 2,
    "check"            => 3,
    "work"             => 4,
    "planned"          => 5,
    _                  => 6
};
```

**B) Scoping filter** — issues in `planned` step should only be shown to the Architect if their project is `release-current`. Issues in `planned` step with project `planned` or `release-next` are NOT actionable for the Architect and should be filtered out from the ManagerAgent's queue, OR clearly labeled as deferred:

```csharp
// Filter: For 'planned' step, only surface issues with release-current project
activeIssues = activeIssues
    .Where(i => {
        var step = Abo.Core.WorkflowEngine.ResolveStepIdFallback(i).ToLower();
        if (step == "planned")
            return string.Equals(i.Project, "release-current", StringComparison.OrdinalIgnoreCase);
        return true;
    })
    .Where(i => !blockedIssueIds.Contains(i.Id))
    ... // rest of filtering
```

> **Note**: `release-planning` step issues are always surfaced regardless of project (the Release Planner handles them).

---

### 4. `Abo.Pm/Agents/SpecialistAgent.cs` — Release Completion Hook

**Changes**: In `HandleCompleteTaskAsync`, after an issue transitions to `done`, add a release completion check:

```csharp
if (reachedEndEvent && string.Equals(nextStepInfo.StepId, "done", StringComparison.OrdinalIgnoreCase))
{
    // Check if all release-current issues are now done → notify CEO
    await CheckReleaseCompletionAsync();
}
```

New private method `CheckReleaseCompletionAsync`:
- Uses `_currentIssueTracker.ListIssuesAsync()` to get all issues.
- Filters to issues with project `release-current`.
- If all are in `done` state (or there are none open), send a Mattermost DM via `MattermostClient`.
- Wrapped in `try/catch` — failure must not break the completion flow.

**DI challenge**: `SpecialistAgent` is currently constructed with `new` inside `ManagerAgent.HandleDelegateTaskAsync` and does not have access to DI services. `MattermostClient` is registered as an `IHttpClientFactory`-based service.

**Resolution options**:
1. **Pass `MattermostClient` into `SpecialistAgent` constructor** — add an optional `MattermostClient?` parameter to `SpecialistAgent`. Inject it in `ManagerAgent` by getting it from `IServiceProvider` (already available via `_serviceProvider` if refactored) or injecting directly.
2. **Use a dedicated `IReleaseNotificationService`** — simpler abstraction layer.

**Preferred approach**: Option 1 — add optional `MattermostClient?` and `MattermostOptions?` parameters to `SpecialistAgent`. `ManagerAgent` already has `_wikiClient` injected similarly. Extend the constructor pattern.

---

### 5. `Abo.Pm/Agents/ManagerAgent.cs`

**Changes**:

**A) Priority rule in `SystemPrompt`** — update PRIORITY RULE to include `release-planning` step:
```
"### RULES:\n" +
"- You must use `delegate_task` to get the actual work done.\n" +
"- **PRIORITY RULE**: Process all `open` issues first. Then all `release-planning` issues. When no `open` or `release-planning` issues remain, pick the in-progress issue closest to completion: prefer `review` over `check` over `work` over `planned`. The `get_open_work` tool returns issues sorted by priority — pick the first actionable one.";
```

**B) `SpecialistAgent` instantiation** — pass `MattermostClient` (for release completion notification). Requires injecting `MattermostClient` into `ManagerAgent`:
```csharp
// In ManagerAgent constructor: add MattermostClient parameter
private readonly MattermostClient _mattermostClient;
// ... 
var specialist = new SpecialistAgent(_globalTools, role.Title, role.SystemPrompt, role.AllowedTools, _configuration, issueId, _wikiClient, _mattermostClient, mattermostOptions);
```

---

### 6. `Abo.Pm/Services/CronjobAutoStartService.cs`

**Changes**: Update the initial message priority instruction to include `release-planning`:
```csharp
var initialMessage =
    "Start working on open issues now. " +
    "IMPORTANT: Prioritize newly triaged issues (step: 'open') first, then 'release-planning' issues second. " +
    "When no 'open' or 'release-planning' issues remain, pick the in-progress issue closest to completion: prefer 'review' > 'check' > 'work' > 'planned'. " +
    "Pick the highest-priority issue from `get_open_work` and delegate it.";
```

---

### 7. `Abo.Pm/Program.cs`

**Changes**: No changes expected — `ManagerAgent` DI registration and `MattermostClient` are already registered. Only needed if new services are added.

---

## Impact on `Product Manager` Role

The Product Manager `SystemPrompt` references release bucket assignments. These instructions must be updated to remove any mention of `release-current` / `release-next` assignments at triage time.

Updated `Role_Productmanager` SystemPrompt to add:
> "At triage, you ONLY classify issues as valid (route to `release-planning`) or invalid (route to `invalid`). Do NOT assign release buckets — that is the responsibility of the Release Planner."

The allowed transitions from `open` become a binary decision: `Triage OK` or `Reject or Duplicate`.

---

## Data Flow Summary

```
New Issue (requested)
    ↓
[open step]  →  Role_Productmanager
    ↓
  ┌─────────────────────────────────────────┐
  │  Triage OK         → release-planning   │
  │  Reject/Duplicate  → invalid (closed)   │
  └─────────────────────────────────────────┘
    ↓
[release-planning step]  →  Role_Releaseplanner
    ↓
  ┌───────────────────────────────────────────────────────────────────────┐
  │  Assign to current release → planned [project=release-current]         │
  │  Assign to next release    → planned [project=release-next]            │
  │  Defer to backlog          → planned [project=planned]                 │
  └───────────────────────────────────────────────────────────────────────┘
    ↓
[planned step, project=release-current]  →  Role_Architect  (only release-current)
    ↓
[work]  →  Role_Developer
    ↓
[review]  →  Role_QA
    ↓
[check]  →  Role_Releaseengineer
    ↓
[done]  →  ⬇ Release Completion Check (post-hook)
            If all release-current issues are done → Mattermost DM to CEO
```

---

## Key Constraints & Edge Cases

| Scenario | Handling |
|---|---|
| `release-next` issues in `planned` step | Filtered OUT from `get_open_work` (not actionable now) |
| `planned` project issues in `planned` step (backlog) | Filtered OUT from `get_open_work` (deferred) |
| `release-current` issues already at `planned` (pre-migration) | Already correctly surfaced |
| Release completion check with 0 `release-current` issues | Skip alert (no release in progress) |
| Release completion check when some `release-current` issues are still open | No alert |
| `MattermostClient` not configured | Gracefully skip the alert (already handled by `MattermostClient.SendDirectMessageAsync`) |

---

## Sub-Issues / Implementation Tasks

The Developer should implement these changes as sub-issues or in one feature branch:

1. **`WorkflowEngine.cs`** — Add `release-planning` step and transitions, simplify `open` transitions.
2. **`AvailableRoles.cs`** — Add `Role_Releaseplanner` definition.
3. **`GetOpenWorkTool.cs`** — Update priority ordering and `planned` scoping filter.
4. **`SpecialistAgent.cs`** — Add release completion hook + `MattermostClient` injection.
5. **`ManagerAgent.cs`** — Update priority rule in SystemPrompt, inject `MattermostClient`.
6. **`CronjobAutoStartService.cs`** — Update priority instruction string.
7. **`AvailableRoles.cs` (Product Manager)** — Update SystemPrompt to remove release bucket assignment instructions.

---

## Wiki Pages to Update After Implementation

- `workflows-overview.md` — Add `release-planning` step description.
- `roles-reference.md` — Add `Role_Releaseplanner` entry.

---

*Architect: Issue #179 | Created for Developer handoff*
