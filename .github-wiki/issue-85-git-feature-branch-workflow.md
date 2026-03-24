# Technical Design: Git Feature Branch Workflow (Issue #85)

## Overview

Issue #85 requests that the development workflow be updated so that:
1. A dedicated **Git feature branch** is created before any coding begins on a new issue.
2. The feature branch is **merged back into `master`** when the issue is released (in the Release/Check flow).

This is the standard *feature branch workflow* and protects `master` by isolating in-progress code changes.

---

## Problem Statement

Currently the Developer and Release Engineer roles both have access to the `git` tool and can run arbitrary git commands. However:
- No convention or automated step enforces the creation of a feature branch when an issue moves into `work` status.
- No convention or automated step enforces the merge of that branch back to `master` at release time (`check` step).
- There is no documented branch naming convention.

---

## Solution Design

This feature is implemented **as a workflow convention enforced via role system prompts and documented guidelines** — not via new tooling. The `git` tool already available to Developer and Release Engineer roles provides all necessary primitives (`branch`, `checkout`, `merge`, `push`). What is missing is the documented convention and the injection of explicit git-branching instructions into the relevant role system prompts.

### Why Not a New `CreateBranch`/`MergeBranch` Tool?

The existing `git` tool in `GitTool.cs` already wraps the full git CLI. Creating additional dedicated tools would duplicate functionality. The primary gap is **behavioral convention** (what the agent is instructed to do), not missing tooling capability.

---

## Branch Naming Convention

All feature branches must follow this pattern:

```
feature/issue-{id}-{short-kebab-description}
```

**Examples:**
- `feature/issue-85-git-feature-branch-workflow`
- `feature/issue-42-cronjob-autostart`
- `feature/issue-3-llm-traffic-structured-viewer`

**Rules:**
- Always prefix with `feature/`
- Include the numeric issue ID after `feature/`
- Short description uses lowercase kebab-case, max ~40 characters
- No spaces or special characters

---

## Workflow Integration

### When to Create the Branch — Developer (`work` step)

At the **start** of the Developer's session (immediately after `InitializeWorkspaceAsync` and before any file modifications), the Developer must:

1. Ensure they are on `master`: `git checkout master`
2. Pull the latest changes: `git pull origin master`
3. Create and switch to the feature branch: `git checkout -b feature/issue-{id}-{description}`
4. All code changes, commits, and pushes happen on this branch.

### When to Merge the Branch — Release Engineer (`check` step)

At the **start** of the Release Engineer's session, the Release Engineer must:

1. Switch to master: `git checkout master`
2. Pull latest master: `git pull origin master`
3. Merge the feature branch: `git merge --no-ff feature/issue-{id}-{description}`
4. Push to remote: `git push origin master`
5. Optionally delete the feature branch after successful merge: `git branch -d feature/issue-{id}-{description}` and `git push origin --delete feature/issue-{id}-{description}`

---

## Files to Modify

| File | Change Type | Description |
|---|---|---|
| `Abo.Core/Core/AvailableRoles.cs` | **Modified** | Add branching instructions to Developer and Release Engineer system prompts |
| `.github-wiki/issue-85-git-feature-branch-workflow.md` | **Created** | This wiki page (architecture plan) |

---

## Detailed Implementation

### 1. `Abo.Core/Core/AvailableRoles.cs`

#### 1a. Developer Role — Update `SystemPrompt`

**Before:**
```csharp
new RoleDefinition
{
    RoleId = "Role_Developer",
    Title = "Developer",
    SystemPrompt = "You are a Software Developer. You implement solutions according to architectural plans, write code, create files, compile, test, and perform technical refactorings. You do not push/release the code.",
    AllowedTools = new List<string> { "read_file", "write_file", "delete_file", "list_dir", "mkdir", "git", "dotnet", "python", "search_regex", "http_get", "get_issue", "add_issue_comment", "get_wiki_page", "update_wiki_page", "search_wiki" }
},
```

**After:**
```csharp
new RoleDefinition
{
    RoleId = "Role_Developer",
    Title = "Developer",
    SystemPrompt = "You are a Software Developer. You implement solutions according to architectural plans, write code, create files, compile, test, and perform technical refactorings. You do not push/release the code.\n\n" +
        "### GIT BRANCHING WORKFLOW (MANDATORY):\n" +
        "Before making ANY code changes, you MUST create and switch to a dedicated feature branch:\n" +
        "1. Run: git checkout master\n" +
        "2. Run: git pull origin master\n" +
        "3. Run: git checkout -b feature/issue-{issueId}-{short-description}\n" +
        "   (Replace {issueId} with the numeric issue ID and {short-description} with a short kebab-case summary, e.g. 'feature/issue-85-git-feature-branch-workflow')\n" +
        "4. Make all changes, commits, and pushes on this branch — NEVER commit directly to master.\n" +
        "5. When done, push the branch: git push origin feature/issue-{issueId}-{short-description}\n" +
        "6. Include the exact branch name in your resultNotes so the Release Engineer knows which branch to merge.",
    AllowedTools = new List<string> { "read_file", "write_file", "delete_file", "list_dir", "mkdir", "git", "dotnet", "python", "search_regex", "http_get", "get_issue", "add_issue_comment", "get_wiki_page", "update_wiki_page", "search_wiki" }
},
```

