# Architecture Plan — Issue #83: Create Sub-Issue Tool for Role_Architect

## Summary

This document outlines the technical plan for adding a `create_sub_issue` tool to `Role_Architect` so that the Architect agent can create child issues linked to a parent issue. Sub-issues must:

- Automatically inherit the parent issue's `Project`.
- Be linked to the parent using GitHub's native **Sub-issues API** (GraphQL mutation).
- Block the parent issue from being picked up while any sub-issues remain in early workflow states (`open`, `planned`, `work`, `review`).

---

## Design Decisions

### 1. New Tool: `CreateSubIssueTool`

A dedicated `CreateSubIssueTool` (tool name: `create_sub_issue`) will be created rather than extending the existing `CreateIssueTool`. Reasons:
- Clear separation of concerns.
- Parent issue ID is a **required** concept only meaningful in this context.
- It auto-resolves project, type, and env labels from the parent — different behavior.

**Location:** `Abo.Pm/Tools/Connector/CreateSubIssueTool.cs`

**Parameters:**

| Parameter      | Type   | Required | Description                                                        |
|----------------|--------|----------|--------------------------------------------------------------------|
| `parentIssueId`| string | ✅       | The ID (number) of the parent issue.                               |
| `title`        | string | ✅       | Title of the new sub-issue.                                        |
| `body`         | string | ✅       | Detailed markdown body of the new sub-issue.                       |
| `type`         | string | ✅       | Issue type label, e.g. `bug`, `feature`.                           |
| `size`         | string | ❌       | Optional relative size estimate, e.g. `S`, `M`, `L`.              |

**Behavior:**
1. Fetch the parent issue via `IIssueTrackerConnector.GetIssueAsync(parentIssueId)`.
2. Extract `Project` from the parent.
3. Call `CreateIssueAsync(...)` with the parent's project inherited, using the `env` label from the parent.
4. Link the newly created issue as a GitHub sub-issue of the parent via the GraphQL mutation `addSubIssue`.
5. Return the created sub-issue's details as JSON.

---

### 2. GitHub Sub-Issues API Integration

GitHub provides a native **Sub-issues API** via GraphQL. The connector must support this.

**New method on `IIssueTrackerConnector`:**

```csharp
Task<bool> AddSubIssueAsync(string parentIssueNodeId, string childIssueNodeId);
```

**Implementation in `GitHubIssueTrackerConnector`:**

```graphql
mutation AddSubIssue($parentIssueId: ID!, $childIssueId: ID!) {
  addSubIssue(input: { issueId: $parentIssueId, subIssueId: $childIssueId }) {
    issue { id number }
    subIssue { id number }
  }
}
```

> Note: GitHub's Sub-issues API is available via `addSubIssue` GraphQL mutation. This requires the `project` and `issue` scopes.

---

### 3. `AvailableRoles.cs` Update

Add `create_sub_issue` to `Role_Architect`'s `AllowedTools`:

```csharp
AllowedTools = new List<string>
{
    "read_file", "list_dir", "search_regex",
    "get_issue", "add_issue_comment",
    "get_wiki_page", "create_wiki_page", "update_wiki_page", "search_wiki",
    "create_sub_issue"   // ← new
}
```

---

### 4. Blocking Logic in `GetOpenWorkTool`

The parent issue must be **skipped** (not shown as actionable) if it has open sub-issues in any of these states: `open`, `planned`, `work`, `review`.

**Approach:**
- After loading all open issues, detect "parent-child" relationships by checking for a `parent: <issueId>` label on child issues.
- For each issue, if any child issue has a step in the "blocking" states, mark the parent as blocked.
- Blocked parents are filtered out from the work list (or shown with a `⛔ Blocked by open sub-issues` warning).

**Blocking states (non-terminal):** `open`, `planned`, `work`, `review`

**Non-blocking / terminal states:** `done`, `invalid`, `check`, `waiting customer`

> Note: `check` (Release Engineer step) is treated as non-blocking since the sub-issue is effectively completed from a development perspective. This is a pragmatic choice that can be revised.

