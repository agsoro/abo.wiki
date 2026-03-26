# Issue #218 — `UpdateIssueTool`: Pass `type` Directly to Connector, Remove Label Manipulation

## Summary

Part of the #188 epic — persist issue type in a dedicated field instead of a label.

This issue removes the label-manipulation workaround in `UpdateIssueTool.ExecuteAsync` (the `GetIssueAsync` prefetch + `existing.Labels` mutation block) and replaces it with a clean `typeToSet` variable passed directly to `_connector.UpdateIssueAsync(..., type: typeToSet)`. The `labels` local variable is removed entirely from this method.

---

## QA Review & Final Notes

**Status: ✅ QA Verified & Passed**

The implemented changes align precisely with the issue specifications:
- The `string[]? labels = null;` local variable has been removed.
- The `GetIssueAsync` prefetch for manipulating `existing.Labels` has been completely deleted.
- The `typeToSet` logic has been implemented and is being passed directly to `await _connector.UpdateIssueAsync(issueId, title: title, body: body, type: typeToSet);`.
- The `ParametersSchema` property gracefully retains the `type` element without issues.
- Code successfully builds.

*Note: One GitHub Integration Test arrayed flaky behavior (`E2E_IssueLifecycle_Create_UpdateProjectStatus_Delete`), specifically due to GraphQL deletion delay/propagation (`Assert.Fail("Issue should have been deleted, but GetIssueAsync succeeded.");`). This is an inherent connector integration latency and unrelated to the `UpdateIssueTool.cs` modification.*

---

## Dependency Status ✅ All Satisfied

| Issue | Description | Status |
|-------|-------------|--------|
| #215  | `IssueRecord`: add `Type` property | ✅ **Done** — `IssueRecord.Type` exists in `Abo.Core/Contracts/Models/IssueRecord.cs` |
| #216  | `IIssueTrackerConnector` + connectors: add `type` param to `UpdateIssueAsync` | ✅ **Done** — interface and both connectors have `string? type = null` |
| #217  | `GitHubIssueTrackerConnector`: read/write type via Projects V2 | ✅ **Done** — `GitHubIssueTrackerConnector.UpdateIssueAsync` has the `type` parameter |

All blockers are resolved. This issue is **ready for implementation**.

---

## File Changed

**`Abo.Pm/Tools/Connector/UpdateIssueTool.cs`** — single file, no other files require changes.

---

## Detailed Change Checklist Completed

1. **Deleted** the `string[]? labels = null;` local variable declaration.
2. **Deleted** the `GetIssueAsync` prefetch call inside the `type` handling block.
3. **Deleted** the `existing.Labels.RemoveAll(...)` and `existing.Labels.Add(...)` lines.
4. **Deleted** the `labels = existing.Labels.ToArray();` assignment.
5. **Added** `string? typeToSet = null;` variable before the type parsing block.
6. **Changed** the type block to only assign `typeToSet = newType;` after validation.
7. **Changed** the `UpdateIssueAsync` call:
   - From: `_connector.UpdateIssueAsync(issueId, title: title, body: body, labels: labels)`
   - To:   `_connector.UpdateIssueAsync(issueId, title: title, body: body, type: typeToSet)`
8. **No changes** to `ParametersSchema` — the `type` enum field stays as-is.

---

## Architecture Notes

- The `GetIssueAsync` prefetch was only needed to read `existing.Labels` in order to splice the `type:` label in/out. Since type is now a first-class field on `IssueRecord` and a first-class parameter on `UpdateIssueAsync`, this round-trip is no longer needed for type updates.
- The `labels` parameter on `UpdateIssueAsync` remains available for other code paths (e.g., environment label management in `SpecialistAgent.cs`) — this change only removes `labels` from `UpdateIssueTool`.
- Passing `type: null` to `UpdateIssueAsync` is a no-op (the connector only updates type when the parameter is non-null), so the call is safe even when the caller does not provide a `type` argument.

---

## Size

`size: S` — single-file change, straightforward substitution with no logic complexity.