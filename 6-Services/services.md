# Services

The Services section documents the various service layers in ABO, including background services, application services, and external integrations.

---

## Table of Contents

- [Background Services](#background-services)
- [Application Services](#application-services)
- [Integrations](#integrations)

## Background Services

Long-running services that handle orchestration, event listening, and system maintenance.

- **[Background Services](./services-background)** – Orchestrator, MattermostListener, GitHubPoller, WikiSyncService, StartupValidator

## Application Services

Singleton services that provide core business logic and state management.

- **[Application Services](./services-application)** – SessionService, UserService, StartupStatusService, TrafficLoggerService

## Integrations

Typed HTTP clients for communicating with external platforms.

- **[Integrations](./services-integrations)** – MattermostClient, XpectoLiveClient, XpectoLiveWikiClient, GitHubIssueTrackerConnector, GitHubWikiConnector

---

*See also: [Architecture – Connectors](../2-Architecture/architecture-connectors) | [Configuration – Services](../5-Configuration/configuration-services) | [Web API](../2-Architecture/architecture-web-api)*

---

| Property | Value |
|---|---|
| Last Updated | 2025-01-27 |
| Audience | Developers |
| Maintained By | Architecture Team |