# SpecialistAgent

The `SpecialistAgent` is a dynamically instantiated worker agent. It takes on a specific role (e.g., Software Architect, Developer, QA Engineer) delegated by the `ManagerAgent`.

---

## Table of Contents

- [Properties](#properties)
- [Lifecycle](#lifecycle)
- [Loop-Limit Behaviour](#loop-limit-behaviour)
- [Lifecycle Tools](#lifecycle-tools)
- [Connector Tools](#connector-tools)
- [Workflow Instructions](#workflow-instructions)

## Properties

| Property | Value |
|---|---|
| **Class** | `Abo.Agents.SpecialistAgent` |
| **Description** | "A dynamically instantiated agent taking on a specific expert role to complete a delegated task." |
| **RequiresCapableModel** | `true` — uses `Config:CapableModelName` |
| **RequiresReviewModel** | `true` if role title contains "review", "qa", "test", or "validation" |
| **Registered in DI** | ❌ No — dynamically instantiated by `ManagerAgent` |
| **Available to AgentSupervisor** | ❌ No |

---

## Lifecycle

1. `ManagerAgent` instantiates `SpecialistAgent` with role title, systemPrompt, and allowedTools.
2. `SpecialistAgent.InitializeWorkspaceAsync()` is called automatically.
3. `Orchestrator.RunAgentLoopAsync(specialist, ...)` executes the specialist's loop.
4. Agent calls `complete_task` with `resultNotes` (and optionally `keyword`), **or** calls `postpone_task`.
5. On `complete_task`: `resultNotes` are posted as an issue comment; the issue advances to the next workflow step. `[COMPLETE_TASK_RESULT]:` sentinel detected — loop terminates.
6. On `postpone_task`: `contextNotes` are posted as an issue comment; issue state is **unchanged**. `[POSTPONE_TASK_RESULT]:` sentinel detected — loop terminates.

---

## Loop-Limit Behaviour

The Orchestrator enforces a maximum of **200 loops** per agent session. At **loop 180 (90% threshold)**, a warning message is injected:

| Option | Action | Outcome |
|---|---|---|
| **A — Commit** | Call `complete_task` with partial `resultNotes` | Workflow advances normally |
| **B — Postpone** | Call `create_sub_issue`, then `postpone_task` with `contextNotes` | Issue stays in current step |
| **C — Discard** | Call `postpone_task` with a note explaining why work is discarded | Issue stays in current step |

---

## Lifecycle Tools

These tools are always available regardless of role:

### `complete_task`
Marks the current task as completed and advances the workflow. **Terminates the agent session.**

| Parameter | Type | Description |
|---|---|---|
| `resultNotes` | string | Detailed summary of work done. Posted as an issue comment automatically. |
| `keyword` | string | Required at decision gateways with multiple transitions. |

### `postpone_task`
Suspends work on the current task **without advancing the workflow**. Posts a context comment and exits the agent session gracefully.

| Parameter | Type | Description |
|---|---|---|
| `contextNotes` | string | Detailed summary posted as an issue comment. Must include what was completed, sub-issues created, and what remains for the next agent. |

### `request_ceo_help`
Stops work and escalates to the human CEO.

| Parameter | Type | Description |
|---|---|---|
| `message` | string | The question or issue requiring CEO input. |

---

## Connector Tools

Connector tools are mounted during `InitializeWorkspaceAsync()`. Which tools are available depends on the role's `AllowedTools` list. See [Roles Reference](roles-reference).

### Filesystem & Shell
| Tool | Description |
|---|---|
| `read_file` | Read a file by relative path. Supports `important` flag for 250KB limit. |
| `write_file` | Write/create a file. |
| `delete_file` | Delete a file. |
| `list_dir` | List directory contents. |
| `mkdir` | Create a new directory. |
| `git` | Execute git commands (omit the word `git`). |
| `dotnet` | Execute .NET CLI commands (omit the word `dotnet`). |
| `python` | Execute Python commands (omit the word `python`). |
| `search_regex` | Search for regex patterns across files and filenames. |
| `http_get` | HTTP GET request (SSRF-protected, 100 KB cap). |

### Issue Tracker
| Tool | Description |
|---|---|
| `list_issues` | List open issues from the configured issue tracker. |
| `get_issue` | Retrieve a specific issue by ID. |
| `create_issue` | Create a new issue, feature, or bug. |
| `add_issue_comment` | Add a comment to an existing issue. |
| `update_issue` | Update the title and/or body of an existing issue. |
| `create_sub_issue` | Create a sub-issue linked to a parent issue. |

### Wiki
| Tool | Description |
|---|---|
| `get_wiki_page` | Retrieve the contents of a wiki page. |
| `create_wiki_page` | Create a new wiki page. |
| `update_wiki_page` | Update an existing wiki page. |
| `move_wiki_page` | Move (and optionally rename) a wiki page. |
| `search_wiki` | Search for content or titles in the configured wiki. |

---

## Workflow Instructions

1. **Get Issue**: Read the issue via `issueId` provided in your instructions.
2. **Execute**: Use tools to perform your work. All relative paths root in the checked-out directory.
3. **Complete**: Call `complete_task` with `resultNotes`. If approaching the loop limit and cannot complete, call `postpone_task` instead.

---

*See also: [ManagerAgent](./agents-manager-agent) | [Connector Tools Reference](../4-Tools/tools-connector) | [Roles Reference](./roles-reference) | [Workflows Overview](../7-Workflows/workflows-overview)*

---

| Property | Value |
|---|---|
| Last Updated | 2025-01-27 |
| Audience | Developers |
| Maintained By | Architecture Team |