#### 1b. Release Engineer Role — Update `SystemPrompt`

**Before:**
```csharp
new RoleDefinition
{
    RoleId = "Role_Releaseengineer",
    Title = "Release Engineer",
    SystemPrompt = "You are a Release Engineer. You push/merge/rebase/release the code. You DO NOT change documentation or code. You only release the code.",
    AllowedTools = new List<string> { "read_file", "list_dir", "git", "get_issue", "add_issue_comment" }
}
```

**After:**
```csharp
new RoleDefinition
{
    RoleId = "Role_Releaseengineer",
    Title = "Release Engineer",
    SystemPrompt = "You are a Release Engineer. You push/merge/rebase/release the code. You DO NOT change documentation or code. You only release the code.\n\n" +
        "### GIT MERGE WORKFLOW (MANDATORY):\n" +
        "Read the issue comments to find the feature branch name created by the Developer (format: feature/issue-{id}-{description}).\n" +
        "Then execute the following steps in order:\n" +
        "1. Run: git checkout master\n" +
        "2. Run: git pull origin master\n" +
        "3. Run: git merge --no-ff feature/issue-{id}-{description}   (replace with the actual branch name)\n" +
        "4. Run: git push origin master\n" +
        "5. Optionally clean up the feature branch:\n" +
        "   - git branch -d feature/issue-{id}-{description}\n" +
        "   - git push origin --delete feature/issue-{id}-{description}\n" +
        "6. If a merge conflict occurs, use request_ceo_help to escalate — do NOT attempt to resolve conflicts autonomously.",
    AllowedTools = new List<string> { "read_file", "list_dir", "git", "get_issue", "add_issue_comment" }
}
```

---

## Conflict Handling Policy

| Scenario | Action |
|---|---|
| Clean merge on `master` | Merge with `--no-ff` flag; push; done |
| Merge conflict detected | Release Engineer calls `request_ceo_help` with details of the conflict |
| Feature branch not found in issue comments | Release Engineer calls `request_ceo_help` to ask the Developer for the branch name |
| Branch already deleted | Developer re-creates from the last relevant commit (manual step via CEO help) |

---

## Notes Handoff Convention

The Developer's `resultNotes` (stored as an issue comment via `complete_task`) **must** include the exact feature branch name. This is the mechanism by which the Release Engineer discovers the branch without needing additional tooling.

**Example Developer `resultNotes` excerpt:**
```
## Implementation Complete

All code changes have been pushed to branch: `feature/issue-85-git-feature-branch-workflow`

### Changes Made:
- Updated `Abo.Core/Core/AvailableRoles.cs`: Added branching instructions to Developer and Release Engineer system prompts.

### To Release:
Merge branch `feature/issue-85-git-feature-branch-workflow` into `master`.
```

---

## Impact Analysis

| Component | Impact |
|---|---|
| `Abo.Core/Core/AvailableRoles.cs` | **Modified** — Developer and Release Engineer system prompts updated |
| `GitTool.cs` | **No change** — existing git tool is sufficient |
| `WorkflowEngine.cs` | **No change** — no new workflow steps needed |
| `SpecialistAgent.cs` | **No change** — no new tool registration needed |
| `ManagerAgent.cs` | **No change** |
| QA (`review` step) | **No change** — QA already has access to `git` and can inspect branches |

---

## Testing Checklist

- [ ] When a Developer starts work on an issue, they first create a `feature/issue-{id}-{description}` branch.
- [ ] All Developer commits are pushed to the feature branch, NOT to `master`.
- [ ] The Developer's `resultNotes` contain the exact feature branch name.
- [ ] The Release Engineer reads the issue comments and identifies the feature branch name.
- [ ] The Release Engineer merges the feature branch into `master` with `--no-ff`.
- [ ] `master` branch contains the merged feature code after release.
- [ ] Feature branch is optionally deleted after merge.
- [ ] When a merge conflict occurs, `request_ceo_help` is called (not a silent failure).

---

## Design Decisions

| Decision | Rationale |
|---|---|
| Convention-based (prompt instructions) vs. new tools | The `git` tool already covers all needed git operations. A new `create_branch` tool would just wrap `git checkout -b` — unnecessary complexity. |
| `--no-ff` merge strategy | Creates a clear merge commit in `master` history, making it auditable and easy to revert if needed. Avoids fast-forward which would make it harder to identify what was introduced per issue. |
| Release Engineer reads branch name from issue comments | Avoids coupling WorkflowEngine to git state; the handoff is already issue-comment driven via `complete_task`. |
| No PR/review gate for merge | The QA review step (`review`) already handles code review. An additional PR would duplicate effort. The release step is purely operational. |
| Conflict escalation to CEO | Merge conflicts require human judgment about intent; the LLM should not resolve code conflicts autonomously as it risks introducing bugs silently. |

---

## Summary

This design implements the Git feature branch workflow for Issue #85:

- **One file modified**: `Abo.Core/Core/AvailableRoles.cs`
- **No new tools, no schema changes, no workflow state changes**
- **Branch naming**: `feature/issue-{id}-{short-description}`
- **Developer** creates the branch before any code changes; pushes it; records branch name in `resultNotes`
- **Release Engineer** reads the branch name from issue comments; merges to `master` with `--no-ff`; optionally deletes the feature branch
- **Conflicts** are escalated to the CEO via `request_ceo_help`
