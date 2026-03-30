# Tools – Connector Tools (SpecialistAgent)

Connector tools are automatically mounted during `SpecialistAgent.InitializeWorkspaceAsync()`. All filesystem paths are confined to the checked-out issue environment's `Dir`.

> **Note**: Which tools are actually available depends on the role's `AllowedTools` list defined in `Abo.Core/Core/AvailableRoles.cs`. See [Roles Reference](../3-Agents/roles-reference).

---

## Table of Contents

- [Lifecycle Tools](#lifecycle-tools)
- [Filesystem Tools](#filesystem-tools)
- [Shell Tools](#shell-tools)
- [HTTP Tool](#http-tool)
- [Issue Tracker Tools](#issue-tracker-tools)
- [Wiki Tools](#wiki-tools)

## Lifecycle Tools

These are always available to `SpecialistAgent` regardless of role.

### `complete_task`
- **Implemented in**: `SpecialistAgent.HandleCompleteTaskAsync`
- **Description**: Marks the current task as completed and updates its status. **Terminates the agent session.**
- **Parameters**:
  - `resultNotes` (string, **required**) – Detailed summary of work performed. Posted as a comment automatically.
  - `keyword` (string, optional) – Required at decision gateways with multiple transitions.

### `postpone_task`
- **Implemented in**: `SpecialistAgent.HandlePostponeTaskAsync`
- **Description**: Suspends work without advancing the workflow. Posts a context comment and exits the session.
- **Parameters**:
  - `contextNotes` (string, **required**) – Summary of work completed, sub-issues created, and what remains.

### `request_ceo_help`
- **Implemented in**: `SpecialistAgent.HandleRequestCeoHelp`
- **Description**: Stops work and escalates to the human CEO.
- **Parameters**: `message` (string, **required**)

---

## Filesystem Tools

| Tool | Class | Description |
|---|---|---|
| `read_file` | `ReadFileTool` | Read a file by relative path. Supports `important` flag for 250KB limit. |
| `write_file` | `WriteFileTool` | Write/create a file. |
| `patch_file` | `PatchFileTool` | Apply a unified diff/patch to selectively update file contents without full rewrite. |
| `delete_file` | `DeleteFileTool` | Delete a file. |
| `list_dir` | `ListDirTool` | List directory contents. |
| `mkdir` | `MkDirTool` | Create a new directory. |
| `search_regex` | `SearchRegexTool` | Search for regex patterns across files and filenames. |

---

## Shell Tools

| Tool | Class | Description |
|---|---|---|
| `git` | `GitTool` | Execute git commands (omit the word `git`). |
| `dotnet` | `DotnetTool` | Execute .NET CLI commands (omit the word `dotnet`). |
| `python` | `PythonTool` | Execute Python commands (omit the word `python`). |
| `shell` | `ShellTool` | Execute named shell commands (e.g., pyenv). Roles: `Developer`, `QA`. |

---

## HTTP Tool

### `http_get`
- **Class**: `HttpGetTool`
- **Description**: Sends an HTTP GET request. Response limited to 100 KB.
- **Parameters**:
  - `url` (string, **required**) – Must start with `http://` or `https://`.
  - `headers` (object, optional)
  - `timeoutSeconds` (integer, optional) – Default: 30. Max: 120.
- **Security**:
  - **SSRF Protection**: Loopback and RFC-1918 private IPs are blocked.
  - **Response Cap**: Body truncated at 100 KB.

---

## Issue Tracker Tools

| Tool | Class | Description |
|---|---|---|
| `list_issues` | `ListIssuesTool` | List open issues from the configured issue tracker. |
| `get_issue` | `GetIssueTool` | Retrieve a specific issue by ID. |
| `create_issue` | `CreateIssueTool` | Create a new issue. |
| `add_issue_comment` | `AddIssueCommentTool` | Add a comment to an issue. |
| `update_issue` | `UpdateIssueTool` | Update issue title/body. Roles: `Role_Productmanager`. |
| `create_sub_issue` | `CreateSubIssueTool` | Create a sub-issue. Roles: `Role_Architect`. |

---

## Wiki Tools

| Tool | Class | Description |
|---|---|---|
| `get_wiki_page` | `GetWikiPageTool` | Retrieve a wiki page. |
| `create_wiki_page` | `CreateWikiPageTool` | Create a new wiki page. |
| `update_wiki_page` | `UpdateWikiPageTool` | Update an existing wiki page. |
| `move_wiki_page` | `MoveWikiPageTool` | Move/rename a wiki page. |
| `search_wiki` | `SearchWikiTool` | Search the configured wiki. |

---

*See also: [Tools Overview](./tools-overview) | [PMO Tools](./tools-pmo) | [SpecialistAgent](../3-Agents/agents-specialist-agent) | [Roles Reference](../3-Agents/roles-reference) | [Connectors](../2-Architecture/architecture-connectors)*

---

| Property | Value |
|---|---|
| Last Updated | 2025-01-27 |
| Audience | Developers |
| Maintained By | Architecture Team |