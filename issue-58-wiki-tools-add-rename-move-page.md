# Issue #58 – Wiki Tools: Add rename/move page

## Overview

This document describes the technical plan for adding `MovePageAsync` / rename support to the wiki toolset available to all SpecialistAgents.

**Prerequisite for**: Issue #57 (move /Docs to wiki, rename/move pages to fit)

---

## Goal

Expose a `move_wiki_page` tool to agents that:
- Moves a page to a new parent location
- Optionally renames the page (changes its title)
- Works across all three wiki connector implementations

---

## Files to Change

### 1. `Abo.Core/Core/Connectors/IWikiConnector.cs`

Add a new method signature:

```csharp
Task<string> MovePageAsync(string pathOrId, string newPathOrParentId, string? newTitle = null);
```

**Parameter semantics by connector type:**

| Connector | `pathOrId` | `newPathOrParentId` | `newTitle` |
|---|---|---|---|
| FileSystem | Relative path to file (e.g., `docs/old-name.md`) | Relative path of new parent directory (or new full path) | If provided, file is renamed to slugified title |
| GitHub | Same as FileSystem – relative `.md` path | Relative new parent directory | Same as FileSystem |
| XpectoLive | Page ID | Target parent Page ID (`null` = root) | If provided, title is updated via `UpdatePageDraftAsync` |

---

### 2. `Abo.Core/Core/Connectors/FileSystemWikiConnector.cs`

Add implementation:

```csharp
public async Task<string> MovePageAsync(string pathOrId, string newPathOrParentId, string? newTitle = null)
{
    try
    {
        var sourcePath = GetFullPath(EnsureMdExtension(pathOrId));
        if (!File.Exists(sourcePath)) return $"Error: Wiki page '{pathOrId}' does not exist.";

        string targetDir;
        if (string.IsNullOrWhiteSpace(newPathOrParentId))
        {
            targetDir = _wikiRoot;
        }
        else
        {
            targetDir = GetFullPath(newPathOrParentId);
            if (!Directory.Exists(targetDir))
                Directory.CreateDirectory(targetDir);
        }

        var fileName = !string.IsNullOrWhiteSpace(newTitle)
            ? EnsureMdExtension(Regex.Replace(newTitle.ToLowerInvariant(), @"[^a-z0-9]+", "-").Trim('-'))
            : Path.GetFileName(sourcePath);

        var destPath = Path.Combine(targetDir, fileName);
        if (File.Exists(destPath) && !destPath.Equals(sourcePath, StringComparison.OrdinalIgnoreCase))
            return $"Error: Destination '{destPath}' already exists.";

        File.Move(sourcePath, destPath);
        var relativeDest = Path.GetRelativePath(_wikiRoot, destPath);
        return $"Successfully moved wiki page to: {relativeDest}";
    }
    catch (Exception ex)
    {
        return $"Error moving wiki page: {ex.Message}";
    }
}
```

---

### 3. `Abo.Core/Integrations/GitHub/GitHubWikiConnector.cs`

Add implementation (similar to `FileSystemWikiConnector` but calls `CommitAndPushAsync` after the move):

```csharp
public async Task<string> MovePageAsync(string pathOrId, string newPathOrParentId, string? newTitle = null)
{
    try
    {
        await SyncWikiAsync();

        var sourcePath = GetFullPath(EnsureMdExtension(pathOrId));
        if (!File.Exists(sourcePath)) return $"Error: Wiki page '{pathOrId}' does not exist.";

        string targetDir;
        if (string.IsNullOrWhiteSpace(newPathOrParentId))
        {
            targetDir = _cloneDir;
        }
        else
        {
            targetDir = GetFullPath(newPathOrParentId);
            if (!Directory.Exists(targetDir))
                Directory.CreateDirectory(targetDir);
        }

        var fileName = !string.IsNullOrWhiteSpace(newTitle)
            ? EnsureMdExtension(Regex.Replace(newTitle.ToLowerInvariant(), @"[^a-z0-9]+", "-").Trim('-'))
            : Path.GetFileName(sourcePath);

        var destPath = Path.Combine(targetDir, fileName);
        if (File.Exists(destPath) && !destPath.Equals(sourcePath, StringComparison.OrdinalIgnoreCase))
            return $"Error: Destination '{destPath}' already exists.";

        File.Move(sourcePath, destPath);

        var relDest = Path.GetRelativePath(_cloneDir, destPath);
        await CommitAndPushAsync($"Move wiki page: {pathOrId} -> {relDest}");

        return $"Successfully moved wiki page to: {relDest}";
    }
    catch (Exception ex)
    {
        return $"Error moving wiki page: {ex.Message}";
    }
}
```

