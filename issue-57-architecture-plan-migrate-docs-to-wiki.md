# Issue #57 – Architecture Plan: Migrate `/Docs` to Wiki

**Status:** Ready for Developer Implementation  
**Author:** Software Architect  
**Date:** 2025-06-05

---

## 1. Overview

Issue #57 requests migrating the content from `Abo.Pm/Docs/` (in-repo `.md` files) to the GitHub wiki, reorganizing the wiki into a clean modern structure, avoiding content duplication, and eliminating pure TOC-only pages.

### Goals
1. Move all prose documentation from `Abo.Pm/Docs/*.md` into the wiki.
2. Establish a clean, hierarchical wiki structure with meaningful page names.
3. Avoid duplicate content (no TOC-only pages; every page has real substance).
4. Update `README.md` to point to the wiki as the documentation entry point.
5. Remove (or stub-out) the old `Abo.Pm/Docs/*.md` files after migration.

### Non-Goals
- `wiki_schemas.json` and `xpectolive-swagger.json` remain in `/Abo.Pm/Docs/` — they are data artifacts, not documentation.
- `issues.md` (informal bug list) is **dropped** — the GitHub issue tracker is the proper home for bugs.
- No new code changes are required — this is a documentation-only migration.

---

## 2. Environment & Wiki Connector

The `abo` environment is configured in `Abo.Pm/Data/Environments/environments.json`:

```json
{
  "Wiki": {
    "Type": "github",
    "RootPath": "agsoro/abo"
  }
}
```

**Wiki connector**: `GitHubWikiConnector`  
**Local clone path**: `.github-wiki/` in the repository root  
**File operations**: Every `create_wiki_page` / `update_wiki_page` / `move_wiki_page` call will commit and push to the GitHub wiki remote automatically.

The wiki file system is **flat** (GitHub wiki does not support subdirectories in URLs), but files can be organized with naming conventions. The GitHub wiki renders any `.md` file at the root of the wiki clone — subdirectory-namespaced files are **not supported** natively in GitHub wiki navigation.

### ⚠️ Important GitHub Wiki Constraint

GitHub wiki does **not** natively support subdirectories for page navigation. All `.md` files must live **at the root** of the wiki clone (`.github-wiki/`). Hierarchical naming is achieved through **filename prefixes** (e.g., `architecture-overview.md`, `agents-manager-agent.md`).

The triage comment proposed a folder-based structure — that is **not viable** for GitHub wiki. The naming convention below replaces it.

---

## 3. Proposed Wiki Page Structure

All pages live at the wiki root. The hierarchy is expressed via filename prefixes and internal cross-links.

### 3.1 Page Inventory

| Filename (wiki page slug) | Title | Source Content |
|---|---|---|
| `Home.md` | ABO – Project Overview | `README.md` (overview + quickstart) |
| `architecture-overview.md` | Architecture – Overview | `architecture.md` §Agent Loop, §Lightweight Architecture, §Data Privacy |
| `architecture-connectors.md` | Architecture – Connectors & Security | `architecture.md` §Secure Connector, §HttpGet Security Architecture |
| `architecture-runtime-data.md` | Architecture – Runtime Data | `architecture.md` §Runtime Data Structure |
| `architecture-web-api.md` | Architecture – Web API | `architecture.md` §Web API & Entry Points + `services.md` §Web API Endpoints (merged) |
| `architecture-directory-structure.md` | Architecture – Directory Structure | `architecture.md` §Directory Structure |
| `agents-overview.md` | Agents – Overview | `agents.md` §Agent Supervisor + §Implementation |
| `agents-manager-agent.md` | Agents – ManagerAgent | `agents.md` §ManagerAgent |
| `agents-specialist-agent.md` | Agents – SpecialistAgent | `agents.md` §SpecialistAgent |
| `tools-overview.md` | Tools – Overview & Security Model | `tools.md` §Implementation Details |
| `tools-general.md` | Tools – General Tools | `tools.md` §General Tools |
| `tools-pmo.md` | Tools – PMO / Process Management Tools | `tools.md` §PMO / Process Management Tools |
| `tools-connector.md` | Tools – Connector Tools (SpecialistAgent) | `tools.md` §Connector Tools |
| `configuration-appsettings.md` | Configuration – appsettings & Setup | `configuration.md` §appsettings.json section |
| `configuration-secrets.md` | Configuration – Secrets & Integrations | `configuration.md` §API Access & Secret Management |
| `configuration-environments.md` | Configuration – Environments & Wiki Types | `configuration.md` §Environment Configurations |
| `services-background.md` | Services – Background Services | `services.md` §Background Services |
| `services-application.md` | Services – Application Services | `services.md` §Application Services |
| `services-integrations.md` | Services – Integrations | `services.md` §Integrations |
| `workflows-overview.md` | Workflows – BPMN Workflow Phases | `workflows.md` (full content) |
| `roles-reference.md` | Roles Reference | `agents.md` roles table (updated from `AvailableRoles.cs`) |

