# ABO – Agsoro Bot Orchestrator

ABO is a lightweight, privacy-first AI orchestration platform for automating issue management and project workflows. It uses a **multi-agent architecture** where a Supervisor routes requests to specialized agents that perform work via local tool calls — no data ever leaves your environment unless you choose to send it.

---

## Quick Start

1. **Clone the repository** and ensure all dependencies are present.
2. **Configure** secrets and environments (see [Configuration](configuration-appsettings)).
3. **Run** the application: `dotnet run --project Abo.Pm`
4. **Test**: `dotnet test Abo.sln`
5. Access the **Web UI** at `http://localhost:{port}/` or connect via **Mattermost**.

---

## Documentation

### Architecture
- [Overview](architecture-overview) — Agent loop, lightweight vs MCP, data privacy
- [Connectors](architecture-connectors) — LocalWorkspaceConnector, wiki/issue tracker connectors, SSRF protection
- [Runtime Data](architecture-runtime-data) — `/Data/` folder structure and key files
- [Web API](architecture-web-api) — All REST endpoints with request/response schemas
- [Directory Structure](architecture-directory-structure) — Code directory overview

### Agents
- [Overview](agents-overview) — AgentSupervisor, IAgent, agent selection
- [ManagerAgent](agents-manager-agent) — Project Lead / delegation workflow
- [SpecialistAgent](agents-specialist-agent) — Role-based worker, lifecycle, connector tools

### Tools
- [Overview](tools-overview) — IAboTool pattern, security model
- [Global Tools](tools-general) — Tools available to ManagerAgent
- [PMO Tools](tools-pmo) — Issue management tools (update_issue, create_sub_issue)
- [Connector Tools](tools-connector) — All SpecialistAgent connector tools

### Configuration
- [appsettings](configuration-appsettings) — Config keys and setup
- [Secrets](configuration-secrets) — Secret management, user-secrets, env vars
- [Environments](configuration-environments) — environments.json, wiki types, issue tracker config

### Services
- [Background Services](services-background) — MattermostListenerService, CronjobAutoStartService, EnvironmentValidationService
- [Application Services](services-application) — SessionService, UserService, StartupStatusService
- [Integrations](services-integrations) — MattermostClient, XpectoLiveClient, XpectoLiveWikiClient

### Reference
- [Workflows](workflows-overview) — All 5 workflow phases, roles, transitions
- [Roles Reference](roles-reference) — Authoritative per-role tool lists and system prompts

---

## Repository Layout

| Directory | Purpose |
|---|---|
| `/Abo.Pm/` | Main backend: agents, API, services, tools |
| `/Abo.Core/` | Shared contracts, connectors, orchestrator |
| `/Abo.Tests/` | Unit and integration tests |
| `/Ideas/` | Experimental/parked features (Abo.Quiz, Abo.Workflow) |

---

*For repository-level entry points see the [README](https://github.com/agsoro/abo#readme). Non-documentation artifacts (`wiki_schemas.json`, `xpectolive-swagger.json`) remain in `/Abo.Pm/Docs/`.*
