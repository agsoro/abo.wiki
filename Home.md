# ABO – Agsoro Bot Orchestrator Handbook

ABO is a lightweight, privacy-first AI orchestration platform for automating issue management and project workflows. It uses a **multi-agent architecture** where a Supervisor routes requests to specialized agents that perform work via local tool calls — no data ever leaves your environment unless you choose to send it.

---

## Handbook Sections

### [1. Getting Started](1-Getting-Started/Home)
New to ABO? Start here for setup guides and testing documentation.
- [Quickstart](quickstart) — 5-step setup guide
- [Linux Setup](1-Getting-Started/setup-linux) — Install and configure ABO on Ubuntu/Debian
- [Testing Overview](1-Getting-Started/testing-overview) — Test suite structure and execution

### [2. Architecture](2-Architecture/architecture-overview)
Understand the core ABO architecture, connectors, and data structures.
- [Overview](2-Architecture/architecture-overview) — Agent loop, lightweight vs MCP, data privacy
- [Connectors](2-Architecture/architecture-connectors) — LocalWorkspaceConnector, wiki/issue tracker connectors, SSRF protection
- [Runtime Data](2-Architecture/architecture-runtime-data) — `/Data/` folder structure and key files
- [Web API](2-Architecture/architecture-web-api) — All REST endpoints with request/response schemas
- [Directory Structure](2-Architecture/architecture-directory-structure) — Code directory overview

### [3. Agents](3-Agents/agents-overview)
Learn about the agent system and available roles.
- [Overview](3-Agents/agents-overview) — AgentSupervisor, IAgent, agent selection
- [ManagerAgent](3-Agents/agents-manager-agent) — Project Lead / delegation workflow
- [SpecialistAgent](3-Agents/agents-specialist-agent) — Role-based worker, lifecycle, connector tools
- [Roles Reference](3-Agents/roles-reference) — Authoritative per-role tool lists and system prompts

### [4. Tools](4-Tools/tools-overview)
Explore the IAboTool pattern and available tools.
- [Overview](4-Tools/tools-overview) — IAboTool pattern, security model
- [Global Tools](4-Tools/tools-general) — Tools available to ManagerAgent
- [PMO Tools](4-Tools/tools-pmo) — Issue management tools (update_issue, create_sub_issue)
- [Connector Tools](4-Tools/tools-connector) — All SpecialistAgent connector tools

### [5. Configuration](5-Configuration/configuration-appsettings)
Configure ABO for your environment.
- [appsettings](5-Configuration/configuration-appsettings) — Config keys and setup
- [Secrets](5-Configuration/configuration-secrets) — Secret management, user-secrets, env vars
- [Environments](5-Configuration/configuration-environments) — environments.json, wiki types, issue tracker config

### [6. Services](6-Services/services-background)
Background services and integrations.
- [Background Services](6-Services/services-background) — MattermostListenerService, CronjobAutoStartService, EnvironmentValidationService
- [Application Services](6-Services/services-application) — SessionService, UserService, StartupStatusService
- [Integrations](6-Services/services-integrations) — MattermostClient, XpectoLiveClient, XpectoLiveWikiClient

### [7. Workflows](7-Workflows/workflows-overview)
Understand the workflow phases and transitions.
- [Overview](7-Workflows/workflows-overview) — All 5 workflow phases, roles, transitions

### [8. Troubleshooting](8-Troubleshooting/Home)
Common issues and debugging guides.
- [Common Issues](8-Troubleshooting/Home) — FAQ and troubleshooting tips

---

## For End Users

User-focused guides for interacting with ABO through the Web UI and Mattermost integration.

- [Usage Guide](usage-guide) — Common operations, workflows, and best practices for end users

---

## Repository Layout

| Directory | Purpose |
|---|---|
| `/Abo.Pm/` | Main backend: agents, API, services, tools |
| `/Abo.Core/` | Shared contracts, connectors, orchestrator |
| `/Abo.Tests/` | Unit and integration tests |
| `/Ideas/` | Experimental/parked features (Abo.Quiz, Abo.Workflow) |

---

## Archived Documentation

Historical issue-specific documentation has been archived in [_archived/](_archived/) for reference but is not part of the main handbook navigation.

---

*For repository-level entry points see the [README](https://github.com/agsoro/abo#readme). Non-documentation artifacts (`wiki_schemas.json`, `xpectolive-swagger.json`) remain in `/Abo.Pm/Docs/`.*