---

### 4. `Abo.Core/Integrations/XpectoLive/XpectoLiveWikiConnector.cs`

Add implementation (delegates to the already-implemented `_client.MovePageAsync`). If `newTitle` is provided, updates the page draft before publishing:

```csharp
public async Task<string> MovePageAsync(string pathOrId, string newPathOrParentId, string? newTitle = null)
{
    try
    {
        var moveRequest = new MovePageRequest
        {
            TargetSpaceId = _spaceId,
            TargetParentId = string.IsNullOrWhiteSpace(newPathOrParentId) ? null : newPathOrParentId
        };

        await _client.MovePageAsync(_spaceId, pathOrId, moveRequest);

        if (!string.IsNullOrWhiteSpace(newTitle))
        {
            await _client.UpdatePageDraftAsync(_spaceId, pathOrId, new ContentUpdate { Title = newTitle });
            await _client.PublishPageDraftAsync(_spaceId, pathOrId);
        }

        return $"Successfully moved wiki page ID '{pathOrId}'" +
               (string.IsNullOrWhiteSpace(newTitle) ? "." : $" and renamed to '{newTitle}'.");
    }
    catch (Exception ex)
    {
        return $"Error moving wiki page: {ex.Message}";
    }
}
```

---

### 5. `Abo.Pm/Tools/Connector/MoveWikiPageTool.cs` *(new file)*

Create a new tool class following the exact same pattern as `UpdateWikiPageTool.cs`:

```csharp
using System.Text.Json;
using Abo.Core.Connectors;

namespace Abo.Tools.Connector;

public class MoveWikiPageTool : IAboTool
{
    private readonly IWikiConnector _wiki;

    public MoveWikiPageTool(IWikiConnector wiki)
    {
        _wiki = wiki;
    }

    public string Name => "move_wiki_page";
    public string Description => "Moves (and optionally renames) an existing wiki page to a new parent location.";
    public object ParametersSchema => new
    {
        type = "object",
        properties = new
        {
            pathOrId = new
            {
                type = "string",
                description = "For filesystem wiki: relative markdown file path (e.g. 'architecture.md'). For XpectoLive wiki: the Page ID."
            },
            newPathOrParentId = new
            {
                type = "string",
                description = "For filesystem wiki: relative path of the new parent directory. For XpectoLive: new parent Page ID (null/empty = move to root)."
            },
            newTitle = new
            {
                type = "string",
                description = "Optional. New title for the page. For filesystem connectors, the filename will be derived from this title."
            }
        },
        required = new[] { "pathOrId", "newPathOrParentId" }
    };

    public async Task<string> ExecuteAsync(string argumentsJson)
    {
        var doc = JsonDocument.Parse(argumentsJson);
        var pathOrId = doc.RootElement.GetProperty("pathOrId").GetString();
        var newPathOrParentId = doc.RootElement.GetProperty("newPathOrParentId").GetString();
        var newTitle = doc.RootElement.TryGetProperty("newTitle", out var nt) ? nt.GetString() : null;

        if (string.IsNullOrWhiteSpace(pathOrId)) return "Error: pathOrId is required.";
        if (newPathOrParentId == null) return "Error: newPathOrParentId is required.";

        return await _wiki.MovePageAsync(pathOrId, newPathOrParentId, newTitle);
    }
}
```

