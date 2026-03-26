# Tools – Connector Tools (SpecialistAgent)

Connector tools are automatically mounted during `SpecialistAgent.InitializeWorkspaceAsync()`, which is called by `ManagerAgent` before the specialist agent loop starts. All filesystem paths are confined to the checked-out issue environment's `Dir`. They are located in `Abo.Pm/Tools/Connector/`.

> **Note**: Which tools are actually available depends on the role's `AllowedTools` list defined in `Abo.Core/Core/AvailableRoles.cs`. See [Roles Reference](roles-reference) for the full per-role tool list.

---

## Lifecycle Tools

These are always available to `SpecialistAgent` regardless of role.

### `complete_task`
- **Implemented in**: `SpecialistAgent.HandleCompleteTaskAsync`
- **Description**: Marks the current task in your checked-out issue as completed and updates its status. This will also terminate your session.
- **Parameters**:
  - `resultNotes` (string, **required**) – A detailed summary of the work performed, results, and any context needed by the next agent. These notes are automatically added as a comment to the issue.
  - `keyword` (string, optional) – If the current step leads to a decision gateway with multiple possible next steps, provide a keyword matching the condition name of the path to take.
- **Behavior**: Uses the `AgentSentinels.CompleteTaskResult` (`[COMPLETE_TASK_RESULT]:`) sentinel. The `resultNotes` are returned **directly** to the caller — no extra LLM synthesis round-trip. The orchestrator detects the sentinel prefix and short-circuits the loop.

### `request_ceo_help`
- **Implemented in**: `SpecialistAgent.HandleRequestCeoHelp`
- **Description**: Stops work and escalates a question or issue to the human CEO.
- **Parameters**: `message` (string, **required**)

---

## Filesystem Tools

### `read_file`
- **Class**: `ReadFileTool`
- **Description**: Reads the contents of a file using a relative path. Files are limited to 50KB by default.
- **Parameters**:
  - `relativePath` (string, **required**)
  - `important` (bool, optional) – Set to `true` to raise the size limit to 250KB for critical files.

### `write_file`
- **Class**: `WriteFileTool`
- **Description**: Writes content to a file (creates or overwrites).
- **Parameters**: `relativePath`, `content`

### `delete_file`
- **Class**: `DeleteFileTool`
- **Description**: Deletes a file from the issue directory.
- **Parameters**: `relativePath`

### `list_dir`
- **Class**: `ListDirTool`
- **Description**: Lists the contents of a directory.
- **Parameters**: `relativePath`

### `mkdir`
- **Class**: `MkDirTool`
- **Description**: Creates a new directory in the issue.
- **Parameters**: `relativePath`

### `search_regex`
- **Class**: `SearchRegexTool`
- **Description**: Searches for a regex pattern within filenames and file contents across the specified directory. Useful for finding code patterns, usages, or content across multiple files.
- **Parameters**:
  - `searchPath` (string) – Relative path to search within. Use `'.'` or empty string for the issue root.
  - `pattern` (string) – A valid .NET regular expression pattern.
  - `limitLinesPerFile` (integer, optional) – Maximum number of matching lines returned per file. Defaults to `10`.
- **Returns**: A list of files with matching lines (file path + line number + content). If a filename itself matches the pattern, it is also flagged.
- **Limits**: Results per file are capped at `limitLinesPerFile` lines and at 10 KB of output per file.

---

## Shell Tools

### `git`
- **Class**: `GitTool`
- **Description**: Executes a git command in the issue directory. The word `git` must **not** be included in the arguments.
- **Parameters**: `arguments`

### `dotnet`
- **Class**: `DotnetTool`
- **Description**: Executes a .NET CLI command in the issue directory. The word `dotnet` must **not** be included in the arguments.
- **Parameters**: `arguments`

### `python`
- **Class**: `PythonTool`
- **Description**: Runs a Python command in the issue directory. The word `python` must **not** be included in the arguments. Uses `python` on Windows (`Os: "win"`) or `python3` on Linux/macOS (`Os: "linux"` / `Os: "mac"`).
- **Parameters**: `arguments` (string) – e.g., `script.py`, `-m pytest`, `-m venv .venv`, `-m pip install -r requirements.txt`

### `shell`
- **Class**: `ShellTool`
- **Description**: Runs a named shell command (e.g., `pyenv`, `bash`, `npm`) in the project directory. Use for pyenv version management, running scripts, or tools not covered by `git`, `dotnet`, or `python`.
- **Parameters**:
  - `command` (string, **required**) – The executable/command name (e.g., `"pyenv"`, `"bash"`).
  - `arguments` (string, **required**) – Arguments to pass to the command (e.g., `"install 3.11.9"`, `"local 3.11.9"`, `"versions"`).
- **Note**: Does NOT invoke a shell interpreter — passes the command directly to `Process`. Safe from shell injection.
- **Roles**: `Developer`, `QA` only.

---

## HTTP Tool

### `http_get`
- **Class**: `HttpGetTool`
- **Description**: Sends an HTTP GET request to the specified URL and returns the HTTP status code and response body. Response is limited to 100 KB.
- **Parameters**:
  - `url` (string, **required**) – Must start with `http://` or `https://`.
  - `headers` (object, optional) – Key-value pairs, e.g. `{ "Authorization": "Bearer token" }`.
  - `timeoutSeconds` (integer, optional) – Default: `30`. Maximum: `120`.
- **Security**:
  - **SSRF Protection**: Loopback and RFC-1918 private IPs are blocked.
  - **Schema Restriction**: Only `http://` and `https://` are allowed.
  - **Response Cap**: Body truncated at 100 KB.
  - **Header Injection Prevention**: System headers cannot be overridden.
  - **Timeout Cap**: Maximum 120 seconds.

