# ABO – Agsoro Bot Orchestrator

ABO is a lightweight, privacy-first AI orchestration platform for automating issue management and project workflows. It uses a **multi-agent architecture** where a Supervisor routes requests to specialized agents that perform work via local tool calls — no data ever leaves your environment unless you choose to send it.

---

## Quick Start

1. **Clone the repository** and ensure all dependencies are present.
2. **Configure** secrets and environments (see [Configuration](Configuration/appsettings.md)).
3. **Run** the application: `dotnet run --project Abo.Pm`
4. **Test**: `dotnet test Abo.sln`
5. Access the **Web UI** at `http://localhost:{port}/` or connect via **Mattermost**.

---

## Documentation

### Architecture
- [Overview](Architecture/overview.md) — Agent loop, lightweight vs MCP, data privacy
- [Connectors](Architecture/connectors.md) — LocalWorkspaceConnector, wiki/issue tracker connectors, SSRF protection
- [Runtime Data](Architecture/runtime-data.md) — `/Data/` folder structure and key files
- [Web API](Architecture/web-api.md) — All REST endpoints with request/response schemas
- [Directory Structure](Architecture/directory-structure.md) — Code directory overview

### Agents
- [Overview](Agents/overview.md) — AgentSupervisor, IAgent, agent selection
- [ManagerAgent](Agents/manager-agent.md) — Project Lead / delegation workflow
- [SpecialistAgent](Agents/specialist-agent.md) — Role-based worker, lifecycle, connector tools

### Tools
- [Overview](Tools/overview.md) — IAboTool pattern, security model
- [Global Tools](Tools/global-tools.md) — Tools available to all agents
- [Connector Tools](Tools/connector-tools.md) — All SpecialistAgent connector tools

### Configuration
- [appsettings](Configuration/appsettings.md) — Config keys and setup
- [Secrets](Configuration/secrets.md) — Secret management, user-secrets, env vars
- [Environments](Configuration/environments.md) — environments.json, wiki types, issue tracker config

### Services
- [Background Services](Services/background-services.md) — MattermostListenerService, CronjobAutoStartService, EnvironmentValidationService
- [Application Services](Services/application-services.md) — SessionService, UserService, StartupStatusService
- [Integrations](Services/integrations.md) — MattermostClient, XpectoLiveClient, XpectoLiveWikiClient

### Workflows
- [Overview](Workflows/overview.md) — All 5 workflow phases, roles, transitions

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
