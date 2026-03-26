# Issue #189 – ABO Bot Attribution: Prefix Convention

## Problem

ABO interacts with GitHub (issues, comments, wiki commits) using a Personal Access Token (PAT) configured via `Integrations:GitHub:Token`. All ABO-originated changes appear under the PAT owner's GitHub account, making bot activity indistinguishable from manual human activity in the GitHub UI.

## Chosen Solution: Option 3 – Prefix Convention

After evaluation, the **prefix convention** approach was selected:

- **Effort**: Minimal — two targeted code changes in existing connectors.
- **Coverage**: All ABO-originated GitHub writes: issue comments, issue create/update bodies & titles, and wiki git commits.
- **Prefix**: `[abo]` prepended to all ABO-written content.

> GitHub App auth (Option 1) would provide native `[bot]` UI attribution but requires a full GitHub App registration and replacement of the entire PAT-based auth flow — significantly higher effort for the same visual goal.
> A dedicated bot account (Option 2) requires no code changes but needs an external GitHub account to be created and maintained.

---

## Affected Code Locations

### 1. `Abo.Core/Integrations/GitHub/GitHubIssueTrackerConnector.cs`

#### `AddIssueCommentAsync`
Prepend `[abo]\n` to the comment body before posting.

```csharp
// Before:
using var req = CreateGitHubRequest(HttpMethod.Post, $"issues/{Uri.EscapeDataString(issueId)}/comments", new { body });

// After:
var taggedBody = $"[abo]\n{body}";
using var req = CreateGitHubRequest(HttpMethod.Post, $"issues/{Uri.EscapeDataString(issueId)}/comments", new { body = taggedBody });
```

#### `CreateIssueAsync`
Prepend `[abo] ` to the issue title.

```csharp
// Before:
var reqObj = new { title, body, labels = ... };

// After:
var taggedTitle = $"[abo] {title}";
var reqObj = new { title = taggedTitle, body, labels = ... };
```

> **Note on UpdateIssueAsync:** Issue bodies and titles written by agents (via `UpdateIssueTool`) are already the product of deliberate agent authoring. The `UpdateIssueAsync` path is used both by ABO agents *and* potentially by the PM role to clean/normalize issues. Adding a prefix there would corrupt human-visible issue titles. Therefore, **`UpdateIssueAsync` is intentionally excluded** from the prefix convention.

---

### 2. `Abo.Core/Integrations/GitHub/GitHubWikiConnector.cs`

#### `CommitAndPushAsync`
Prepend `[abo] ` to every commit message.

```csharp
// Before:
private async Task CommitAndPushAsync(string message)
{
    await RunGitCommandAsync(_cloneDir, "add", ".");
    await RunGitCommandAsync(_cloneDir, "commit", "-m", $"\"{message}\"");
    await RunGitCommandAsync(_cloneDir, "push", "origin", "master");
}

// After:
private async Task CommitAndPushAsync(string message)
{
    await RunGitCommandAsync(_cloneDir, "add", ".");
    await RunGitCommandAsync(_cloneDir, "commit", "-m", $"\"[abo] {message}\"");
    await RunGitCommandAsync(_cloneDir, "push", "origin", "master");
}
```

This covers all three wiki operations:
- `CreatePageAsync` → `CommitAndPushAsync($"Create wiki page: {title}")`
- `UpdatePageAsync` → `CommitAndPushAsync($"Update wiki page: {path}")`
- `MovePageAsync` → `CommitAndPushAsync($"Move wiki page: {pathOrId} -> {relDest}")`

---

## What is NOT Changed

| Location | Reason |
|---|---|
| `UpdateIssueAsync` | Used for both agent writes and PM normalization. Prefixing would corrupt titles/bodies intended to replace human-visible content. |
| `ListIssuesAsync` / `GetIssueAsync` | Read-only, no GitHub content created. |
| `SyncProjectV2Async` / `DeleteIssueAsync` | GraphQL mutations for board state / delete — no user-visible text content added. |
| `AddSubIssueAsync` | GraphQL sub-issue link — no text authored. |

---

## Result

After this change:

- Every issue comment posted by ABO will start with `[abo]` — clearly visible in the GitHub issue timeline.
- Every new issue created by ABO will have `[abo]` at the start of its title.
- Every wiki git commit from ABO will appear in GitHub history as `[abo] Create wiki page: ...` / `[abo] Update wiki page: ...`.

---

## Sub-Issues

Implemented via:
- **#220** – `GitHubIssueTrackerConnector`: prefix issue comments and new issue titles
- **#221** – `GitHubWikiConnector`: prefix wiki git commit messages

---

*Assigned to: QA Engineer | Status: Completed, tested and merged to main*
