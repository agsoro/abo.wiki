# Documentation Update Plan: agents.md, tools.md, architecture.md

**Status:** Ready for Developer Implementation
**Author:** Software Architect
**Date:** 2025-05-22

---

## 1. Overview

The in-repository documentation files in `Abo.Pm/Docs/` have significant drift from the actual codebase. This plan documents all discrepancies found and the exact changes required so a Developer can update the files.

**Files to Update:**
- `Abo.Pm/Docs/agents.md`
- `Abo.Pm/Docs/tools.md`
- `Abo.Pm/Docs/architecture.md`

---

## 2. Investigation Summary

### 2.1 Authoritative Sources Reviewed

| Source | Key Finding |
|---|---|
| `Abo.Pm/Agents/ManagerAgent.cs` | `RequiresCapableModel = false`, `RequiresReviewModel = false`; tools: only `list_issues`, `get_open_work`, `delegate_task` |
| `Abo.Pm/Agents/SpecialistAgent.cs` | No `checkout_task` — workspace is initialized automatically via `InitializeWorkspaceAsync()`; no `take_notes`/`read_notes`; `move_wiki_page` is available; `complete_task` uses sentinel pattern |
| `Abo.Core/Core/AvailableRoles.cs` | 5 roles defined: `Role_Productmanager`, `Role_Architect`, `Role_Developer`, `Role_QA`, `Role_Releaseengineer` |
| `Abo.Pm/Program.cs` | Only `ManagerAgent` is registered as `IAgent`; no `HelloWorldAgent`, no `QuizAgent` |
| `Abo.Pm/Tools/` (directory) | Only 5 global tools: `GetSystemTimeTool`, `StartIssueTool`, `ListActiveIssuesTool`, `GetEnvironmentsTool`, `GetOpenWorkTool` |
| `Abo.Pm/Tools/Connector/` (directory) | 19 connector tools; includes `MoveWikiPageTool`; no `checkout_task`, `take_notes`, `read_notes` |
| `Abo.Core/Core/AgentSentinels.cs` | Sentinel `[COMPLETE_TASK_RESULT]:` used for `complete_task` short-circuit |

---

## 3. agents.md — Required Changes

**Current file:** `Abo.Pm/Docs/agents.md`

### 3.1 Remove Obsolete Agents

The following agents **no longer exist** in `Program.cs` and should be **removed entirely** from the documentation:
- `HelloWorldAgent` — not registered, not in codebase
- `QuizAgent` — not registered, not in codebase

### 3.2 Fix ManagerAgent Properties

| Property | Current Doc | Actual Code | Fix |
|---|---|---|---|
| `RequiresCapableModel` | `Yes (true)` | `false` | Change to `No (false)` |
| `RequiresReviewModel` | Not mentioned | `false` | Add: `No (false)` |
| Tools listed | `list_issues`, `get_open_work`, `get_roles`, `get_system_time`, `delegate_task` | `list_issues`, `get_open_work`, `delegate_task` | Remove `get_roles` and `get_system_time` |
| Workflow step 2 | "Determine the required role using `get_roles`." | Role is auto-resolved by `WorkflowEngine` | Remove step referencing `get_roles` |

### 3.3 Fix SpecialistAgent

| Area | Current Doc | Actual Code | Fix |
|---|---|---|---|
| Lifecycle tools | Lists `checkout_task`, `complete_task`, `request_ceo_help`, `take_notes`, `read_notes` | Only `complete_task`, `request_ceo_help` | Remove `checkout_task`, `take_notes`, `read_notes` |
| `complete_task` description | Basic description | Uses `AgentSentinels.CompleteTaskResult` sentinel — `resultNotes` returned directly to user, no extra LLM round-trip | Update description to mention direct output |
| Connector tools | Does not list `move_wiki_page` | `MoveWikiPageTool` is mounted in `InitializeWorkspaceAsync` | Add `move_wiki_page` |
| Workspace initialization | Docs say "Call `checkout_task`…" (step 2 of workflow) | `InitializeWorkspaceAsync()` is called **automatically** by `ManagerAgent.HandleDelegateTaskAsync` before the loop | Update workflow: remove checkout_task step, add note that workspace is auto-initialized |
| Global Information Tools | Lists `get_system_time`, `get_environments` | No global tools allowed for SpecialistAgent in code (`// No global tools currently allowed`) | Remove this section |

