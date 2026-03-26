# Roles Reference

Roles are the authoritative source of truth for which `SpecialistAgent` persona and tools are used for each workflow step. They are defined in `Abo.Core/Core/AvailableRoles.cs`.

Each role specifies:
- **`RoleId`** — used by `WorkflowEngine` step definitions to match the required role.
- **`Title`** — displayed to the AI as its persona (e.g., "You are the Software Architect…").
- **`SystemPrompt`** — the agent's persona, constraints, and behavioral instructions.
- **`AllowedTools`** — which connector tools this role may invoke (role-based access control).

---

## All Roles

### `Role_Productmanager` — Product Manager

**Workflow Step**: `open` (Triage)

**System Prompt Summary**: Oversees features, triages requests, and plans priorities. Does not write code or modify files directly. At triage, makes a **binary decision only**: valid issues route to `release-planning`; invalid/duplicate issues route to `invalid`. Release bucket assignment is **not** done at triage — that is the Release Planner's responsibility.

**Allowed Tools**:

| Tool | Category |
|---|---|
| `list_issues` | Issue Tracker |
| `get_issue` | Issue Tracker |
| `add_issue_comment` | Issue Tracker |
| `update_issue` | Issue Tracker (PMO) |
| `get_wiki_page` | Wiki |
| `read_file` | Filesystem |
| `list_dir` | Filesystem |
| `search_wiki` | Wiki |

---

### `Role_Releaseplanner` — Release Planner

**Workflow Step**: `release-planning` (Release Bucket Assignment)

**System Prompt Summary**: Prioritizes issues from the planning backlog and assigns them to the correct release bucket. Reviews the issue in context of the current `release-current` workload and decides whether the issue belongs in `release-current`, `release-next`, or remains in `planned` (backlog). Does **not** write code or modify source files.

**Allowed Tools**:

| Tool | Category |
|---|---|
| `list_issues` | Issue Tracker |
| `get_issue` | Issue Tracker |
| `update_issue` | Issue Tracker (PMO) |
| `add_issue_comment` | Issue Tracker |
| `search_wiki` | Wiki |
| `get_wiki_page` | Wiki |

---

### `Role_Architect` — Software Architect

**Workflow Step**: `planned` (Solution Planning)

**System Prompt Summary**: Receives triaged requests, plans technical solutions, claims tickets, documents findings in the wiki, and defines the technical approach before passing work to developers.

**Allowed Tools**:

| Tool | Category |
|---|---|
| `read_file` | Filesystem |
| `list_dir` | Filesystem |
| `search_regex` | Filesystem |
| `get_issue` | Issue Tracker |
| `add_issue_comment` | Issue Tracker |
| `get_wiki_page` | Wiki |
| `create_wiki_page` | Wiki |
| `update_wiki_page` | Wiki |
| `search_wiki` | Wiki |
| `create_sub_issue` | Issue Tracker (PMO) |

---

### `Role_Developer` — Developer

**Workflow Step**: `work` (Development)

**System Prompt Summary**: Implements solutions according to architectural plans. Writes code, creates files, compiles, tests, and performs technical refactorings. Does not push/release the code. Follows the mandatory Git branching workflow.

**Allowed Tools**:

| Tool | Category |
|---|---|
| `read_file` | Filesystem |
| `write_file` | Filesystem |
| `delete_file` | Filesystem |
| `list_dir` | Filesystem |
| `mkdir` | Filesystem |
| `git` | Shell |
| `dotnet` | Shell |
| `python` | Shell |
| `search_regex` | Filesystem |
| `http_get` | HTTP |
| `get_issue` | Issue Tracker |
| `add_issue_comment` | Issue Tracker |
| `get_wiki_page` | Wiki |
| `update_wiki_page` | Wiki |
| `search_wiki` | Wiki |

---

### `Role_QA` — QA Engineer

**Workflow Step**: `review` (QA Review)

**System Prompt Summary**: Reviews developer code, runs automated tests, invokes builds, and ensures the solution fulfills original requirements. Updates documentation with final notes. Can run system commands and review code, but does **not** write code or modify files directly. Does not push/release the code.

> **Note**: QA does **not** have `write_file`, `delete_file`, or `mkdir` in its `AllowedTools` — code changes during review are not permitted.

**Allowed Tools**:

| Tool | Category |
|---|---|
| `read_file` | Filesystem |
| `list_dir` | Filesystem |
| `git` | Shell |
| `dotnet` | Shell |
| `python` | Shell |
| `search_regex` | Filesystem |
| `http_get` | HTTP |
| `get_issue` | Issue Tracker |
| `add_issue_comment` | Issue Tracker |
| `get_wiki_page` | Wiki |
| `create_wiki_page` | Wiki |
| `update_wiki_page` | Wiki |
| `search_wiki` | Wiki |

---

### `Role_Releaseengineer` — Release Engineer

**Workflow Step**: `check` (Release)

**System Prompt Summary**: Merges and releases the code by following the Git merge workflow. Does **not** change documentation or code — only releases. Escalates merge conflicts via `request_ceo_help`.

**Allowed Tools**:

| Tool | Category |
|---|---|
| `read_file` | Filesystem |
| `list_dir` | Filesystem |
| `git` | Shell |
| `get_issue` | Issue Tracker |
| `add_issue_comment` | Issue Tracker |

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

*See also: [Agents Overview](agents-overview) | [Workflows Overview](workflows-overview) | [Tools – PMO Tools](tools-pmo) | [Connector Tools](tools-connector)*
