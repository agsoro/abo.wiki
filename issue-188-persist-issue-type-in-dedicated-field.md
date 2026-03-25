# Issue #188 — Persist Issue Type in Dedicated Field

## Summary

The issue `type` (e.g., `feature`, `bug`, `improvement`, `task`, `chore`) is currently stored **only** as a GitHub label (`type: <value>`). Labels are removed when issues are completed, causing type data to be **permanently lost** for closed issues. This improvement migrates type storage to a persistent, dedicated field so the type survives the full issue lifecycle.

**Directive**: Store type **only** in the dedicated field. Do NOT use labels for type anymore.

---

## Analysis

### Problem

| Aspect | Current State |
|--------|--------------|
| Storage | `type: improvement` label on GitHub issue |
| Read | Parsed from labels in `GitHubIssue.ToRecord()` |
| Persistence | ❌ Lost when labels are stripped on issue completion |
| `IssueRecord.Type` | ❌ No `Type` property exists on `IssueRecord` |
| Closed issue type | Shows `Unknown` / empty string |

### Options Considered

| Option | Feasibility | Notes |
|--------|------------|-------|
| **GitHub native Issue Types** (org-level GraphQL beta) | ⚠️ Uncertain | Org-level only, in beta; requires `issueTypes` GraphQL query; would be ideal but availability is not guaranteed for all orgs/users |
| **GitHub Projects V2 custom single-select field** | ✅ Recommended | Follows existing `Status` field pattern; persistent; queryable on closed issues; works for orgs and user repos alike |
| Embed in issue title (convention) | ❌ Rejected | Already exists as convention but not machine-readable reliably |
| Structured body prefix | ❌ Rejected | Fragile, parseable but not queryable |

### Chosen Approach: GitHub Projects V2 Custom Field ("Type")

The `GitHubIssueTrackerConnector` already uses GitHub Projects V2 GraphQL API to store and read `Status` (mapped to `StepId`). The **exact same pattern** is extended to also read/write a `Type` single-select field in the project.

- **Persistent**: Stored on the project item, not the issue. Survives label removal and issue closure.
- **Queryable**: Available via GraphQL `fieldValues` alongside `Status`.
- **Consistent**: No new API surface; extends the existing `EnrichIssuesWithProjectFieldsAsync` / `SyncProjectV2Async` pattern.
- **Clean**: No labels used for type — single source of truth.

---

## Required Changes

### 1. `IssueRecord.cs` — Add `Type` Property

**File**: `Abo.Core/Contracts/Models/IssueRecord.cs`

Add a `Type` property to `IssueRecord`:

```csharp
public string Type { get; set; } = string.Empty;
```

This is the in-memory representation read by agents and tools. It will be populated from the Projects V2 `Type` field.

---

### 2. `GitHubIssueTrackerConnector.cs` — Core Changes

**File**: `Abo.Core/Integrations/GitHub/GitHubIssueTrackerConnector.cs`

#### 2a. Cache the `Type` field alongside `Status`

Extend the `_projectStatuses` cache and the `ParseProjectsV2` method to also parse and cache the `Type` field's `id` and its option name→id mapping:

```csharp
// Existing: Dictionary<projectTitle, Dictionary<statusName, (fieldId, optionId)>>
private static readonly Dictionary<string, Dictionary<string, (string fieldId, string optionId)>> _projectStatuses = ...;

// New: Dictionary<projectTitle, (typeFieldId, Dictionary<typeName, optionId>)>
private static readonly Dictionary<string, (string TypeFieldId, Dictionary<string, string> TypeOptions)> _projectTypeFields
    = new(StringComparer.OrdinalIgnoreCase);
```

In `ParseProjectsV2`, look for a field named `"Type"` (in addition to `"Status"`) and populate `_projectTypeFields`.

#### 2b. Extend enrichment cache

Extend the enrichment cache to also persist `Type`:

```csharp
// OLD:
private static readonly Dictionary<string, (string Project, string StepId, DateTime CachedAt)> _enrichmentCache = ...;

// NEW:
private static readonly Dictionary<string, (string Project, string StepId, string Type, DateTime CachedAt)> _enrichmentCache = ...;
```

#### 2c. `EnrichIssuesWithProjectFieldsAsync` — Read `Type` field

In the GraphQL query used by `EnrichIssuesWithProjectFieldsAsync`, the `fieldValues` fragment already returns `ProjectV2ItemFieldSingleSelectValue` nodes. Extend the parsing loop to also detect and read the `Type` field:

```graphql
# The existing query already returns all single-select field values via:
fieldValues(first: 10) {
  nodes {
    ... on ProjectV2ItemFieldSingleSelectValue {
      name
      field { ... on ProjectV2FieldCommon { name } }
    }
  }
}
```

In the parsing loop, check for `field.name == "Type"` (case-insensitive) and set `issue.Type = optName`.

Update the enrichment cache write-back to include `Type`:
```csharp
_enrichmentCache[issue.Id] = (issue.Project, issue.StepId, issue.Type, DateTime.UtcNow);
```

And the cache read-back to apply `Type`:
```csharp
if (string.IsNullOrEmpty(issue.Type)) issue.Type = cached.Type;
```

#### 2d. `SyncProjectV2Async` — Write `Type` field

After syncing `Status` (step), also sync the `Type` field when `issue.Type` is set:

```csharp
// After the Status update block:
if (targetItemNodeId != null && !string.IsNullOrWhiteSpace(targetGithubTitle) && !string.IsNullOrWhiteSpace(issue.Type))
{
    if (_projectTypeFields.TryGetValue(targetGithubTitle, out var typeField)
        && typeField.TypeOptions.TryGetValue(issue.Type, out var typeOptionId))
    {
        var updateTypeMut = @"mutation($projectId: ID!, $itemId: ID!, $fieldId: ID!, $optionId: String!) {
            updateProjectV2ItemFieldValue(input: {
                projectId: $projectId, itemId: $itemId, fieldId: $fieldId,
                value: { singleSelectOptionId: $optionId }
            }) { projectV2Item { id } }
        }";
        await SendGraphQLRequestAsync(new {
            query = updateTypeMut,
            variables = new {
                projectId = _projectNodeIds[targetGithubTitle],
                itemId = targetItemNodeId,
                fieldId = typeField.TypeFieldId,
                optionId = typeOptionId
            }
        }, throwGraphQLErrors: false);
    }
}
```

#### 2e. `CreateIssueAsync` — Remove type label, pass type via IssueRecord

- Remove the line: `if (!string.IsNullOrWhiteSpace(type)) labelsList.Add($"type: {type}");`
- After creating the issue, set `record.Type = type` before calling `SyncProjectV2Async`.

#### 2f. `UpdateIssueAsync` — Accept and propagate `type`

Add a `string? type = null` parameter to `UpdateIssueAsync` (both interface and implementation):
```csharp
Task<IssueRecord> UpdateIssueAsync(string issueId, string? title = null, string? body = null, string? state = null, string[]? labels = null, string? project = null, string? stepId = null, string? type = null);
```

When `type != null`, set `record.Type = type` before calling `SyncProjectV2Async`.

#### 2g. `GitHubIssue.ToRecord()` — Remove type label parsing

No longer extract type from labels. `IssueRecord.Type` will be empty after `ToRecord()` and populated by `EnrichIssuesWithProjectFieldsAsync`.

---

### 3. `IIssueTrackerConnector.cs` — Update `UpdateIssueAsync` Signature

**File**: `Abo.Core/Core/Connectors/IIssueTrackerConnector.cs`

```csharp
Task<IssueRecord> UpdateIssueAsync(string issueId, string? title = null, string? body = null,
    string? state = null, string[]? labels = null, string? project = null,
    string? stepId = null, string? type = null);
```

---

### 4. `FileSystemIssueTrackerConnector.cs` — Implement `type` in `UpdateIssueAsync` and `CreateIssueAsync`

**File**: `Abo.Core/Core/Connectors/FileSystemIssueTrackerConnector.cs`

- `CreateIssueAsync`: Set `issue.Type = type` instead of adding `type: {type}` label.
- `UpdateIssueAsync`: Accept `string? type = null`; when set, apply `issue.Type = type`.
- Remove label-based type storage (`type: {type}` label) from both methods.

---

### 5. `UpdateIssueTool.cs` — Route type through connector parameter, not labels

**File**: `Abo.Pm/Tools/Connector/UpdateIssueTool.cs`

Instead of manipulating labels to update type, pass `type` directly to `UpdateIssueAsync`:

```csharp
// OLD: label manipulation
existing.Labels.RemoveAll(l => l.StartsWith("type: ", StringComparison.OrdinalIgnoreCase));
existing.Labels.Add($"type: {newType}");
labels = existing.Labels.ToArray();
...
await _connector.UpdateIssueAsync(issueId, title: title, body: body, labels: labels);

// NEW: pass type as parameter
await _connector.UpdateIssueAsync(issueId, title: title, body: body, type: newType);
```

