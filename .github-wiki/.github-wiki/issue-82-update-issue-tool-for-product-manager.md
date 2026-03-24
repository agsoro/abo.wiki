# Issue #82 — Architecture Plan: `update_issue` Tool for Product Manager Role

## Overview

Add an `update_issue` tool to the `Role_Productmanager` agent so the PM can standardize issue titles and bodies to a defined format without manual intervention.

**Title standard:** `feature/bug/improvement: component: short-reason` (5–15 words)  
**Body standard:** Concise, technical, actionable — no filler, all necessary context.

---

## Current State Analysis

| Area | Current State |
|---|---|
| `IIssueTrackerConnector.UpdateIssueAsync` | ✅ Already exists — `title` and `body` are optional params |
| `GitHubIssueTrackerConnector.UpdateIssueAsync` | ✅ Implemented (PATCH endpoint) |
| `FileSystemIssueTrackerConnector.UpdateIssueAsync` | ✅ Implemented |
| `UpdateIssueTool.cs` | ❌ Does not exist in `Abo.Pm/Tools/Connector/` |
| `SpecialistAgent.cs` — `connectorToolNames` array | ❌ `"update_issue"` not listed |
| `SpecialistAgent.cs` — `InitializeWorkspaceAsync()` | ❌ `UpdateIssueTool` not registered |
| `AvailableRoles.cs` — `Role_Productmanager.AllowedTools` | ❌ `"update_issue"` not listed |

---

## Required Changes

### 1. CREATE: `Abo.Pm/Tools/Connector/UpdateIssueTool.cs`

New tool class following the same pattern as `AddIssueCommentTool.cs` and `CreateIssueTool.cs`.

```csharp
using System.Text.Json;
using Abo.Core.Connectors;

namespace Abo.Tools.Connector;

public class UpdateIssueTool : IAboTool
{
    private readonly IIssueTrackerConnector _connector;

    public UpdateIssueTool(IIssueTrackerConnector connector)
    {
        _connector = connector;
    }

    public string Name => "update_issue";

    public string Description =>
        "Updates the title and/or body of an existing issue in the configured issue tracker. " +
        "Use this to standardize issue titles to the format: 'type: component: reason' (5–15 words), " +
        "where type is one of: feature, bug, improvement. " +
        "Rephrase the body to a concise, technical description covering only what is necessary.";

    public object ParametersSchema => new
    {
        type = "object",
        properties = new
        {
            issueId = new { type = "string", description = "The ID or number of the issue to update." },
            title = new { type = "string", description = "Optional. New title for the issue. Should follow format: 'type: component: short-reason' (5–15 words)." },
            body = new { type = "string", description = "Optional. New body for the issue. Should be concise, technical, and complete." }
        },
        required = new[] { "issueId" },
        additionalProperties = false
    };

    public async Task<string> ExecuteAsync(string argumentsJson)
    {
        try
        {
            var args = JsonSerializer.Deserialize<Dictionary<string, string>>(argumentsJson);
            if (args == null || !args.TryGetValue("issueId", out var issueId))
                return "Error: issueId parameter is required.";

            args.TryGetValue("title", out var title);
            args.TryGetValue("body", out var body);

            var updated = await _connector.UpdateIssueAsync(issueId, title: title, body: body);
            return JsonSerializer.Serialize(updated, new JsonSerializerOptions { WriteIndented = true });
        }
        catch (Exception ex)
        {
            return $"Error parsing arguments: {ex.Message}";
        }
    }
}
```

**Key design decisions:**
- Only `issueId` is required; `title` and `body` are optional so the PM can update either one or both.
- The method signature mirrors `IIssueTrackerConnector.UpdateIssueAsync` — only passes `title`/`body` (no state/labels/project manipulation from this tool, which is handled by the workflow engine).
- Returns the full updated `IssueRecord` serialized as JSON for confirmation.

---

### 2. MODIFY: `Abo.Pm/Agents/SpecialistAgent.cs`

**Change A** — `InitializeWorkspaceAsync()`: Register the new tool after `AddIssueCommentTool`:

```csharp
_connectorTools.Add(new AddIssueCommentTool(_currentIssueTracker));
_connectorTools.Add(new UpdateIssueTool(_currentIssueTracker));   // ← ADD THIS LINE
```

**Change B** — `HandleToolCallAsync()`: Add `"update_issue"` to `connectorToolNames` array:

```csharp
var connectorToolNames = new[] {
    "read_file", "write_file", "delete_file", "list_dir", "mkdir",
    "git", "dotnet", "python", "search_regex", "http_get",
    "list_issues", "get_issue", "create_issue", "add_issue_comment",
    "update_issue",       // ← ADD THIS ENTRY
    "get_wiki_page", "create_wiki_page", "update_wiki_page",
    "move_wiki_page", "search_wiki"
};
```

---

### 3. MODIFY: `Abo.Core/Core/AvailableRoles.cs`

In `Role_Productmanager.AllowedTools`, add `"update_issue"`:

```csharp
AllowedTools = new List<string> {
    "list_issues", "get_issue", "add_issue_comment",
    "update_issue",     // ← ADD THIS ENTRY
    "get_wiki_page", "read_file", "list_dir", "search_wiki"
}
```

---

## Files to Change — Summary

| File | Action | Notes |
|---|---|---|
| `Abo.Pm/Tools/Connector/UpdateIssueTool.cs` | **CREATE** | New `IAboTool` implementation |
| `Abo.Pm/Agents/SpecialistAgent.cs` | **MODIFY** | 2 changes: tool registration + tool name array |
| `Abo.Core/Core/AvailableRoles.cs` | **MODIFY** | Add `"update_issue"` to PM allowed tools |

**No interface changes needed** — `IIssueTrackerConnector.UpdateIssueAsync` already supports title and body updates.

---

## Constraints & Notes

- The `update_issue` tool must **not** expose `state`, `labels`, `project`, or `stepId` to the PM agent — those are managed exclusively by the workflow engine (`HandleCompleteTaskAsync`).
- The `title` and `body` are both optional, but at least one should be provided for the call to be meaningful; this is left as agent judgment (not enforced at tool level to keep the implementation minimal).
- The tool follows the same namespace (`Abo.Tools.Connector`) and `using` patterns as all other connector tools.

---

## Acceptance Criteria

1. `UpdateIssueTool.cs` exists in `Abo.Pm/Tools/Connector/` with `Name == "update_issue"`.
2. `SpecialistAgent.InitializeWorkspaceAsync()` instantiates `UpdateIssueTool` and adds it to `_connectorTools`.
3. `SpecialistAgent.HandleToolCallAsync()` includes `"update_issue"` in `connectorToolNames`.
4. `AvailableRoles.Role_Productmanager.AllowedTools` includes `"update_issue"`.
5. Project compiles without errors (`dotnet build`).
6. A PM agent executing with `update_issue` on a test issue updates title/body correctly via the GitHub API.
