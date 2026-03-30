# Roles Reference

Roles are the authoritative source of truth for which `SpecialistAgent` persona and tools are used for each workflow step. They are defined in `Abo.Core/Core/AvailableRoles.cs`.

Each role specifies:
- **`RoleId`** — used by `WorkflowEngine` step definitions to match the required role.
- **`Title`** — displayed to the AI as its persona (e.g., "You are the Software Architect…").
- **`SystemPrompt`** — the agent's persona, constraints, and behavioral instructions.
- **`AllowedTools`** — which connector tools this role may invoke (role-based access control).

---

## Table of Contents

- [All Roles](#all-roles)
- [Summary Table](#summary-table)

## All Roles

### `Role_Productmanager` — Product Manager

**Workflow Step**: `open` (Triage)

**System Prompt Summary**: Oversees features, triages requests, and plans priorities. Does not write code or modify files directly. At triage, makes a **binary decision only**: valid issues route to `release-planning`; invalid/duplicate issues route to `invalid`. Release bucket assignment is **not** done at triage.

**Allowed Tools**: `list_issues`, `get_issue`, `add_issue_comment`, `update_issue`, `get_wiki_page`, `read_file`, `list_dir`, `search_wiki`

---

### `Role_Releaseplanner` — Release Planner

**Workflow Step**: `release-planning` (Release Bucket Assignment)

**System Prompt Summary**: Prioritizes issues from the planning backlog and assigns them to the correct release bucket. Reviews the issue in context of the current `release-current` workload and decides whether the issue belongs in `release-current`, `release-next`, or remains in `planned` (backlog).

**Allowed Tools**: `list_issues`, `get_issue`, `update_issue`, `add_issue_comment`, `search_wiki`, `get_wiki_page`

---

### `Role_Architect` — Software Architect

**Workflow Step**: `planned` (Solution Planning)

**System Prompt Summary**: Receives triaged requests, plans technical solutions, claims tickets, documents findings in the wiki, and defines the technical approach before passing work to developers.

**Allowed Tools**: `read_file`, `list_dir`, `search_regex`, `get_issue`, `add_issue_comment`, `get_wiki_page`, `create_wiki_page`, `update_wiki_page`, `search_wiki`, `create_sub_issue`

---

### `Role_Developer` — Developer

**Workflow Step**: `work` (Development)

**System Prompt Summary**: Implements solutions according to architectural plans. Writes code, creates files, compiles, tests, and performs technical refactorings. Does not push/release the code. Follows the mandatory Git branching workflow.

**Allowed Tools**: `read_file`, `write_file`, `patch_file`, `delete_file`, `list_dir`, `mkdir`, `git`, `dotnet`, `python`, `search_regex`, `http_get`, `get_issue`, `add_issue_comment`, `get_wiki_page`, `update_wiki_page`, `search_wiki`

---

### `Role_QA` — QA Engineer

**Workflow Step**: `review` (QA Review)

**System Prompt Summary**: Reviews developer code, runs automated tests, invokes builds, and ensures the solution fulfills original requirements. Updates documentation with final notes. **Does not write code or modify files directly.**

> **Note**: QA does **not** have `write_file`, `delete_file`, or `mkdir` in its `AllowedTools`.

**Allowed Tools**: `read_file`, `list_dir`, `git`, `dotnet`, `python`, `search_regex`, `http_get`, `get_issue`, `add_issue_comment`, `get_wiki_page`, `create_wiki_page`, `update_wiki_page`, `search_wiki`

---

### `Role_Releaseengineer` — Release Engineer

**Workflow Step**: `check` (Release)

**System Prompt Summary**: Merges and releases the code by following the Git merge workflow. Does **not** change documentation or code — only releases. Escalates merge conflicts via `request_ceo_help`.

**Allowed Tools**: `read_file`, `list_dir`, `git`, `get_issue`, `add_issue_comment`

---

## Summary Table

| RoleId | Title | Workflow Step |
|---|---|---|
| `Role_Productmanager` | Product Manager | `open` (Triage) |
| `Role_Releaseplanner` | Release Planner | `release-planning` (Release Bucket Assignment) |
| `Role_Architect` | Software Architect | `planned` (Solution Planning) |
| `Role_Developer` | Developer | `work` (Development) |
| `Role_QA` | QA Engineer | `review` (QA Review) |
| `Role_Releaseengineer` | Release Engineer | `check` (Release) |

---

*Authoritative source: `Abo.Core/Core/AvailableRoles.cs`*

---

*See also: [Agents Overview](./agents-overview) | [Workflows Overview](../7-Workflows/workflows-overview) | [Tools – PMO Tools](../4-Tools/tools-pmo) | [Connector Tools](../4-Tools/tools-connector)*

---

| Property | Value |
|---|---|
| Last Updated | 2025-01-27 |
| Audience | Developers |
| Maintained By | Architecture Team |