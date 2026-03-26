# Issue #217 — GitHubIssueTrackerConnector: Read/Write Type via Projects V2 Field

## Summary

Part of #188 — persist issue type in a dedicated field instead of a label.

This is the **core implementation** sub-issue for #188. It adds GitHub Projects V2 `Type` single-select field read/write support to `GitHubIssueTrackerConnector.cs`, following the exact same pattern as the existing `Status` / `StepId` field.

**Depends on:**
- #215 (`IssueRecord.Type` property) — ✅ **CLOSED/DONE** — confirmed present in `IssueRecord.cs`
- #216 (Interface + connector signature update for `UpdateIssueAsync`) — 🔄 **In `work`** — not yet merged

> ⚠️ **Do not start #217 until #216 is merged.** When #216 lands, `UpdateIssueAsync` in both connectors and the interface will have the `string? type = null` parameter, and `CreateIssueAsync` in `GitHubIssueTrackerConnector` will have the `type:` label removed and `record.Type = type` set. These changes are **assumed to be in place** by the time this issue is worked.

---

## Current State Analysis

### File: `Abo.Core/Integrations/GitHub/GitHubIssueTrackerConnector.cs`

#### Static caches (top of class)
```csharp
// EXISTING — status cache
private static readonly Dictionary<string, string> _projectNodeIds = new(StringComparer.OrdinalIgnoreCase);
private static readonly Dictionary<string, Dictionary<string, (string fieldId, string optionId)>> _projectStatuses
    = new(StringComparer.OrdinalIgnoreCase);

// EXISTING — enrichment cache (Project, StepId only — no Type)
private static readonly Dictionary<string, (string Project, string StepId, DateTime CachedAt)> _enrichmentCache
    = new(StringComparer.OrdinalIgnoreCase);
private static readonly TimeSpan _enrichmentCacheTtl = TimeSpan.FromSeconds(60);
```

**Missing**: `_projectTypeFields` cache for the `Type` field's id and options.

#### `ParseProjectsV2`
- Currently parses `"Status"` field only (in a loop over `fields.nodes`).
- **Missing**: parsing for `"Type"` field.

#### `FetchProjectItemsAsync` (GraphQL project item list)
- Reads `fieldValues` nodes (type = `ProjectV2ItemFieldSingleSelectValue`).
- Currently only reads `Status` → `StepId`.
- Pre-warms `_enrichmentCache` but only with `(Project, StepId)`.
- **Missing**: reading `"Type"` field value into `record.Type`, and including `Type` in the pre-warm cache write.

#### `EnrichIssuesWithProjectFieldsAsync`
- Reads `fieldValues` from GraphQL, currently only for `"Status"` → `issue.StepId`.
- Cache writes: `_enrichmentCache[issue.Id] = (issue.Project, issue.StepId, DateTime.UtcNow)`.
- Cache reads: applies `Project` and `StepId` from cache on cache-hit path.
- **Missing**: Type read from `fieldValues`, Type in cache tuple, Type in cache read-back.

#### `SyncProjectV2Async`
- Syncs `Status` field (StepId) after locating the item.
- **Missing**: Syncing the `Type` field after syncing `Status`.

#### `CreateIssueAsync` *(handled by #216)*
- Currently adds `type: {type}` label.
- After #216: label is removed, `record.Type = type` is set before `SyncProjectV2Async`.
- **No additional changes needed in #217 for `CreateIssueAsync`** — but the `SyncProjectV2Async` called from it will now write the type field (added by this issue).

#### `UpdateIssueAsync` *(handled by #216)*
- After #216: signature includes `string? type = null`, `record.Type = type` is set before sync.
- **No additional changes needed in #217 for `UpdateIssueAsync`.**

---

## Detailed Technical Plan

### Change 1: Add `_projectTypeFields` static cache

**Location**: Top of class, after `_projectStatuses` declaration.

```csharp
// Stores per-project: (TypeFieldId, Dictionary<typeName, optionId>)
private static readonly Dictionary<string, (string TypeFieldId, Dictionary<string, string> TypeOptions)> _projectTypeFields
    = new(StringComparer.OrdinalIgnoreCase);
```

**Rationale**: Mirrors `_projectStatuses` pattern. Populated by `ParseProjectsV2`, consumed by `SyncProjectV2Async`. The `EnsureProjectsCachedAsync` guard that already gates `_projectNodeIds` also gates this cache — if `_projectNodeIds` is populated, `_projectTypeFields` is already populated too.

---

### Change 2: Extend `_enrichmentCache` tuple to include `Type`

**Location**: Top of class, the `_enrichmentCache` field declaration.

**Before**:
```csharp
private static readonly Dictionary<string, (string Project, string StepId, DateTime CachedAt)> _enrichmentCache
    = new(StringComparer.OrdinalIgnoreCase);
```

**After**:
```csharp
private static readonly Dictionary<string, (string Project, string StepId, string Type, DateTime CachedAt)> _enrichmentCache
    = new(StringComparer.OrdinalIgnoreCase);
```

