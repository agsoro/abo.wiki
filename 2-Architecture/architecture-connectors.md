# Connectors

ABO uses a **connector pattern** to give the `SpecialistAgent` secure, confined access to filesystems, shells, issue trackers, and wikis.

---

## Table of Contents

- [LocalWorkspaceConnector](#localworkspaceconnector)
- [Available Connector Tools](#available-connector-tools)
- [Wiki Connectors](#wiki-connectors)
- [Issue Tracker Connectors](#issue-tracker-connectors)
- [HttpGet Security Architecture](#httpget-security-architecture)

## LocalWorkspaceConnector

The primary connector for filesystem and shell operations. It is instantiated automatically by `ManagerAgent.HandleDelegateTaskAsync` (via `SpecialistAgent.InitializeWorkspaceAsync`) before the agent loop starts.

```
[ManagerAgent]
  ↓ InitializeWorkspaceAsync(issueId)   [called automatically before loop]
[SpecialistAgent]
  ↓ connector tools bound to environment Dir
[LocalWorkspaceConnector]
  ↓ read_file / write_file / git / dotnet / python / shell / search_regex / http_get ...
[Filesystem (confined to Dir) / External HTTP (SSRF-protected)]
```

### Workspace Initialization Flow

1. `ManagerAgent` resolves the issue from configured environments via `environments.json`.
2. A `LocalWorkspaceConnector` is instantiated, bound to the environment's `Dir`.
3. All filesystem, shell, issue tracker, and wiki connector tools are mounted.
4. The `SpecialistAgent` loop begins — all relative paths are rooted to `Dir`.
5. After `complete_task`, the connector is released and the loop terminates.

---

## Available Connector Tools

| Tool | Class | Description |
|---|---|---|
| `read_file` | `ReadFileTool` | Read a file by relative path |
| `write_file` | `WriteFileTool` | Write/create a file |
| `patch_file` | `PatchFileTool` | Apply a unified diff/patch to selectively update file contents without full rewrite. |
| `delete_file` | `DeleteFileTool` | Delete a file |
| `list_dir` | `ListDirTool` | List directory contents |
| `mkdir` | `MkDirTool` | Create a new directory |
| `git` | `GitTool` | Execute git commands |
| `dotnet` | `DotnetTool` | Execute .NET CLI commands |
| `python` | `PythonTool` | Execute Python commands |
| `shell` | `ShellTool` | Execute named shell commands (e.g., pyenv) |
| `search_regex` | `SearchRegexTool` | Search for regex patterns across files and filenames |
| `http_get` | `HttpGetTool` | Send HTTP GET requests (SSRF-protected, 100 KB cap) |
| `list_issues` | `ListIssuesTool` | List open issues from the issue tracker |
| `get_issue` | `GetIssueTool` | Retrieve a specific issue by ID |
| `create_issue` | `CreateIssueTool` | Create a new issue |
| `add_issue_comment` | `AddIssueCommentTool` | Add a comment to an issue |
| `update_issue` | `UpdateIssueTool` | Update issue title and/or body |
| `create_sub_issue` | `CreateSubIssueTool` | Create a sub-issue linked to a parent |
| `get_wiki_page` | `GetWikiPageTool` | Retrieve a wiki page |
| `create_wiki_page` | `CreateWikiPageTool` | Create a new wiki page |
| `update_wiki_page` | `UpdateWikiPageTool` | Update an existing wiki page |
| `move_wiki_page` | `MoveWikiPageTool` | Move/rename a wiki page |
| `search_wiki` | `SearchWikiTool` | Search the configured wiki |

> **Note:** Role-based tool restrictions apply. Each role's `AllowedTools` list determines which connector tools are available. See [Roles Reference](../3-Agents/roles-reference).

---

## Wiki Connectors

The wiki connector is selected based on the environment's `Wiki.Type` in `environments.json`:

| Wiki Type | Connector Class | Description |
|---|---|---|
| `filesystem` | `FileSystemWikiConnector` | Reads/writes `.md` files under `{Dir}/{Wiki.RootPath}` |
| `github` | `GitHubWikiConnector` | Reads/writes wiki pages via git clone/push. `Wiki.RootPath` = `owner/repo` |
| `xpectolive` | `XpectoLiveWikiConnector` | Delegates to `XpectoLiveWikiClient`. `Wiki.RootPath` = Space ID |

---

## Issue Tracker Connectors

| Tracker Type | Connector Class | Description |
|---|---|---|
| `github` | `GitHubIssueTrackerConnector` | Full GitHub API integration (REST + GraphQL for projects) |
| `filesystem` | `FileSystemIssueTrackerConnector` | Local filesystem-based issue tracking |

---

## HttpGet Security Architecture

The `http_get` tool enforces a multi-layered security model via `HttpGetSecurityHelper`:

```
[HttpGetTool.ExecuteAsync]
  ↓ URL-Parsing + Parameter-Validation
[LocalWorkspaceConnector.HttpGetAsync]
  ↓ Schema-Check (http/https only)
  ↓ SSRF-Check: HttpGetSecurityHelper.CheckSsrfAsync(uri)
    ├── Loopback-Hostname-Block (localhost, 127.0.0.1, [::1])
    ├── Direct IP: IPAddress.IsLoopback() + IsPrivateIpAddress()
    └── DNS-Resolution: all addresses checked (RFC-1918 bitmasks)
  ↓ HttpClient.SendAsync (ResponseHeadersRead)
  ↓ Body-Truncation (max 100 KB)
[External HTTP Target / Error Response]
```

**Security rules:**
- **SSRF Protection**: Loopback and RFC-1918 private IPs are blocked (`10.x`, `172.16-31.x`, `192.168.x`, `169.254.x`).
- **Schema Restriction**: Only `http://` and `https://` are allowed.
- **Response Cap**: Response body truncated at 100 KB.
- **Header Injection Prevention**: System headers cannot be overridden.
- **Timeout Cap**: Maximum timeout is 120 seconds.

---

*See also: [Connector Tools Reference](../4-Tools/tools-connector) | [Environments Configuration](../5-Configuration/configuration-environments)*

---

| Property | Value |
|---|---|
| Last Updated | 2025-01-27 |
| Audience | Developers |
| Maintained By | Architecture Team |