Remove the label-based `type` handling entirely from this tool.

---

### 6. `CreateIssueTool.cs` — No type in labels

**File**: `Abo.Pm/Tools/Connector/CreateIssueTool.cs`

No changes required to the tool itself — type already flows through `CreateIssueAsync(type: ...)`. The connector change handles dropping the label.

---

### 7. `CreateSubIssueTool.cs` — No type in labels

**File**: `Abo.Pm/Tools/Connector/CreateSubIssueTool.cs`

No changes required to the tool itself — same as above.

---

### 8. GitHub Projects V2 Setup (Manual/Infrastructure)

A `Type` single-select field must exist in each GitHub Projects V2 board used by the system. The field must be named exactly **`Type`** and contain the following options (matching `IssueType.AllowedValues`):

| Option |
|--------|
| `feature` |
| `bug` |
| `improvement` |
| `task` |
| `chore` |

This is a **one-time manual setup** in the GitHub Projects UI (or via the GraphQL `createProjectV2Field` mutation). The connector will gracefully degrade (skip type sync) if the field does not exist.

---

### 9. Wiki Update: `tools-connector.md`

Update documentation for `create_issue`, `create_sub_issue`, and `update_issue` to reflect:
- Type is now stored in a dedicated persistent Projects V2 field, not as a label
- The `type` field in `IssueRecord` is now reliably populated on all issues (open and closed)

---

## Affected Files Summary

| File | Change |
|------|--------|
| `Abo.Core/Contracts/Models/IssueRecord.cs` | Add `Type` property |
| `Abo.Core/Core/Connectors/IIssueTrackerConnector.cs` | Add `type` param to `UpdateIssueAsync` |
| `Abo.Core/Core/Connectors/FileSystemIssueTrackerConnector.cs` | Store type in `Type` field; remove type label; add `type` param to `UpdateIssueAsync` |
| `Abo.Core/Integrations/GitHub/GitHubIssueTrackerConnector.cs` | Remove type label; read/write type via Projects V2 field; extend cache; extend `UpdateIssueAsync` |
| `Abo.Pm/Tools/Connector/UpdateIssueTool.cs` | Pass `type` directly to connector; remove label manipulation |
| `Abo.Pm/Tools/Connector/CreateIssueTool.cs` | No tool-level changes; connector handles label removal |
| `Abo.Pm/Tools/Connector/CreateSubIssueTool.cs` | No tool-level changes |
| `.github-wiki/tools-connector.md` | Update type field documentation |

### No Changes Required
- `IssueType.cs` — canonical type constants unchanged
- `GitHubIntegrationConfig.cs` / `ConnectorEnvironment.cs` — no new config needed

---

## Data Flow After Implementation

```
Create/Update Issue
  → tool passes type string to connector
  → connector sets issue.Type = type (no label)
  → SyncProjectV2Async writes to Projects V2 "Type" field

Get/List Issues
  → GitHubIssue.ToRecord() → IssueRecord.Type = "" (empty)
  → EnrichIssuesWithProjectFieldsAsync reads Projects V2 fieldValues
  → Finds "Type" field → sets IssueRecord.Type = "improvement"
  → Cache stores (Project, StepId, Type, CachedAt)
```

---

## Graceful Degradation

- If the `Type` field does not exist in a project, the sync step is a no-op (type sync is skipped).
- `IssueRecord.Type` remains empty string (not null) when the field is absent.
- `FileSystemIssueTrackerConnector` stores type directly on the `IssueRecord` JSON — no project board needed.

---

## Sub-Issues

| # | Title | Size | Type |
|---|-------|------|------|
| TBD | Add `Type` property to `IssueRecord` | S | task |
| TBD | Extend `IIssueTrackerConnector.UpdateIssueAsync` with `type` parameter | S | task |
| TBD | Implement type persistence in `GitHubIssueTrackerConnector` (Projects V2 field read/write) | M | improvement |
| TBD | Update `FileSystemIssueTrackerConnector` for persistent `Type` field | S | task |
| TBD | Update `UpdateIssueTool` to pass `type` directly (remove label manipulation) | S | improvement |
| TBD | Update wiki `tools-connector.md` | S | task |

---

*Issue: #188 | Planned for: release-next | Created by: Software Architect*