---

### 6. `Abo.Pm/Agents/SpecialistAgent.cs`

**Two changes required:**

#### a) Add `move_wiki_page` to the `connectorToolNames` array in `HandleToolCallAsync`:

```csharp
var connectorToolNames = new[] {
    "read_file", "write_file", "delete_file", "list_dir", "mkdir",
    "git", "dotnet", "python", "search_regex", "http_get",
    "list_issues", "get_issue", "create_issue", "add_issue_comment",
    "get_wiki_page", "create_wiki_page", "update_wiki_page", "search_wiki",
    "move_wiki_page"   // <-- ADD THIS
};
```

#### b) Register the tool in `InitializeWorkspaceAsync` (in the `if (_currentWiki != null)` block):

```csharp
if (_currentWiki != null)
{
    _connectorTools.Add(new GetWikiPageTool(_currentWiki));
    _connectorTools.Add(new CreateWikiPageTool(_currentWiki));
    _connectorTools.Add(new UpdateWikiPageTool(_currentWiki));
    _connectorTools.Add(new SearchWikiTool(_currentWiki));
    _connectorTools.Add(new MoveWikiPageTool(_currentWiki));  // <-- ADD THIS
}
```

---

### 7. `Abo.Pm/Docs/tools.md`

Add documentation entry for `move_wiki_page` under the **Connector Tools** section, after `update_wiki_page`:

```markdown
### `move_wiki_page`
- **Class**: `MoveWikiPageTool` (`/Tools/Connector/MoveWikiPageTool.cs`)
- **Description**: Moves (and optionally renames) an existing wiki page to a new parent location.
- **Parameters**:
  - `pathOrId` (string, **required**) – For filesystem wiki: relative markdown file path. For XpectoLive wiki: the Page ID.
  - `newPathOrParentId` (string, **required**) – For filesystem wiki: relative path of the new parent directory. For XpectoLive: new parent Page ID (empty = move to root).
  - `newTitle` (string, optional) – New title for the page. For filesystem connectors, the filename is derived from this title.
```

---

## Summary of Changes

| File | Change Type | Description |
|---|---|---|
| `Abo.Core/Core/Connectors/IWikiConnector.cs` | **Modify** | Add `MovePageAsync` method signature |
| `Abo.Core/Core/Connectors/FileSystemWikiConnector.cs` | **Modify** | Implement `MovePageAsync` using `File.Move` |
| `Abo.Core/Integrations/GitHub/GitHubWikiConnector.cs` | **Modify** | Implement `MovePageAsync` using `File.Move` + git commit/push |
| `Abo.Core/Integrations/XpectoLive/XpectoLiveWikiConnector.cs` | **Modify** | Implement `MovePageAsync` delegating to existing `_client.MovePageAsync` |
| `Abo.Pm/Tools/Connector/MoveWikiPageTool.cs` | **Create** | New `IAboTool` for `move_wiki_page` |
| `Abo.Pm/Agents/SpecialistAgent.cs` | **Modify** | Register tool in `InitializeWorkspaceAsync` + add to `connectorToolNames` |
| `Abo.Pm/Docs/tools.md` | **Modify** | Document the new tool |

---

## Notes for Developer

- The `MovePageRequest.TargetSpaceId` in XpectoLive should be set to `_spaceId` (same space, cross-space moves are not in scope for this ticket).
- For `FileSystemWikiConnector` and `GitHubWikiConnector`, a `newPathOrParentId` of `""` or `null` should move the file to the wiki root.
- The `FileSystemWikiConnector` uses `_wikiRoot` as the base; `GitHubWikiConnector` uses `_cloneDir`. Both call `GetFullPath()` which enforces path traversal protection.
- No DI registration in `Program.cs` is needed – connector tools are instantiated manually in `SpecialistAgent.InitializeWorkspaceAsync`.
- The `newPathOrParentId` parameter is marked `required` in the schema (even though XpectoLive could support `null` for "move to root") to keep the API clear. Agents that want root placement should pass an empty string.