**Total: 21 pages** (including updated `Home.md`)

### 3.2 Naming Convention Rules
- All lowercase, hyphens as separators.
- Prefix reflects the logical section: `architecture-`, `agents-`, `tools-`, `configuration-`, `services-`, `workflows-`, `roles-`.
- No pure TOC pages — every page has substantive content.

---

## 4. Content Mapping Details

### 4.1 `Home.md` — New Landing Page

**Replace** the placeholder `"Welcome to the abo wiki!"` with a proper landing page.

**Content to include:**
- Project name and one-sentence description (from `README.md` overview)
- Quickstart steps (from `README.md` §Quickstart / Getting Started)
- Solution structure (from `README.md` §Current Directory Structure — abbreviated)
- Navigation table linking to all major wiki sections

**Do NOT** duplicate content from `README.md` verbatim — `README.md` remains the repo entry point; `Home.md` can be slightly more comprehensive but should link to wiki pages for detail. `README.md` should be updated to add a "📖 Full Documentation" link pointing to the wiki.

### 4.2 Architecture Section

Split `architecture.md` into **5 focused pages**:

| Page | Sections from `architecture.md` |
|---|---|
| `architecture-overview.md` | §Agent Loop, §Lightweight Architecture, §Data Privacy, §Issue and Process Management (PMO Layer), §External Integration Pattern |
| `architecture-connectors.md` | §Secure Connector (full section + ASCII diagram + HttpGet Security Architecture) |
| `architecture-runtime-data.md` | §Runtime Data Structure (`/Data/`) |
| `architecture-web-api.md` | §Web API & Entry Points table **merged with** `services.md` §Web API Endpoints (request/response detail) — eliminates duplication between the two files |
| `architecture-directory-structure.md` | §Directory Structure |

> **Duplication fix:** `architecture.md` has a §Web API table and `services.md` has a full §Web API Endpoints section with request/response schemas. These are merged into one `architecture-web-api.md` page.

### 4.3 Agents Section

Split `agents.md` into **3 pages**:

| Page | Content |
|---|---|
| `agents-overview.md` | §Agent Supervisor, §Implementation (IAgent, Program.cs registration, AgentSupervisor selection logic) |
| `agents-manager-agent.md` | §ManagerAgent (full — with corrected `RequiresCapableModel = false` per `documentation-update-agents-tools-architecture.md`) |
| `agents-specialist-agent.md` | §SpecialistAgent (full — with corrected lifecycle: no `checkout_task`, workspace auto-initialized; includes `move_wiki_page`; Sentinel section) |

> **Note:** The existing wiki page `documentation-update-agents-tools-architecture.md` documents all the corrections needed. The migrated agent pages must incorporate those corrections (see §5 for the full corrections checklist).

### 4.4 Tools Section

Split `tools.md` into **4 pages**:

| Page | Content |
|---|---|
| `tools-overview.md` | §Implementation Details (IAboTool pattern, security, execution flow) |
| `tools-general.md` | §General Tools (`get_system_time`) |
| `tools-pmo.md` | §PMO / Process Management Tools (corrected: remove non-existent tools) |
| `tools-connector.md` | §Connector Tools (corrected: remove `checkout_task`/`take_notes`/`read_notes`, add `move_wiki_page`) |

### 4.5 Configuration Section

Split `configuration.md` into **3 pages**:

| Page | Content |
|---|---|
| `configuration-appsettings.md` | §appsettings.json + All Config Keys + Setup Steps + §Debugging: LLM Traffic Log |
| `configuration-secrets.md` | §API Access & Secret Management + §Where Are Secrets Stored + §Using APIs in Tools |
| `configuration-environments.md` | §Environment Configurations (environments.json, Wiki Types) |

### 4.6 Services Section

Split `services.md` into **3 pages** (Web API content moves to `architecture-web-api.md`):

| Page | Content |
|---|---|
| `services-background.md` | §Background Services (MattermostListenerService, QuizService) |
| `services-application.md` | §Application Services (SessionService, UserService) |
| `services-integrations.md` | §Integrations (MattermostClient, XpectoLiveClient, XpectoLiveWikiClient) |

> **Static Files table** from `services.md` bottom → merge into `architecture-web-api.md`.

### 4.7 Workflows

`workflows.md` maps 1:1 to one page:

| Page | Content |
|---|---|
| `workflows-overview.md` | Full content of `workflows.md` (5 BPMN phases, roles, transitions, special states) |

### 4.8 Roles Reference

Create a standalone `roles-reference.md` that serves as the authoritative roles table, sourced from `Abo.Core/Core/AvailableRoles.cs` (corrected from `documentation-update-agents-tools-architecture.md` §3.4):

