# Services – Background Services

ABO uses the .NET `BackgroundService` (IHostedService) pattern for long-running background tasks.

---

## Table of Contents

- [Orchestrator](#orchestrator)
- [MattermostListener](#mattermostlistener)
- [GitHubPoller](#githubpoller)
- [WikiSyncService](#wikisyncservice)
- [StartupValidator](#startupvalidator)

## `Orchestrator`

- **Namespace**: `Abo.Orchestration`
- **Purpose**: Central orchestration service that manages agent lifecycles and message routing.
- **Pattern**: `BackgroundService`
- **Configuration**: `Services:Orchestrator:Enabled` (default: true)

### Responsibilities

- Accepts incoming requests from Mattermost, GitHub, and Web API.
- Routes requests to appropriate agents based on intent and context.
- Manages agent lifecycle (creation, execution, cleanup).
- Handles conversation state and session management.

---

## `MattermostListener`

- **Namespace**: `Abo.Integrations.Mattermost`
- **Purpose**: Listens for incoming Mattermost messages that mention the ABO bot.
- **Pattern**: `BackgroundService` using WebSocket connection to Mattermost.
- **Configuration**: `Integrations:Mattermost:Enabled` (default: true)

### Workflow

1. Connects to Mattermost via WebSocket.
2. Filters messages mentioning `@abo`.
3. Forwards messages to the `Orchestrator` for processing.
4. Sends responses back to the originating channel.

---

## `GitHubPoller`

- **Namespace**: `Abo.Integrations.GitHub`
- **Purpose**: Periodically polls GitHub issues and comments for new activity.
- **Pattern**: `BackgroundService` with configurable polling interval.
- **Configuration**: `Integrations:GitHub:Enabled` (default: true), `PollingIntervalMinutes`

### Workflow

1. Polls configured GitHub repositories at regular intervals.
2. Detects new issues, comments, and label changes.
3. Forwards relevant events to the `Orchestrator`.
4. Updates local cache of issue states.

---

## `WikiSyncService`

- **Namespace**: `Abo.Integrations.GitHub`
- **Purpose**: Synchronizes the local wiki git clone with the remote GitHub wiki repository.
- **Pattern**: `BackgroundService` with configurable sync interval.
- **Configuration**: `Integrations:GitHub:WikiSyncEnabled` (default: true)

### Workflow

1. Periodically pulls changes from the remote wiki repository.
2. Updates the local `.github-wiki/` clone.
3. Pushes any local changes made by agents.
4. Handles merge conflicts gracefully.

---

## `StartupValidator`

- **Namespace**: `Abo.Services`
- **Purpose**: Validates all required services and configurations during application startup.
- **Pattern**: `IHostedService` (runs once at startup)
- **Configuration**: `Services:StartupValidator:Enabled` (default: true)

### Validation Checks

- Database connectivity
- External API availability (GitHub, Mattermost, XpectoLive)
- Configuration completeness
- Required permissions

---

*See also: [Application Services](./services-application) | [Integrations](./services-integrations) | [Configuration – Services](../5-Configuration/configuration-services)*

---

| Property | Value |
|---|---|
| Last Updated | 2025-01-27 |
| Audience | Developers |
| Maintained By | Architecture Team |