**All 3 write/read locations must be updated** (see Changes 4 and 5 below).

---

### Change 3: Extend `ParseProjectsV2` to cache the `Type` field

**Location**: `ParseProjectsV2` method, inside the `foreach (var fNode in fields.GetProperty("nodes").EnumerateArray())` loop.

After (or alongside) the existing `"Status"` check, add:

```csharp
if (string.Equals(fName.GetString(), "Type", StringComparison.OrdinalIgnoreCase))
{
    var typeFieldId = fNode.GetProperty("id").GetString();
    var typeOptions = new Dictionary<string, string>(StringComparer.OrdinalIgnoreCase);
    if (fNode.TryGetProperty("options", out var typeOptsEl) && typeFieldId != null)
    {
        foreach (var opt in typeOptsEl.EnumerateArray())
        {
            var oName = opt.GetProperty("name").GetString();
            var oId = opt.GetProperty("id").GetString();
            if (oName != null && oId != null) typeOptions[oName] = oId;
        }
    }
    if (typeFieldId != null) _projectTypeFields[title] = (typeFieldId, typeOptions);
}
```

**Note**: The GraphQL query in `EnsureProjectsCachedAsync` already fetches all `ProjectV2SingleSelectField` nodes with their `options`. No GraphQL query changes needed — only the parsing loop needs extending.

**Duplicate-title protection**: The existing `_projectStatuses` duplicate-title guard (score by option count) does not need to be replicated for `_projectTypeFields` — the Type field has a fixed small set of options across all projects, so the last-write is acceptable.

---

### Change 4: Read `Type` in `FetchProjectItemsAsync` (pre-warm path)

**Location**: `FetchProjectItemsAsync`, inside the `fieldValues` parsing loop (the loop that currently only reads `"Status"`).

Add alongside the `"Status"` check:

```csharp
if (string.Equals(fName.GetString(), "Type", StringComparison.OrdinalIgnoreCase))
{
    if (fv.TryGetProperty("name", out var typeOptName))
    {
        var typeStr = typeOptName.GetString();
        if (!string.IsNullOrWhiteSpace(typeStr))
            record.Type = typeStr;
    }
}
```

**Note**: `record` is the `IssueRecord` being built in the outer loop. The type value is set directly on the record before it is added to the `results` dictionary.

**Also update the pre-warm cache write** (the line at the bottom of the inner `foreach` loop):

**Before**:
```csharp
_enrichmentCache[numStr] = (record.Project, record.StepId, DateTime.UtcNow);
```

**After**:
```csharp
_enrichmentCache[numStr] = (record.Project, record.StepId, record.Type, DateTime.UtcNow);
```

---

### Change 5: Read `Type` in `EnrichIssuesWithProjectFieldsAsync`

There are **3 sub-locations** in this method:

#### 5a. Cache-hit path — apply `Type` from cache

**Before**:
```csharp
if (string.IsNullOrEmpty(issue.Project)) issue.Project = cached.Project;
if (string.IsNullOrEmpty(issue.StepId))  issue.StepId  = cached.StepId;
```

**After**:
```csharp
if (string.IsNullOrEmpty(issue.Project)) issue.Project = cached.Project;
if (string.IsNullOrEmpty(issue.StepId))  issue.StepId  = cached.StepId;
if (string.IsNullOrEmpty(issue.Type))    issue.Type    = cached.Type;
```

#### 5b. `fieldValues` parsing loop — read `"Type"` field

Add alongside the existing `"Status"` check in the `foreach (var fv in fVals.GetProperty("nodes").EnumerateArray())` loop:

```csharp
if (fv.TryGetProperty("field", out var fNode) &&
    fNode.TryGetProperty("name", out var fName) &&
    string.Equals(fName.GetString(), "Type", StringComparison.OrdinalIgnoreCase))
{
    if (fv.TryGetProperty("name", out var typeOptName))
    {
        var typeStr = typeOptName.GetString();
        if (!string.IsNullOrWhiteSpace(typeStr))
            issue.Type = typeStr;
    }
}
```

#### 5c. Cache write-back — include `Type`

**Before**:
```csharp
_enrichmentCache[issue.Id] = (issue.Project, issue.StepId, DateTime.UtcNow);
```

**After**:
```csharp
_enrichmentCache[issue.Id] = (issue.Project, issue.StepId, issue.Type, DateTime.UtcNow);
```

---

### Change 6: Write `Type` in `SyncProjectV2Async`

**Location**: After the existing `Status` sync block (the `if (targetItemNodeId != null && !string.IsNullOrWhiteSpace(targetGithubTitle) && !string.IsNullOrWhiteSpace(stepId))` block).

Add immediately after:

```csharp
if (targetItemNodeId != null
    && !string.IsNullOrWhiteSpace(targetGithubTitle)
    && !string.IsNullOrWhiteSpace(issue.Type))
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

**Graceful degradation**: If `_projectTypeFields` does not contain the target project (field not set up in GitHub Projects UI), the `TryGetValue` returns `false` and the sync is silently skipped. `throwGraphQLErrors: false` ensures API errors don't break the flow.

---

## Files to Modify

| File | Changes |
|------|---------|
| `Abo.Core/Integrations/GitHub/GitHubIssueTrackerConnector.cs` | All 6 changes described above |

**No other files need changes for #217.** The following are handled by dependent issues:
- `IssueRecord.Type` — done in #215 ✅
- `IIssueTrackerConnector.UpdateIssueAsync` signature + both connector `UpdateIssueAsync`/`CreateIssueAsync` signature and label removal — done in #216 🔄

---

## GraphQL Queries — No Changes Needed

Both GraphQL queries already return the data needed:

### `EnsureProjectsCachedAsync` query:
```graphql
fields(first: 20) {
  nodes {
    ... on ProjectV2SingleSelectField {
      id
      name
      options { id name }
    }
  }
}
```
→ Returns all single-select fields including `"Type"` once it exists on the board. `ParseProjectsV2` just needs the new parsing block.

### `EnrichIssuesWithProjectFieldsAsync` / `FetchProjectItemsAsync` query:
```graphql
fieldValues(first: 10) {
  nodes {
    ... on ProjectV2ItemFieldSingleSelectValue {
      name
      field { ... on ProjectV2FieldCommon { name } }
    }
  }
}
```
→ Returns all single-select field values per item, including `"Type"` once populated. Only the parsing loops need extension.

> ⚠️ **One potential limit**: `fieldValues(first: 10)` currently fetches 10 field values per item. If a project board has more than 10 single-select fields, the `Type` field might be truncated. The existing codebase uses `first: 10` and currently has at minimum: `Status`. Adding `Type` means 2 relevant fields. 10 is unlikely to be a binding limit in practice, but the implementer should verify this is not exceeded given the board's total field count. If needed, increase to `first: 20`.

---

## Infrastructure Prerequisite (Manual Setup)

Before testing this implementation, the GitHub Projects V2 board(s) must have a `Type` single-select field created with these options:

| Option Name |
|-------------|
| `feature` |
| `bug` |
| `improvement` |
| `task` |
| `chore` |

This is a **one-time manual setup** in the GitHub Projects UI. Without it, the connector degrades gracefully (no type sync, no error).

---

## Interaction with `CreateIssueAsync` (post-#216)

After #216 is merged, `CreateIssueAsync` in `GitHubIssueTrackerConnector` will:
1. NOT add `type: {type}` label.
2. Set `record.Type = type` before calling `SyncProjectV2Async`.

`SyncProjectV2Async` (after this #217 implementation) will:
1. Sync `Status` field as before.
2. **Also sync `Type` field** using `_projectTypeFields`.

This means after both #216 and #217 land, the full create/update round-trip is complete.

---

## Data Flow After Implementation

```
Create/Update Issue (post-#216 + #217)
  → tool passes type string to connector
  → connector sets issue.Type = type (no label added)
  → SyncProjectV2Async:
      → syncs Status (StepId) as before
      → syncs Type via Projects V2 updateProjectV2ItemFieldValue mutation

Get/List Issues (after #217)
  → GitHubIssue.ToRecord() → IssueRecord.Type = "" (empty, no label to read)
  → FetchProjectItemsAsync (or EnrichIssuesWithProjectFieldsAsync):
      → reads fieldValues from Projects V2
      → finds field.name == "Type" → sets issue.Type = "improvement"
      → cache stores (Project, StepId, Type, CachedAt)
  → Subsequent cache-hit calls apply Type from cache
```

---

## Graceful Degradation Summary

| Scenario | Behavior |
|----------|----------|
| `Type` field not in Projects V2 board | `_projectTypeFields` empty for that project; sync skipped silently |
| `Type` option not found (value mismatch) | `TryGetValue` returns false; sync skipped silently |
| GraphQL error during type sync | `throwGraphQLErrors: false` — logged to console, not thrown |
| Issue not in any project | `targetItemNodeId == null`; skip type sync (same as Status skip) |
| `fieldValues(first: 10)` truncates Type | Rare; increase to `first: 20` if needed |

---

## Implementation Order

1. Confirm #216 is merged and `UpdateIssueAsync` has `string? type = null` in all 3 files.
2. Add `_projectTypeFields` cache field.
3. Extend `_enrichmentCache` tuple (Change 2) — **compile-check all 3 usages immediately**.
4. Add `Type` parsing in `ParseProjectsV2` (Change 3).
5. Add `Type` reading in `FetchProjectItemsAsync` (Change 4).
6. Add `Type` reading + cache in `EnrichIssuesWithProjectFieldsAsync` (Change 5).
7. Add `Type` write in `SyncProjectV2Async` (Change 6).
8. Build and verify no compilation errors.
9. (Manual) Verify the `Type` field exists in the Projects V2 board.
10. Integration test: create an issue with type, confirm it appears in Projects V2 board; read it back via list/get.

---

*Issue: #217 | Parent: #188 | Planned for: release-next | Authored by: Software Architect*