**Changes required in `GetOpenWorkTool.ExecuteAsync`:**

```
After loading activeIssues:
1. Build a parent-children map using Labels["parent: <id>"].
2. For each issue, check if it has any children that are in blocking states.
3. If yes → filter out from the output (or annotate it as blocked).
```

---

## Files to Modify / Create

| File | Action | Description |
|------|--------|-------------|
| `Abo.Pm/Tools/Connector/CreateSubIssueTool.cs` | **CREATE** | New tool implementation |
| `Abo.Core/Core/Connectors/IIssueTrackerConnector.cs` | **MODIFY** | Add `AddSubIssueAsync` method |
| `Abo.Core/Integrations/GitHub/GitHubIssueTrackerConnector.cs` | **MODIFY** | Implement `AddSubIssueAsync` via GraphQL |
| `Abo.Core/Core/AvailableRoles.cs` | **MODIFY** | Add `create_sub_issue` to `Role_Architect.AllowedTools` |
| `Abo.Pm/Tools/GetOpenWorkTool.cs` | **MODIFY** | Add blocking logic for parent issues with open sub-issues |

---

## Implementation Notes

### `CreateSubIssueTool` — Detailed Flow

```
1. Parse args: parentIssueId, title, body, type, [size]
2. connector.GetIssueAsync(parentIssueId)
   → if null → return error
3. Extract parent.Project, parent env label
4. Build additionalLabels: ["env: <parentEnv>"]  (if env label present on parent)
5. connector.CreateIssueAsync(title, body, type, size, additionalLabels, project: parent.Project, stepId: "open")
6. connector.AddSubIssueAsync(parent.NodeId, createdIssue.NodeId)
7. Return JSON of created issue
```

### `GetOpenWorkTool` Blocking Logic — Pseudo-code

```csharp
// Build parent → children map
var childrenByParentId = activeIssues
    .Where(i => i.Labels.Any(l => l.StartsWith("parent: ")))
    .GroupBy(i => ExtractLabelValue(i.Labels, "parent"))
    .ToDictionary(g => g.Key!, g => g.ToList());

// Determine which parents are blocked
var blockedIssueIds = new HashSet<string>();
foreach (var (parentId, children) in childrenByParentId)
{
    var hasBlockingChild = children.Any(c =>
    {
        var childStep = WorkflowEngine.ResolveStepIdFallback(c);
        return IsBlockingState(childStep);
    });
    if (hasBlockingChild) blockedIssueIds.Add(parentId);
}

// Filter out blocked parent issues
activeIssues = activeIssues
    .Where(i => !blockedIssueIds.Contains(i.Id))
    .OrderBy(...)
    .ToList();
```

Where `IsBlockingState` returns `true` for `open`, `planned`, `work`, `review`.

---

## Sub-Issue Label Convention

To track the parent-child relationship (in addition to GitHub's native linking), child issues are labeled:

```
parent: <parentIssueId>
```

This is already supported by `ListActiveIssuesTool` and `StartIssueTool` (the `parent: ` label pattern is used there). `CreateSubIssueTool` will follow the same convention by adding this label during creation.

---

## Non-Goals / Out of Scope

- This does **not** affect `FileSystemIssueTrackerConnector` — `AddSubIssueAsync` can return `true` trivially as a no-op for filesystem trackers since native sub-issue linking is a GitHub concept.
- No UI/API changes needed beyond the tool exposure.
- No changes to the workflow step definitions.

---

## Dependencies / Risks

| Risk | Mitigation |
|------|------------|
| GitHub sub-issues API (`addSubIssue`) might not be available on all GitHub plans | Implement gracefully: if the GraphQL mutation fails, log a warning but still return the created issue (label-based parent tracking still works). |
| `parent: ` label collisions with numeric parent IDs | Use raw Issue ID (number) as the parent label value, consistent with existing conventions. |
| Blocking logic may hide parent issues from agents unexpectedly | Output a clear `⛔ Blocked by open sub-issues` annotation in `GetOpenWorkTool` so the work queue remains transparent. |

---

*Created for Issue #83 by Software Architect*