### 3.4 Fix Roles Table

The table must reflect `Abo.Core/Core/AvailableRoles.cs` (authoritative), not the outdated `Data/Roles/roles.json`:

| RoleId | Title | Allowed Tools (Authoritative from AvailableRoles.cs) |
|---|---|---|
| `Role_Productmanager` | Product Manager | `list_issues`, `get_issue`, `add_issue_comment`, `get_wiki_page`, `read_file`, `list_dir`, `search_wiki` |
| `Role_Architect` | Software Architect | `read_file`, `list_dir`, `search_regex`, `get_issue`, `add_issue_comment`, `get_wiki_page`, `create_wiki_page`, `update_wiki_page`, `search_wiki` |
| `Role_Developer` | Developer | `read_file`, `write_file`, `delete_file`, `list_dir`, `mkdir`, `git`, `dotnet`, `python`, `search_regex`, `http_get`, `get_issue`, `add_issue_comment`, `get_wiki_page`, `update_wiki_page`, `search_wiki` |
| `Role_QA` | QA Engineer | `read_file`, `list_dir`, `git`, `dotnet`, `python`, `search_regex`, `http_get`, `get_issue`, `add_issue_comment`, `get_wiki_page`, `create_wiki_page`, `update_wiki_page`, `search_wiki` |
| `Role_Releaseengineer` | Release Engineer | `read_file`, `list_dir`, `git`, `get_issue`, `add_issue_comment` |

**Key differences from old docs:**
- `Role_Developer` now has `get_wiki_page`, `update_wiki_page`, `search_wiki` (was missing in old docs)
- `Role_QA` now has `create_wiki_page`, `update_wiki_page`, `search_wiki` (was missing in old docs)
- `Role_Releaseengineer` is now listed (was missing from old role table)

### 3.5 Fix Global Tools Table (Implementation Section)

Old docs listed `get_roles` — this tool does not exist. Corrected table:

| Tool | Class | Description |
|---|---|---|
| `get_system_time` | `GetSystemTimeTool` | Returns the current UTC system time. |
| `start_issue` | `StartIssueTool` | Starts a new issue instance. |
| `list_issues` | `ListActiveIssuesTool` | Lists all active issues across all configured environments. |
| `get_environments` | `GetEnvironmentsTool` | Lists all configured connector environments. |
| `get_open_work` | `GetOpenWorkTool` | Returns structured, prioritized open work items. |

### 3.6 Add Sentinel Section

Add a new section explaining the sentinel-based loop termination pattern (see Section 6 below for content).

---

## 4. tools.md — Required Changes

**Current file:** `Abo.Pm/Docs/tools.md`

### 4.1 Remove Non-Existent Tools

The following tools are documented but **do not exist** in the codebase:

| Tool | Section | Reason to Remove |
|---|---|---|
| `checkout_task` | Connector Tools | Replaced by automatic `InitializeWorkspaceAsync()` |
| `take_notes` | Connector Tools | Removed from codebase |
| `read_notes` | Connector Tools | Removed from codebase |
| `create_process` | PMO Tools | Not in `Tools/` directory |
| `update_process` | PMO Tools | Not in `Tools/` directory |
| `check_bpmn` | PMO Tools | Not in `Tools/` directory |
| `upsert_role` | PMO Tools | Not in `Tools/` directory |
| `get_roles` | PMO Tools | Not in `Tools/` directory |
| `get_environments` | PMO Tools | Exists but not in the PMO section (move to correct Global Tools section) |
| `ask_multiple_choice` | General Tools | `HelloWorldAgent` is removed |

### 4.2 Remove Quiz Tools (entire section)

The entire **Quiz Tools** section should be removed. The `QuizAgent` and its tools are not part of the current `Abo.Pm` project.

Tools to remove:
- `get_random_question`
- `ask_quiz_question`
- `add_quiz_question`
- `get_quiz_topics`
- `update_quiz_score`
- `get_quiz_leaderboard`
- `subscribe_quiz` / `unsubscribe_quiz`

### 4.3 Update `complete_task` Description

**Current:** `"Parameters: nextStepId (optional, string) – ID of the next BPMN step"`