| RoleId | Title | Allowed Tools |
|---|---|---|
| `Role_Productmanager` | Product Manager | `list_issues`, `get_issue`, `add_issue_comment`, `get_wiki_page`, `read_file`, `list_dir`, `search_wiki` |
| `Role_Architect` | Software Architect | `read_file`, `list_dir`, `search_regex`, `get_issue`, `add_issue_comment`, `get_wiki_page`, `create_wiki_page`, `update_wiki_page`, `search_wiki` |
| `Role_Developer` | Developer | `read_file`, `write_file`, `delete_file`, `list_dir`, `mkdir`, `git`, `dotnet`, `python`, `search_regex`, `http_get`, `get_issue`, `add_issue_comment`, `get_wiki_page`, `update_wiki_page`, `search_wiki` |
| `Role_QA` | QA Engineer | `read_file`, `list_dir`, `git`, `dotnet`, `python`, `search_regex`, `http_get`, `get_issue`, `add_issue_comment`, `get_wiki_page`, `create_wiki_page`, `update_wiki_page`, `search_wiki` |
| `Role_Releaseengineer` | Release Engineer | `read_file`, `list_dir`, `git`, `get_issue`, `add_issue_comment` |

---

## 5. Content Corrections to Apply During Migration

The in-repo docs have known drift from the actual codebase (fully documented in `documentation-update-agents-tools-architecture.md`). Apply these corrections when writing wiki pages:

### 5.1 Corrections for Agents Pages

| Issue | Old (Incorrect) | Correct |
|---|---|---|
| ManagerAgent `RequiresCapableModel` | `true` | `false` |
| ManagerAgent tools | includes `get_roles`, `get_system_time` | only `list_issues`, `get_open_work`, `delegate_task` |
| SpecialistAgent lifecycle tools | `checkout_task`, `take_notes`, `read_notes` listed | **Remove all three** — workspace auto-initialized |
| SpecialistAgent connector tools | missing `move_wiki_page` | **Add** `move_wiki_page` |
| SpecialistAgent workflow | Step 2: "Call `checkout_task`" | Workspace is auto-initialized by `ManagerAgent.HandleDelegateTaskAsync` before the loop — no manual checkout needed |
| SpecialistAgent "Global Information Tools" | Listed `get_system_time`, `get_environments` | **Remove** — no global tools for SpecialistAgent |
| `complete_task` parameters | `nextStepId` (optional) | `resultNotes` (required), `keyword` (optional for decision gateways) |
| `complete_task` behavior | Extra LLM synthesis call | Direct sentinel return — `resultNotes` returned immediately, also saved as issue comment |
| Agents listed | `HelloWorldAgent`, `QuizAgent` | **Remove** — not in `Program.cs` |

### 5.2 Corrections for Tools Pages

| Issue | Old (Incorrect) | Correct |
|---|---|---|
| Quiz Tools section | All 8 quiz tools documented | **Remove entire section** — QuizAgent not in Abo.Pm |
| PMO Tools non-existent | `create_process`, `update_process`, `check_bpmn`, `upsert_role`, `get_roles` | **Remove all** — not in `Tools/` directory |
| Connector tool `checkout_task` | Documented | **Remove** — handled by `InitializeWorkspaceAsync()` internally |
| Connector tools `take_notes`/`read_notes` | Documented | **Remove** — no longer in codebase |
| Missing `move_wiki_page` | Not in `tools.md` | **Add** (spec from `issue-58-wiki-tools-add-rename-move-page.md`) |
| `ask_multiple_choice` | Documented under General Tools | **Remove** — HelloWorldAgent removed |

### 5.3 Corrections for Architecture Pages

| Issue | Old (Incorrect) | Correct |
|---|---|---|
| Secure Connector flow | Step 1: `checkout_task(issueId)` | Step 1: `ManagerAgent` calls `InitializeWorkspaceAsync()` automatically |
| ASCII diagram | Shows `checkout_task` as first step from SpecialistAgent | Corrected diagram: `ManagerAgent → InitializeWorkspaceAsync → SpecialistAgent loop` |
| Connector tool table | Missing `move_wiki_page` | **Add** `MoveWikiPageTool` row |
| Agent references | `QuizAgent`, `HelloWorldAgent` referenced | **Remove** |

---

## 6. What Happens to `Abo.Pm/Docs/`

After wiki migration is complete:

| File | Action |
|---|---|
| `Abo.Pm/Docs/architecture.md` | **Delete** — content moved to wiki |
| `Abo.Pm/Docs/agents.md` | **Delete** — content moved to wiki |
| `Abo.Pm/Docs/tools.md` | **Delete** — content moved to wiki |
| `Abo.Pm/Docs/configuration.md` | **Delete** — content moved to wiki |
| `Abo.Pm/Docs/services.md` | **Delete** — content moved to wiki |
| `Abo.Pm/Docs/workflows.md` | **Delete** — content moved to wiki |
| `Abo.Pm/Docs/issues.md` | **Delete** — replaced by GitHub issue tracker |
| `Abo.Pm/Docs/wiki_schemas.json` | **Keep** — data artifact |
| `Abo.Pm/Docs/xpectolive-swagger.json` | **Keep** — data artifact |

After deleting all `.md` files, optionally add a `Abo.Pm/Docs/README.md` stub:

```markdown
# Docs

The documentation for this project has been moved to the **GitHub wiki**:
https://github.com/agsoro/abo/wiki

Artifacts remaining here:
- `wiki_schemas.json` – JSON schema definitions for wiki connector interactions
- `xpectolive-swagger.json` – XpectoLive API OpenAPI specification
```

### 6.1 `README.md` Update

Update `README.md` to add a prominent documentation link:

```markdown
## 📖 Documentation

Full documentation is available on the [GitHub Wiki](https://github.com/agsoro/abo/wiki):
- [Architecture](https://github.com/agsoro/abo/wiki/architecture-overview)
- [Agents](https://github.com/agsoro/abo/wiki/agents-overview)
- [Tools](https://github.com/agsoro/abo/wiki/tools-overview)
- [Configuration](https://github.com/agsoro/abo/wiki/configuration-appsettings)
- [Workflows](https://github.com/agsoro/abo/wiki/workflows-overview)
```

---

## 7. What to Do with Existing Issue-Specific Wiki Pages

The wiki currently contains several issue-specific pages (e.g., `issue-58-wiki-tools-add-rename-move-page.md`, `solution-plan-32-complete-task-terminates-agent.md`, `documentation-update-agents-tools-architecture.md`, etc.).

**Decision: Keep as-is.** These are historical decision and solution records. They should not be deleted or moved. However, `Home.md` should **not** link to them in the main navigation — they are implementation history, not user-facing documentation.

---

## 8. Developer Implementation Steps

### Step 1: Create All Wiki Pages (content migration + corrections)

Create the 20 new pages (in addition to updating `Home.md`) in this recommended order:

1. `Home.md` (update)
2. `architecture-overview.md`
3. `architecture-connectors.md`
4. `architecture-runtime-data.md`
5. `architecture-web-api.md`
6. `architecture-directory-structure.md`
7. `agents-overview.md`
8. `agents-manager-agent.md`
9. `agents-specialist-agent.md`
10. `tools-overview.md`
11. `tools-general.md`
12. `tools-pmo.md`
13. `tools-connector.md`
14. `configuration-appsettings.md`
15. `configuration-secrets.md`
16. `configuration-environments.md`
17. `services-background.md`
18. `services-application.md`
19. `services-integrations.md`
20. `workflows-overview.md`
21. `roles-reference.md`

### Step 2: Delete Old Docs Files

Delete from `Abo.Pm/Docs/`:
- `architecture.md`
- `agents.md`
- `tools.md`
- `configuration.md`
- `services.md`
- `workflows.md`
- `issues.md`

### Step 3: Add Docs Stub

Create `Abo.Pm/Docs/README.md` with pointer to wiki (see §6 content above).

### Step 4: Update `README.md`

Add "📖 Documentation" section pointing to the wiki (see §6.1 content above).

### Step 5: Commit All Changes

Run `git add -A` and commit with message:
```
docs(#57): migrate /Docs to wiki, create modern project structure
```

---

## 9. Cross-Linking Guidelines

Every wiki page should include a **"See also"** or **"Related"** footer section with links to related pages. Minimum cross-links:

- `architecture-overview.md` → links to `architecture-connectors.md`, `architecture-web-api.md`
- `agents-specialist-agent.md` → links to `tools-connector.md`, `roles-reference.md`, `workflows-overview.md`
- `agents-manager-agent.md` → links to `agents-specialist-agent.md`, `workflows-overview.md`
- `tools-connector.md` → links to `agents-specialist-agent.md`, `architecture-connectors.md`
- `configuration-environments.md` → links to `architecture-connectors.md`
- `workflows-overview.md` → links to `roles-reference.md`

Use GitHub wiki link format: `[Page Title](page-slug)`

---

## 10. Summary

| Item | Count |
|---|---|
| New wiki pages to create | 20 |
| Wiki pages to update | 1 (`Home.md`) |
| In-repo `.md` files to delete | 7 |
| In-repo files to keep (data artifacts) | 2 (`wiki_schemas.json`, `xpectolive-swagger.json`) |
| New in-repo file to create | 1 (`Abo.Pm/Docs/README.md` stub) |
| `README.md` to update | 1 |
| Corrections to apply (from drift) | 18 (see §5) |
