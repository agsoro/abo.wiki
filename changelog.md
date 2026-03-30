# Changelog

> **Purpose:** This page documents the version history of ABO (Agsoro Bot Orchestrator) releases. All notable changes are categorized by type and linked to relevant documentation.

---

## Table of Contents

- [Version History](#version-history)
- [Release Notes](#release-notes)
- [Versioning Policy](#versioning-policy)
- [Cross-References](#cross-references)
- [Adding Release Notes](#adding-release-notes)

## Version History

| Version | Date | Status | Notes |
|---------|------|--------|-------|
| `v1.2.0` | 2025-01-20 | latest | [Release Notes](#v120-2025-01-20) |
| `v1.1.0` | 2024-12-15 | stable | [Release Notes](#v110-2024-12-15) |
| `v1.0.0` | 2024-11-01 | stable | [Release Notes](#v100-2024-11-01) |

---

## Release Notes

### v1.2.0 (2025-01-20)

**Status:** latest

#### Added

- **Troubleshooting documentation** — Expanded common issues section with documented solutions for startup and configuration problems
- **Wiki documentation restructure** — Unified documentation wiki with improved navigation structure and audience-based organization
- **Configuration validation** — Improved startup validation messages with actionable guidance

#### Changed

- **Error messages** — More actionable guidance in error responses
- **Documentation structure** — Reorganized wiki sections for better discoverability
- **Home page navigation** — Clearer separation for guests, end users, and developers

#### Fixed

- **Connector URL validation** — Enhanced SSRF protection for outbound requests
- **Session state handling** — Fixed race conditions in concurrent operations
- **LLM traffic logging** — Improved log ordering and consistency

---

### v1.1.0 (2024-12-15)

**Status:** stable

#### Added

- **Mattermost integration** — Bot listener service for team communication channels
- **Background services architecture** — CronjobAutoStartService and EnvironmentValidationService
- **PMO Tools** — Issue management tools for SpecialistAgent (create_sub_issue, update_issue)
- **Wiki connector** — read_wiki_page and update_wiki_page tools
- **Release Planner role** — New workflow phase for release bucket assignment

#### Changed

- **Agent selection logic** — Improved ManagerAgent delegation workflow
- **Tool security model** — Enhanced IAboTool pattern with authorization checks
- **Open work tool** — Improved release-planning priority filtering

#### Fixed

- **Issue tracker connector** — Fixed pagination handling for large issue lists
- **API endpoint errors** — Resolved request validation issues
- **Dashboard agent feedback** — Session timeout and issue link display

---

### v1.0.0 (2024-11-01)

**Status:** stable

#### Added

- **Core multi-agent architecture** — AgentSupervisor, ManagerAgent, and SpecialistAgent implementation
- **LocalWorkspaceConnector** — Local file system operations tool
- **Wiki connector** — read_wiki_page, create_wiki_page, search_wiki tools
- **GitHub connector** — Issue tracker integration with SSRF protection
- **Web API** — REST endpoints for issues, wiki, and agent interactions
- **Workflow system** — Five-phase workflow with role-based transitions
- **Configuration framework** — appsettings.json, environments.json, secrets management
- **Privacy-first design** — All data processing happens locally

---

## Versioning Policy

The ABO project follows [Semantic Versioning](https://semver.org/) (SemVer):

| Version Type | Format | Description |
|-------------|--------|-------------|
| Major | `x.0.0` | Breaking changes to APIs or architecture |
| Minor | `x.x.0` | New features, backward-compatible |
| Patch | `x.x.x` | Bug fixes, backward-compatible |

---

## Cross-References

| Topic | Description |
|-------|-------------|
| [Architecture Overview](./2-Architecture/architecture-overview) | Agent loop, connectors, and technical context |
| [Directory Structure](./2-Architecture/architecture-directory-structure) | Code organization and project layout |
| [Contributing](./contributing) | Developer contribution guidelines |
| [Quickstart](./1-Getting-Started/quickstart) | Getting started guide |

---

## Adding Release Notes

When preparing a new release, update this page with:

1. Add a new row to the [Version History](#version-history) table
2. Create a new release section with the version and date
3. Categorize changes using `Added`, `Changed`, `Fixed`, `Deprecated`, or `Removed`
4. Update the status badges (`latest`, `stable`)
5. Move the previous `latest` badge to `stable`
6. Add `Last Updated` timestamp to the page footer

---

*See also: [Quickstart](./1-Getting-Started/quickstart) | [Contributing](./contributing)*

---

| Property | Value |
|---|---|
| Last Updated | 2025-01-27 |
| Audience | All |
| Maintained By | Release Team |