# Issue #216 — Add `type` Parameter to `IIssueTrackerConnector.UpdateIssueAsync`

## Summary

Part of #188 — persist issue type in a dedicated field instead of a label.

This issue extends `IIssueTrackerConnector.UpdateIssueAsync` (and both connector implementations) with an optional `string? type = null` parameter. It also migrates `CreateIssueAsync` in both connectors away from label-based type storage (`labelsList.Add($"type: {type}")`) to direct field assignment (`record.Type = type` / `issue.Type = type`).

**Depends on**: #215 (`IssueRecord.Type` property — already merged, confirmed present in `IssueRecord.cs`)

---

## Current State

`IssueRecord.Type` already exists (from #215):
```csharp
// Abo.Core/Contracts/Models/IssueRecord.cs
public string Type { get; set; } = string.Empty;
```

`UpdateIssueAsync` current signatures (no `type` parameter):
```csharp
// Interface
Task<IssueRecord> UpdateIssueAsync(string issueId, string? title = null, string? body = null,
    string? state = null, string[]? labels = null, string? project = null, string? stepId = null);

// FileSystemIssueTrackerConnector
public async Task<IssueRecord> UpdateIssueAsync(string issueId, string? title = null, string? body = null,
    string? state = null, string[]? labels = null, string? project = null, string? stepId = null)

// GitHubIssueTrackerConnector
public async Task<IssueRecord> UpdateIssueAsync(string issueId, string? title = null, string? body = null,
    string? state = null, string[]? labels = null, string? project = null, string? stepId = null)
```

`CreateIssueAsync` currently adds a label for type (to be removed):
```csharp
// FileSystemIssueTrackerConnector.CreateIssueAsync (line ~86)
if (!string.IsNullOrWhiteSpace(type)) labels.Add($"type: {type}");   // ← DELETE THIS

// GitHubIssueTrackerConnector.CreateIssueAsync (line ~375)
if (!string.IsNullOrWhiteSpace(type)) labelsList.Add($"type: {type}");  // ← DELETE THIS
```

---

## Required Changes

### 1. `Abo.Core/Core/Connectors/IIssueTrackerConnector.cs`

Add `string? type = null` as the final optional parameter to `UpdateIssueAsync`:

```csharp
Task<IssueRecord> UpdateIssueAsync(
    string issueId,
    string? title = null,
    string? body = null,
    string? state = null,
    string[]? labels = null,
    string? project = null,
    string? stepId = null,
    string? type = null);   // NEW
```

No other interface changes needed — `CreateIssueAsync` already accepts `type` as a required parameter (position 3).

---

### 2. `Abo.Core/Core/Connectors/FileSystemIssueTrackerConnector.cs`

#### 2a. `UpdateIssueAsync` — Add `type` parameter

```csharp
public async Task<IssueRecord> UpdateIssueAsync(
    string issueId, string? title = null, string? body = null,
    string? state = null, string[]? labels = null, string? project = null,
    string? stepId = null, string? type = null)   // NEW PARAM
{
    // ... existing logic ...
    if (type != null) issue.Type = type;   // NEW LINE — after the other field assignments
    // ...
}
```

**Important**: Do NOT add a `type: {type}` label — set the `Type` field directly.

#### 2b. `CreateIssueAsync` — Remove label, set field

Remove:
```csharp
if (!string.IsNullOrWhiteSpace(type)) labels.Add($"type: {type}");
```

Add after `var issue = new IssueRecord { ... }`:
```csharp
if (!string.IsNullOrWhiteSpace(type)) issue.Type = type;
```

The `type: {size}` label removal is straightforward. The `labels` list no longer needs a `type:` entry.

---

### 3. `Abo.Core/Integrations/GitHub/GitHubIssueTrackerConnector.cs`

#### 3a. `UpdateIssueAsync` — Add `type` parameter

```csharp
public async Task<IssueRecord> UpdateIssueAsync(
    string issueId, string? title = null, string? body = null,
    string? state = null, string[]? labels = null, string? project = null,
    string? stepId = null, string? type = null)   // NEW PARAM
{
    // ... existing logic ...
    if (type != null) record.Type = type;   // NEW — set before SyncProjectV2Async
    await SyncProjectV2Async(record);
    // ...
}
```

**Important**: `record.Type = type` must be set **before** calling `SyncProjectV2Async`, so the type value flows into the sync logic (which reads `issue.Type` — this is the future #188 M-sized sub-issue that wires the Projects V2 field write). For now, `SyncProjectV2Async` does not yet write the Type field, but setting `record.Type` on the returned record ensures callers see the updated value immediately.

#### 3b. `CreateIssueAsync` — Remove label, set field

Remove:
```csharp
if (!string.IsNullOrWhiteSpace(type)) labelsList.Add($"type: {type}");
```

Add after `var record = ghIssue?.ToRecord(_environmentName) ?? new IssueRecord();`:
```csharp
if (!string.IsNullOrWhiteSpace(type)) record.Type = type;
```

This must be set **before** calling `SyncProjectV2Async`.

---

## Call Site Impact

All existing call sites that do NOT pass `type` are **unaffected** — the parameter is optional with default `null`.

Key call sites identified:

| File | Method | Needs update? |
|------|--------|--------------|
| `Abo.Pm/Tools/Connector/UpdateIssueTool.cs` | `UpdateIssueAsync(issueId, title, body, labels)` | No — but see note below |
| `Abo.Pm/Agents/SpecialistAgent.cs` | `UpdateIssueAsync(..., state, labels, project, stepId)` | No |
| `Abo.Tests/GitHubIssueTrackerConnectorIntegrationTests.cs` | Various `UpdateIssueAsync(...)` calls | No |

**Note on `UpdateIssueTool.cs`**: The tool currently manipulates labels to set type. A follow-on sub-issue (#188 Step 5) will update `UpdateIssueTool` to pass `type:` directly to `UpdateIssueAsync` and remove the label manipulation. This is intentionally **out of scope** for issue #216 — the label approach still compiles and works until that step lands.

---

## Non-Breaking Confirmation

- The `type` parameter is the **last** optional parameter — existing callers using positional arguments are unaffected.
- Default is `null`, meaning no type change occurs when omitted.
- Removing the `type: {type}` label from `CreateIssueAsync` only affects the JSON stored in `active_issues.json` (FileSystem) and the GitHub labels (GitHub). Since the `type:` label is currently unused by tools for reading (it's only a display label), this is safe to remove.

---

## Files to Modify

| File | Change |
|------|--------|
| `Abo.Core/Core/Connectors/IIssueTrackerConnector.cs` | Add `string? type = null` to `UpdateIssueAsync` |
| `Abo.Core/Core/Connectors/FileSystemIssueTrackerConnector.cs` | Add `type` param; set `issue.Type`; remove `type:` label from both methods |
| `Abo.Core/Integrations/GitHub/GitHubIssueTrackerConnector.cs` | Add `type` param; set `record.Type`; remove `type:` label from both methods |

---

## Out of Scope (Follow-on)

- `UpdateIssueTool.cs`: Routing `type` directly to the connector instead of label manipulation — tracked under #188 Step 5.
- `SyncProjectV2Async` writing the `Type` Projects V2 field — tracked under #188 M-sized sub-issue.
- `EnrichIssuesWithProjectFieldsAsync` reading the `Type` Projects V2 field — same sub-issue.

---

*Issue: #216 | Parent: #188 | Planned for: release-current | Authored by: Software Architect*
