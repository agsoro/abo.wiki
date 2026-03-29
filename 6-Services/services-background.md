# Services – Background Services

Background services in ABO are `IHostedService` implementations that run continuously in the background.

---

## Table of Contents

- [MattermostListenerService](#mattermostlistenerservice)
- [CronjobAutoStartService](#cronjobautostartservice)
- [EnvironmentValidationService](#environmentvalidationservice)

## `MattermostListenerService`

- **Namespace**: `Abo.Integrations.Mattermost`
- **Type**: `BackgroundService` (`IHostedService`)
- **Purpose**: Connects via **WebSocket** to the Mattermost server and continuously listens for new posts (`posted` events) in channels and direct messages.

### Flow

1. Opens a WebSocket connection to `{MattermostBaseUrl}/websocket` with `Bearer` token authentication.
2. Receives incoming events. Non-`posted` events are ignored.
3. On `hello` or `status_change` events, the bot user ID is cached for self-identification.
4. The bot's own messages are filtered out using the cached user ID (loop prevention).
5. The `AgentSupervisor` selects the appropriate agent (with conversation history as context).
6. During agent processing, a typing indicator (`typing`) is sent to the channel every 5 seconds.
7. The final response is sent back via the REST API (`MattermostClient.SendMessageAsync`).

### Error Handling

On connection drops, a reconnect is automatically attempted after 10 seconds.

### Configuration

Requires `Integrations:Mattermost:BaseUrl` and `Integrations:Mattermost:BotToken` in `appsettings.json` / user secrets.

---

## `CronjobAutoStartService`

- **Namespace**: `Abo.Services`
- **Type**: `BackgroundService`
- **Purpose**: Periodically checks for open work items and automatically starts the `ManagerAgent` to process them.
- **Interval**: Runs every 10 minutes.
- **Concurrency Guard**: Skips a cycle if a previous agent run is still in progress.

---

## `EnvironmentValidationService`

- **Namespace**: `Abo.Services`
- **Type**: `IHostedService`
- **Purpose**: Validates the configured environments at startup — checks that all referenced directories exist, issue tracker configurations are valid, and wiki connectors can be initialized.
- **Runs**: Once at startup. Logs warnings for any misconfigured environments.

---

*See also: [Application Services](./services-application) | [Integrations](./services-integrations) | [Configuration – Environments](../5-Configuration/configuration-environments)*

---

| Property | Value |
|---|---|
| Last Updated | 2025-01-27 |
| Audience | Developers |
| Maintained By | Architecture Team |
