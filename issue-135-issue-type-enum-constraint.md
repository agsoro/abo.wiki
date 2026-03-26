# Issue #135 — Issue Type: Enforce Limited Value List

> **Update (Issue #188)**: The label-based type storage described here has been superseded. As of #188, issue type is now stored in a dedicated GitHub Projects V2 single-select field named `"Type"`. Labels are no longer used for type. `IssueRecord.Type` is now a first-class property populated from the Projects V2 field. See [issue-188-persist-issue-type-in-dedicated-field](issue-188-persist-issue-type-in-dedicated-field) for full details.

---

## Summary

The `type` field used when creating and updating issues is currently a free-form string. This allows agents to use arbitrary, inconsistent type labels (e.g. `"task"`, `"chore"`, `"enhancement"`). This document specifies the technical plan to enforce a canonical, limited set of allowed values.

---

## Canonical Type List (Confirmed)

The following values are the **only** permitted issue types:

| Value | Use Case |
|-------|----------|
| `feature` | New functionality or capability |
| `bug` | A defect or incorrect behavior |
| `improvement` | Enhancement to existing functionality (non-breaking) |
| `task` | A non-feature, non-bug work item (e.g. refactoring, configuration) |
| `chore` | Maintenance, tooling, dependency updates, admin work |

---

## Scope of Changes

### 1. Define Canonical Type Constants — `Abo.Core/Contracts/Models/IssueType.cs` *(new file)*

Create a static class in the shared contracts layer so the type list is a single source of truth:

```csharp
namespace Abo.Contracts.Models;

/// <summary>
/// Defines the canonical allowed values for the issue 'type' field.
/// </summary>
public static class IssueType
{
    public const string Feature     = "feature";
    public const string Bug         = "bug";
    public const string Improvement = "improvement";
    public const string Task        = "task";
    public const string Chore       = "chore";

    public static readonly IReadOnlyList<string> AllowedValues = new[]
    {
        Feature, Bug, Improvement, Task, Chore
    };

    public static bool IsValid(string? value)
        => !string.IsNullOrWhiteSpace(value) &&
           AllowedValues.Contains(value, StringComparer.OrdinalIgnoreCase);
}
```

**Location**: `Abo.Core/Contracts/Models/IssueType.cs`

---

### 2. Update `CreateIssueTool.ParametersSchema` — `Abo.Pm/Tools/Connector/CreateIssueTool.cs`

Replace the free-form `type` property with an enum-constrained one:

```csharp
type = new
{
    type = "string",
    description = "The type of the issue.",
    @enum = new[] { "feature", "bug", "improvement", "task", "chore" }
},
```

Add runtime validation in `ExecuteAsync` before calling `_connector.CreateIssueAsync`:

```csharp
if (!IssueType.IsValid(type))
    return $"Error: Invalid type '{type}'. Allowed values: {string.Join(", ", IssueType.AllowedValues)}.";
```

---

### 3. Update `CreateSubIssueTool.ParametersSchema` — `Abo.Pm/Tools/Connector/CreateSubIssueTool.cs`

Same enum constraint for parity:

```csharp
type = new
{
    type = "string",
    description = "The type of the sub-issue.",
    @enum = new[] { "feature", "bug", "improvement", "task", "chore" }
},
```

Add the same runtime validation in `ExecuteAsync` before calling `_connector.CreateIssueAsync`.

---

### 4. Add `type` Parameter to `UpdateIssueTool` — `Abo.Pm/Tools/Connector/UpdateIssueTool.cs`

**ParametersSchema**: Add a new optional `type` property with the same enum constraint:

```csharp
type = new
{
    type = "string",
    description = "Optional. Correct or set the issue type label.",
    @enum = new[] { "feature", "bug", "improvement", "task", "chore" }
},
```

**Description**: Update to mention `type` can be corrected during triage.

**ExecuteAsync** *(original label-based approach, superseded by #188 — see update note above)*: Read the `type` argument and, if provided, pass it to `UpdateIssueAsync` via label manipulation. Specifically:
- Fetch the existing issue labels
- Remove any existing `type: *` label
- Add the new `type: <value>` label
- Call `UpdateIssueAsync` with the updated label array

```csharp
if (args.TryGetValue("type", out var typeElement) && typeElement.ValueKind == JsonValueKind.String)
{
    var newType = typeElement.GetString();
    if (!IssueType.IsValid(newType))
        return $"Error: Invalid type '{newType}'. Allowed values: {string.Join(", ", IssueType.AllowedValues)}.";

    // Fetch existing issue to modify labels
    var existing = await _connector.GetIssueAsync(issueId);
    if (existing != null)
    {
        existing.Labels.RemoveAll(l => l.StartsWith("type: ", StringComparison.OrdinalIgnoreCase));
        existing.Labels.Add($"type: {newType}");
        labels = existing.Labels.ToArray();
    }
}
```

> **Note**: This label manipulation approach was superseded by #188. `type` is now passed directly as a parameter to `UpdateIssueAsync`, which writes to the Projects V2 `"Type"` field. No label manipulation is performed.

---

### 5. Update `IIssueTrackerConnector.UpdateIssueAsync` — No Interface Change Required *(at time of #135)*

The existing `UpdateIssueAsync(string issueId, ..., string[]? labels = null, ...)` already accepts a `labels` array, so label-based type updates can flow through the existing interface without modification.

> **Note**: As of #188, a `string? type = null` parameter was added directly to `UpdateIssueAsync` (both interface and implementation), superseding the label-based approach.

---

### 6. Update Wiki: `tools-connector.md`

Update the documentation for `create_issue`, `create_sub_issue`, and `update_issue` to reflect the new enum constraint and the new `type` parameter on `update_issue`.

---

## Affected Files

| File | Change |
|------|--------|
| `Abo.Core/Contracts/Models/IssueType.cs` | **NEW** — canonical type constants + `IsValid()` |
| `Abo.Pm/Tools/Connector/CreateIssueTool.cs` | Add `enum` to schema; add runtime validation |
| `Abo.Pm/Tools/Connector/CreateSubIssueTool.cs` | Add `enum` to schema; add runtime validation |
| `Abo.Pm/Tools/Connector/UpdateIssueTool.cs` | Add `type` param to schema + `ExecuteAsync` label logic |
| `.github-wiki/tools-connector.md` | Update docs for all 3 tools |

### No Changes Required
- `IIssueTrackerConnector.cs` — interface is sufficient as-is
- `GitHubIssueTrackerConnector.cs` — type is passed as a label string; no connector-level change needed
- `FileSystemIssueTrackerConnector.cs` — same; no connector-level change needed
- `IssueRecord.cs` — no parsed `Type` property is required; the label `"type: X"` serves as the source of truth

---

## Sub-Issues

| # | Title | Size |
|---|-------|------|
| TBD | Define `IssueType` constants class | S |
| TBD | Enforce type enum in `CreateIssueTool` + `CreateSubIssueTool` | S |
| TBD | Add `type` param to `UpdateIssueTool` for triage correction | S |
| TBD | Update wiki docs for affected connector tools | S |

---

## Implementation Notes

- All changes are isolated to `Abo.Pm` (tool layer) and `Abo.Core/Contracts` (shared model). No infrastructure or connector changes required.
- The `@enum` keyword in the JSON schema object communicates the constraint directly to the LLM, which is the primary enforcement mechanism. Runtime validation is a secondary defense.
- The `UpdateIssueTool` label manipulation requires a `GetIssueAsync` fetch to preserve other existing labels. This is a single extra API call per update and is acceptable. *(Superseded by #188 — see update note above.)*
- In `UpdateIssueTool`, the `labels` local variable must be introduced at the top of `ExecuteAsync` and unified with the type-update path to avoid duplication.

---

*Planned for: `release-next` | Created by: Software Architect | Issue: #135*