---

## Issue Tracker Tools

### `list_issues`
- **Class**: `ListIssuesTool`
- **Description**: Lists open issues from the configured issue tracker (e.g., GitHub).
- **Parameters**: `state` (optional), `labels` (optional array)

### `get_issue`
- **Class**: `GetIssueTool`
- **Description**: Retrieves the details of a specific issue by ID, optionally including comments.
- **Parameters**: `issueId`, `includeDetails` (bool, optional)

### `create_issue`
- **Class**: `CreateIssueTool`
- **Description**: Creates a new issue, feature request, or bug report. Maps `type` and `size` to issue tracker labels automatically.
- **Parameters**:
  - `title` (string, **required**) – The title of the issue.
  - `body` (string, **required**) – The detailed body description of the issue.
  - `type` (string, **required**) – The issue type. Must be one of: `feature`, `bug`, `improvement`, `task`, `chore`. Invalid values are rejected with an error.
  - `size` (string, optional) – Relative size estimate: `S`, `M`, `L`.
- **Type storage**: As of [#188](https://github.com/issues/188), `type` is stored as a **GitHub Projects V2 single-select field** named `"Type"` — not as a label. `IssueRecord.Type` is populated reliably on both open and closed issues via the Projects V2 enrichment pass.

### `add_issue_comment`
- **Class**: `AddIssueCommentTool`
- **Description**: Adds a comment to an existing issue.
- **Parameters**: `issueId`, `body`

### `update_issue`
- **Class**: `UpdateIssueTool`
- **Description**: Updates the title, body, and/or type of an existing issue. Use this to standardize issue titles to the format `type: component: reason` (5–15 words), rephrase the body, and correct the issue type during triage.
- **Parameters**:
  - `issueId` (string, **required**) – The ID or number of the issue to update.
  - `title` (string, optional) – New title for the issue.
  - `body` (string, optional) – New body/description for the issue.
  - `type` (string, optional) – Correct or set the issue type. Must be one of: `feature`, `bug`, `improvement`, `task`, `chore`. Invalid values are rejected with an error.
- **Type storage**: As of [#188](https://github.com/issues/188), setting `type` writes to the dedicated **GitHub Projects V2 `"Type"` single-select field** — not to GitHub issue labels. No label manipulation occurs. `IssueRecord.Type` is a first-class property populated from the Projects V2 field.
- **Roles with access**: `Role_Productmanager`

### `create_sub_issue`
- **Class**: `CreateSubIssueTool`
- **Description**: Creates a new sub-issue linked to a parent issue. The sub-issue automatically inherits the parent's project and environment label. A `parent: <id>` label is added for tracking, and GitHub's native sub-issue link is established where available.
- **Parameters**:
  - `parentIssueId` (string, **required**) – The numeric ID of the parent issue.
  - `title` (string, **required**) – The title of the sub-issue.
  - `body` (string, **required**) – The detailed body description.
  - `type` (string, **required**) – The issue type. Must be one of: `feature`, `bug`, `improvement`, `task`, `chore`. Invalid values are rejected with an error.
  - `size` (string, optional) – Relative size estimate: `S`, `M`, `L`.
- **Type storage**: As of [#188](https://github.com/issues/188), `type` is stored as a **GitHub Projects V2 single-select field** named `"Type"` — not as a label. `IssueRecord.Type` is populated reliably on both open and closed issues via the Projects V2 enrichment pass.
- **Roles with access**: `Role_Architect`

---

## Wiki Tools

### `get_wiki_page`
- **Class**: `GetWikiPageTool`
- **Description**: Retrieves the contents of a wiki page.
- **Parameters**: `pathOrId` – For filesystem/GitHub wiki: relative markdown file path. For XpectoLive: the Page ID.

### `create_wiki_page`
- **Class**: `CreateWikiPageTool`
- **Description**: Creates a new wiki page.
- **Parameters**: `title`, `content`, `parentPathOrId` (optional)

### `update_wiki_page`
- **Class**: `UpdateWikiPageTool`
- **Description**: Updates the contents of an existing wiki page. **Warning: Overwrites entirely.**
- **Parameters**: `pathOrId`, `content`

### `move_wiki_page`
- **Class**: `MoveWikiPageTool`
- **Description**: Moves (and optionally renames) an existing wiki page to a new parent location.
- **Parameters**:
  - `pathOrId` (string, **required**) – For filesystem wiki: relative markdown file path. For XpectoLive: the Page ID.
  - `newPathOrParentId` (string, **required**) – For filesystem wiki: relative path of target parent directory. For XpectoLive: the target parent Page ID. Use empty string for root.
  - `newTitle` (string, optional) – New title for the page. For filesystem wiki, this also determines the new filename slug.
- **Behavior by connector**:
  - **FileSystemWikiConnector** / **GitHubWikiConnector**: Uses `File.Move` to relocate the `.md` file; creates the target directory if it does not exist; commits and pushes with message `"Move wiki page: {source} -> {dest}"`.
  - **XpectoLiveWikiConnector**: Delegates to `_client.MovePageAsync`. If `newTitle` is provided, additionally calls `UpdatePageDraftAsync` + `PublishPageDraftAsync`.

### `search_wiki`
- **Class**: `SearchWikiTool`
- **Description**: Searches for content or titles in the configured wiki.
- **Parameters**: `query`

---

*See also: [Tools Overview](tools-overview) | [PMO Tools](tools-pmo) | [SpecialistAgent](agents-specialist-agent) | [Roles Reference](roles-reference) | [Connectors](architecture-connectors)*
