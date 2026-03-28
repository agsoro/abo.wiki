# Changelog

> **Purpose:** This page documents the version history of ABO (Agsoro Bot Orchestrator) releases. All notable changes are categorized by type and linked to relevant documentation.

---

## Table of Contents

1. [Introduction](#introduction)
2. [Version History](#version-history)
3. [Release Notes](#release-notes)
4. [Cross-References](#cross-references)

---

## Introduction

The ABO project follows [Semantic Versioning](https://semver.org/) (SemVer) to communicate meaningful changes:

- **Major versions** (`x.0.0`) — Breaking changes to APIs or architecture
- **Minor versions** (`x.x.0`) — New features, backward-compatible
- **Patch versions** (`x.x.x`) — Bug fixes, backward-compatible

Each release includes categorized change notes:

| Category | Description |
|----------|-------------|
| `Added` | New features or capabilities |
| `Changed` | Changes to existing functionality |
| `Fixed` | Bug fixes |
| `Deprecated` | Features scheduled for removal |
| `Removed` | Features removed in this release |

---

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
- **Error message improvements** — More actionable guidance in error responses
- **Integration test coverage expansion** — Additional test cases for connector tools

#### Changed

- **Configuration validation** — Improved startup validation messages
- **Documentation structure** — Reorganized wiki sections for better discoverability

#### Fixed

- **Connector URL validation** — Enhanced SSRF protection for outbound requests
- **Session state handling** — Fixed race conditions in concurrent operations

---

### v1.1.0 (2024-12-15)

**Status:** stable

#### Added

- **Mattermost integration** — Bot listener service for team communication channels
- **Background services architecture** — CronjobAutoStartService and EnvironmentValidationService
- **PMO Tools** — Issue management tools for SpecialistAgent (create_sub_issue, update_issue)
- **Wiki connector** — read_wiki_page and update_wiki_page tools

#### Changed

- **Agent selection logic** — Improved ManagerAgent delegation workflow
- **Tool security model** — Enhanced IAboTool pattern with authorization checks

#### Fixed

- **Issue tracker connector** — Fixed pagination handling for large issue lists
- **API endpoint errors** — Resolved request validation issues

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

## Cross-References

For more details on ABO architecture and development:

| Topic | Description |
|-------|-------------|
| [Architecture Overview](2-Architecture/architecture-overview) | Agent loop, connectors, and technical context |
| [Directory Structure](2-Architecture/architecture-directory-structure) | Code organization and project layout |
| [Contributing](Project/contributing) | Developer contribution guidelines |

---

## Adding Release Notes

When preparing a new release, update this page with:

1. Add a new row to the [Version History](#version-history) table
2. Create a new release section with the version and date
3. Categorize changes using `Added`, `Changed`, `Fixed`, `Deprecated`, or `Removed`
4. Update the status badges (`latest`, `stable`, `deprecated`)
5. Move the previous `latest` badge to `stable`
6. Add `Last Updated` timestamp to the page footer

---

| Property | Value |
|---|---|
| Last Updated | 2025-01-20 |
| Audience | All (developers and end users) |
| Maintained By | Release team |
