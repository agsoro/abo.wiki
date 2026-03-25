# SpecialistAgent

The `SpecialistAgent` is a dynamically instantiated worker agent. It takes on a specific role (e.g., Software Architect, Developer, QA Engineer) delegated by the `ManagerAgent`.

---

## Properties

| Property | Value |
|---|---|
| **Class** | `Abo.Agents.SpecialistAgent` |
| **Description** | "A dynamically instantiated agent taking on a specific expert role to complete a delegated task." |
| **RequiresCapableModel** | `true` — uses `Config:CapableModelName` |
| **RequiresReviewModel** | `true` if role title contains "review", "qa", "test", or "validation" (case-insensitive); uses `Config:ReviewModelName` |
| **Registered in DI** | ❌ No — dynamically instantiated by `ManagerAgent.HandleDelegateTaskAsync` |
| **Available to AgentSupervisor** | ❌ No |

---

## Lifecycle

The `SpecialistAgent` lifecycle is fully managed by `ManagerAgent`:

1. `ManagerAgent` instantiates `SpecialistAgent` with role title, systemPrompt, and allowedTools.
2. `SpecialistAgent.InitializeWorkspaceAsync()` is called automatically — no `checkout_task` needed.
3. `Orchestrator.RunAgentLoopAsync(specialist, ...)` executes the specialist's loop.
4. Agent calls `complete_task` with `resultNotes` (and optionally `keyword`), **or** calls `postpone_task` to suspend work gracefully.
5. On `complete_task`: `resultNotes` are posted as an issue comment; the issue advances to the next workflow step. `[COMPLETE_TASK_RESULT]:` sentinel detected — loop terminates immediately.
6. On `postpone_task`: `contextNotes` are posted as an issue comment; issue state is **unchanged**; `[POSTPONE_TASK_RESULT]:` sentinel detected — loop terminates immediately. Next agent session can resume from the context comment.

---

## Loop-Limit Behaviour

The Orchestrator enforces a maximum of **200 loops** per agent session. At **loop 180 (90% threshold)**, a warning message is injected into the LLM's context, instructing it to choose one of three exit strategies:

| Option | Action | Outcome |
|---|---|---|
| **A — Commit** | Call `complete_task` with partial `resultNotes` | Workflow advances normally |
| **B — Postpone** | Optionally call `create_sub_issue`, then call `postpone_task` with `contextNotes` | Issue stays in current step; context comment posted for next session |
| **C — Discard** | Call `postpone_task` with a note explaining why work is discarded | Same as postpone |

If the LLM ignores the warning and all 200 loops are exhausted, the existing fallback `"Error: Max agent loops reached."` is returned (no regression).

---

## Lifecycle Tools

These tools are always available (regardless of role):

### `complete_task`
Marks the current task as completed and advances the workflow. **Terminates the agent session.**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `resultNotes` | string | ✅ Yes | Detailed summary of work done. Posted as an issue comment and stored for the next agent. |
| `keyword` | string | ⚠️ Conditional | Required at decision gateways with multiple transitions. Must match a `ConditionName` from the current step's transitions. |

> `resultNotes` are returned **directly** to the caller — no extra LLM synthesis call is made.  
> Do **not** call `add_issue_comment` to duplicate the resultNotes content — it is added automatically.

### `postpone_task`
Suspends work on the current task **without advancing the workflow**. Posts a context comment and exits the agent session gracefully. **Terminates the agent session.**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `contextNotes` | string | ✅ Yes | Detailed summary posted as an issue comment. Must include: what was completed, what sub-issues were created (with IDs), and what remains with guidance for the next agent. |

> The issue `stepId`, `state`, and labels are left **completely unchanged** after `postpone_task`.  
> The `[POSTPONE_TASK_RESULT]:` sentinel is detected by the Orchestrator, which returns `[POSTPONED] <contextNotes>` to the caller.  
> Use `create_sub_issue` before calling `postpone_task` to decompose remaining work into smaller, scoped tasks.

### `request_ceo_help`
Stops work and escalates to the human CEO.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `message` | string | ✅ Yes | The question or issue requiring CEO input. |

---

## Connector Tools

Connector tools are mounted automatically during `InitializeWorkspaceAsync()` and are accessible after initialization. All paths are confined to the checked-out environment's `Dir`.

> Which tools are available depends on the role's `AllowedTools` list. See [Roles Reference](roles-reference).

### Filesystem & Shell
| Tool | Description |
|---|---|
| `read_file` | Read a file by relative path. Supports `important` flag to raise size limit to 250KB. |
| `write_file` | Write/create a file. |
| `delete_file` | Delete a file. |
| `list_dir` | List directory contents. |
| `mkdir` | Create a new directory. |
| `git` | Execute git commands (omit the word `git`). |
| `dotnet` | Execute .NET CLI commands (omit the word `dotnet`). |
| `python` | Execute Python commands (omit the word `python`). |
| `search_regex` | Search for regex patterns across files and filenames. |
| `http_get` | HTTP GET request to external endpoints (SSRF-protected, 100 KB cap). |

### Issue Tracker
| Tool | Description |
|---|---|
| `list_issues` | List open issues from the configured issue tracker. |
| `get_issue` | Retrieve a specific issue by ID (with or without comments). |
| `create_issue` | Create a new issue, feature, or bug. |
| `add_issue_comment` | Add a comment to an existing issue. |
| `update_issue` | Update the title and/or body of an existing issue. |
| `create_sub_issue` | Create a sub-issue linked to a parent issue. |

### Wiki
| Tool | Description |
|---|---|
| `get_wiki_page` | Retrieve the contents of a wiki page. |
| `create_wiki_page` | Create a new wiki page. |
| `update_wiki_page` | Update an existing wiki page (overwrites). |
| `move_wiki_page` | Move (and optionally rename) a wiki page. |
| `search_wiki` | Search for content or titles in the configured wiki. |

---

## Workflow Instructions (from SystemPrompt)

1. **Get Issue**: Read the issue via `issueId` provided in your instructions.
2. **Execute**: Use tools to perform your work. All relative paths root in the checked-out directory.
3. **Complete**: Call `complete_task` with `resultNotes`. If there are multiple next steps (decision gateway), also provide `keyword` matching the condition name. If approaching the loop limit and cannot complete, call `postpone_task` instead.

**Security rule**: Do not attempt to bypass relative path confinement.

---

*See also: [ManagerAgent](agents-manager-agent) | [Connector Tools Reference](tools-connector) | [Roles Reference](roles-reference) | [Workflows](workflows-overview) | [Solution Plan #167 — Graceful Loop-Limit Handling](issue-167-graceful-loop-limit-handling-specialist-agent)*
