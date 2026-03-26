# Issue #218 — `UpdateIssueTool`: Pass `type` Directly to Connector, Remove Label Manipulation

## Summary

Part of the #188 epic — persist issue type in a dedicated field instead of a label.

This issue removes the label-manipulation workaround in `UpdateIssueTool.ExecuteAsync` (the `GetIssueAsync` prefetch + `existing.Labels` mutation block) and replaces it with a clean `typeToSet` variable passed directly to `_connector.UpdateIssueAsync(..., type: typeToSet)`. The `labels` local variable is removed entirely from this method.

---

## Dependency Status ✅ All Satisfied

| Issue | Description | Status |
|-------|-------------|--------|
| #215  | `IssueRecord`: add `Type` property | ✅ **Done** — `IssueRecord.Type` exists in `Abo.Core/Contracts/Models/IssueRecord.cs` |
| #216  | `IIssueTrackerConnector` + connectors: add `type` param to `UpdateIssueAsync` | ✅ **Done** — interface and both connectors have `string? type = null` |
| #217  | `GitHubIssueTrackerConnector`: read/write type via Projects V2 | ✅ **Done** — `GitHubIssueTrackerConnector.UpdateIssueAsync` has the `type` parameter |

All blockers are resolved. This issue is **ready for implementation**.

---

## File to Change

**`Abo.Pm/Tools/Connector/UpdateIssueTool.cs`** — single file, no other files require changes.

---

## Current Behavior (to be removed)

```csharp
string[]? labels = null;

// ... title/body parsing ...

if (args.TryGetValue("type", out var typeElement) && typeElement.ValueKind == JsonValueKind.String)
{
    var newType = typeElement.GetString();
    if (!IssueType.IsValid(newType))
        return $"Error: Invalid type '{newType}'. Allowed values: {string.Join(", ", IssueType.AllowedValues)}.";

    // ❌ DELETE: prefetch + label manipulation
    var existing = await _connector.GetIssueAsync(issueId);
    if (existing != null)
    {
        existing.Labels.RemoveAll(l => l.StartsWith("type: ", StringComparison.OrdinalIgnoreCase));
        existing.Labels.Add($"type: {newType}");
        labels = existing.Labels.ToArray();
    }
}

var updated = await _connector.UpdateIssueAsync(issueId, title: title, body: body, labels: labels);
```

---

## New Behavior (to be implemented)

```csharp
// ✅ Replace the entire type-handling block with:
string? typeToSet = null;
if (args.TryGetValue("type", out var typeElement) && typeElement.ValueKind == JsonValueKind.String)
{
    var newType = typeElement.GetString();
    if (!IssueType.IsValid(newType))
        return $"Error: Invalid type '{newType}'. Allowed values: {string.Join(", ", IssueType.AllowedValues)}.";
    typeToSet = newType;
}

// ✅ Pass type directly; remove the labels parameter entirely
var updated = await _connector.UpdateIssueAsync(issueId, title: title, body: body, type: typeToSet);
```

---

## Detailed Change Checklist

1. **Delete** the `string[]? labels = null;` local variable declaration.
2. **Delete** the `GetIssueAsync` prefetch call inside the `type` handling block.
3. **Delete** the `existing.Labels.RemoveAll(...)` and `existing.Labels.Add(...)` lines.
4. **Delete** the `labels = existing.Labels.ToArray();` assignment.
5. **Add** `string? typeToSet = null;` variable before the type parsing block.
6. **Change** the type block to only assign `typeToSet = newType;` after validation.
7. **Change** the `UpdateIssueAsync` call:
   - From: `_connector.UpdateIssueAsync(issueId, title: title, body: body, labels: labels)`
   - To:   `_connector.UpdateIssueAsync(issueId, title: title, body: body, type: typeToSet)`
8. **No changes** to `ParametersSchema` — the `type` enum field stays as-is.

---

## What Does NOT Change

- `ParametersSchema` — the `type` enum property stays exactly as defined.
- `IIssueTrackerConnector` interface — already has `string? type = null` (done in #216).
- `GitHubIssueTrackerConnector` — already handles `type` via Projects V2 (done in #217).
- `FileSystemIssueTrackerConnector` — already handles `type` field assignment (done in #216).
- No other callers of `UpdateIssueAsync` are affected (they use named parameters and don't pass `labels` for type purposes).

---

## Architecture Notes

- The `GetIssueAsync` prefetch was only needed to read `existing.Labels` in order to splice the `type:` label in/out. Since type is now a first-class field on `IssueRecord` and a first-class parameter on `UpdateIssueAsync`, this round-trip is no longer needed for type updates.
- The `labels` parameter on `UpdateIssueAsync` remains available for other code paths (e.g., environment label management in `SpecialistAgent.cs`) — this change only removes `labels` from `UpdateIssueTool`.
- Passing `type: null` to `UpdateIssueAsync` is a no-op (the connector only updates type when the parameter is non-null), so the call is safe even when the caller does not provide a `type` argument.

---

## Size

`size: S` — single-file change, straightforward substitution with no logic complexity.