**Correct:**
- Parameters: `resultNotes` (string, **required**), `keyword` (string, optional) — for decision gateways with multiple transitions
- The `resultNotes` are returned **directly** to the user/chat (no extra LLM round-trip) via the `AgentSentinels.CompleteTaskResult` sentinel pattern
- `resultNotes` are also added as an issue comment
- Remove reference to `nextStepId` — it does not exist in current implementation

### 4.4 Add `move_wiki_page` Documentation

Add after `update_wiki_page`:

```
### `move_wiki_page`
- **Class**: `MoveWikiPageTool` (`/Tools/Connector/MoveWikiPageTool.cs`)
- **Description**: Moves (and optionally renames) an existing wiki page to a new parent location.
- **Parameters**:
  - `pathOrId` (string, required) – For filesystem wiki: relative markdown file path. For XpectoLive wiki: the Page ID.
  - `newPathOrParentId` (string, required) – For filesystem wiki: relative path of the target parent directory. For XpectoLive wiki: the target parent Page ID. Use empty string to move to root.
  - `newTitle` (string, optional) – New title for the page. For filesystem wiki, this also determines the new filename slug.
```

### 4.5 Fix PMO Section

The only global PMO tools that actually exist are:
- `start_issue` (`StartIssueTool`) — keep
- `list_issues` (`ListActiveIssuesTool`) — keep, but note it's also available as a connector tool
- `get_open_work` (`GetOpenWorkTool`) — keep
- `get_environments` (`GetEnvironmentsTool`) — keep
- `get_system_time` (`GetSystemTimeTool`) — move to Global Tools section

Remove: `create_process`, `update_process`, `check_bpmn`, `upsert_role`, `get_roles`

### 4.6 Update General Tools Section

Remove `ask_multiple_choice` (HelloWorldAgent removed). Keep only `get_system_time`.

---

## 5. architecture.md — Required Changes

**Current file:** `Abo.Pm/Docs/architecture.md`

### 5.1 Fix Secure Connector Section

**Current (incorrect):**
```
1. The agent calls `checkout_task` with a `issueId`.
2. ABO resolves the configured environment...
3. A `LocalWindowsConnector` is instantiated...
```

**Correct:**
```
1. ManagerAgent calls `SpecialistAgent.InitializeWorkspaceAsync()` automatically before the agent loop.
2. ABO resolves the configured environment (ConnectorEnvironment) from environments.json.
3. A `LocalWorkspaceConnector` is instantiated and bound to the environment's directory.
4. All connector tools are mounted: filesystem, shell, issue tracker, and wiki tools.
5. After the task is completed (complete_task sentinel detected), the connector is released.
```

Also fix the ASCII diagram:

**Current:**
```
[SpecialistAgent]
  ↓ checkout_task(issueId)
```

**Correct:**
```
[ManagerAgent]
  ↓ InitializeWorkspaceAsync(issueId)  [called automatically before loop]
[SpecialistAgent]
  ↓ connector tools bound
```

### 5.2 Fix Directory Structure

The current `/Directory Structure` section still references old paths/subdirs. Verify and update:
- Remove references to `/Data/Issues/` (these are managed externally in the issue tracker now, not as local files)
- The connector now uses `LocalWorkspaceConnector` not `LocalWindowsConnector` (check actual class name)

### 5.3 Remove Outdated Agent List

The architecture section mentions `QuizAgent` and `HelloWorldAgent` in context. Remove these and ensure only `ManagerAgent` and `SpecialistAgent` are referenced.

### 5.4 Fix Connector Tool Table

Add `move_wiki_page` / `MoveWikiPageTool` row to the Available Connector Tools table.

---

## 6. New Content: Sentinel-Based Loop Termination

Add this to both `agents.md` (Implementation section) and potentially `architecture.md`:

```markdown
### Sentinel-Based Loop Termination

The agent loop uses a sentinel string convention for clean termination without extra LLM round-trips:

- **`complete_task` sentinel** (`AgentSentinels.CompleteTaskResult` = `[COMPLETE_TASK_RESULT]:`):
  - `SpecialistAgent.HandleCompleteTaskAsync` returns the sentinel prefix + `resultNotes`.
  - The `Orchestrator.RunAgentLoopAsync` detects this prefix and immediately returns `resultNotes` to the caller.
  - **No extra LLM synthesis call is made** — the user sees the agent's `resultNotes` directly.
  - `resultNotes` are also persisted as an issue comment before the sentinel is returned.
  
- **`delegate_task` sentinel** (`[TERMINATE_MANAGER_LOOP]`):
  - `ManagerAgent.HandleDelegateTaskAsync` returns this prefix after the specialist completes.
  - The `Orchestrator` ends the manager's agent loop.
```

---

## 7. Developer Checklist

### Files to Modify

```
Abo.Pm/Docs/agents.md
  ├── Remove: HelloWorldAgent section
  ├── Remove: QuizAgent section
  ├── Fix: ManagerAgent RequiresCapableModel = false, RequiresReviewModel = false
  ├── Fix: ManagerAgent tools (remove get_roles, get_system_time from tool list)
  ├── Fix: ManagerAgent workflow (remove step 2 about get_roles)
  ├── Fix: SpecialistAgent lifecycle tools (remove checkout_task, take_notes, read_notes)
  ├── Fix: SpecialistAgent complete_task description (sentinel, resultNotes direct output)
  ├── Add: SpecialistAgent connector tool: move_wiki_page
  ├── Fix: SpecialistAgent workflow (remove checkout_task step, describe auto-init)
  ├── Remove: SpecialistAgent "Global Information Tools" section
  ├── Fix: Roles table (add Role_Releaseengineer, fix Developer/QA tool lists)
  ├── Fix: Global Tools table (remove get_roles, add get_environments)
  └── Add: Sentinel-Based Loop Termination section

Abo.Pm/Docs/tools.md
  ├── Remove: HelloWorldAgent-specific tools (ask_multiple_choice)
  ├── Remove: Entire Quiz Tools section (8 tools)
  ├── Remove: PMO tools that don't exist (create_process, update_process, check_bpmn, upsert_role, get_roles)
  ├── Fix: complete_task parameters (resultNotes required, keyword optional; remove nextStepId)
  ├── Fix: complete_task description (sentinel pattern, direct output to user)
  ├── Remove: checkout_task documentation
  ├── Remove: take_notes documentation
  ├── Remove: read_notes documentation
  └── Add: move_wiki_page documentation

Abo.Pm/Docs/architecture.md
  ├── Fix: Secure Connector section (checkout_task → InitializeWorkspaceAsync)
  ├── Fix: ASCII diagram (remove checkout_task flow)
  ├── Fix: Connector Tool table (add move_wiki_page/MoveWikiPageTool)
  └── Remove: References to HelloWorldAgent/QuizAgent
```

### Notes for Developer
- Do **not** change `Abo.Pm/Docs/workflows.md` — it accurately describes the workflow steps and transitions.
- Do **not** change `Abo.Pm/Docs/configuration.md` — it is still accurate.
- Do **not** change `Abo.Pm/Docs/services.md` — it is largely still accurate (note: QuizService section could be reviewed separately but is not in scope here).
- The `Data/Roles/roles.json` file is outdated compared to `Abo.Core/Core/AvailableRoles.cs`. The Developer should either delete it or update it to match — but this is a separate concern from the docs update.

---

## 8. Summary of Stale Documentation Root Causes

1. **`HelloWorldAgent` / `QuizAgent` removed**: These were likely separated into a different project (`Ideas/Abo.Quiz`), but docs were not cleaned up.
2. **`checkout_task` → `InitializeWorkspaceAsync`**: The refactoring that made workspace initialization automatic was not reflected in docs.
3. **`take_notes` / `read_notes` removed**: These convenience tools were removed but docs were not updated.
4. **New tools added without doc updates**: `move_wiki_page` was added (issue #58) but `tools.md` was updated via a solution plan wiki page, not in the actual `tools.md` file.
5. **Role drift**: `AvailableRoles.cs` evolved (added `Role_Releaseengineer`, gave `Developer` wiki tools, gave `QA` wiki tools) but `roles.json` and `agents.md` role table were not kept in sync.
6. **`complete_task` sentinel pattern**: The `resultNotes` direct output feature (issue #32) was implemented but docs still reference the old `nextStepId` parameter.
