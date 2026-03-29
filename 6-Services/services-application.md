# Services – Application Services

Application services are singleton services that provide core business logic and state management.

---

## Table of Contents

- [SessionService](#sessionservice)
- [UserService](#userservice)
- [StartupStatusService](#startupstatusservice)
- [TrafficLoggerService](#trafficloggerservice)

## `SessionService`

- **Namespace**: `Abo.Core`
- **Lifecycle**: Singleton
- **Purpose**: Manages the **in-memory conversation history** per session (channel or web session).

### Details

- Stores a maximum of **20 messages** per session (oldest are automatically removed when the limit is exceeded).
- Thread-safe via `ConcurrentDictionary` and `lock`.
- The `Orchestrator` uses the `SessionId` (= Mattermost Channel ID or `"web-session"`) as the key.

### Methods

| Method | Description |
|---|---|
| `GetHistory(sessionId)` | Returns the message list for a session (creates it if it doesn't exist). |
| `AddMessage(sessionId, message)` | Adds a message and trims the history if the limit is exceeded. |
| `ClearHistory(sessionId)` | Clears the entire conversation history for a session. |
| `SetCurrentIssue(sessionId, issueId, issueTitle)` | Links a session to an issue context for dashboard tracking. |
| `GetActiveSessions()` | Returns active sessions (cutoff: 30 minutes). |

---

## `UserService`

- **Namespace**: `Abo.Core.Services`
- **Lifecycle**: Singleton
- **Purpose**: Persists user data (Mattermost user ID, username, roles) in `Data/users.json`.

### Details

- **File format**: JSON dictionary with the username as the key.
- **Thread Safety**: All read and write operations are protected by a `lock` object.
- **Storage**: `Data/users.json`

### Methods

| Method | Description |
|---|---|
| `GetOrCreateUser(mattermostId, username)` | Returns an existing user or creates a new one. |
| `UpdateUser(user)` | Saves an updated user instance. |
| `HasRole(mattermostId, role)` | Checks whether a user has a specific role. |
| `AddRole(mattermostId, role)` | Adds a role to a user. |
| `RemoveRole(mattermostId, role)` | Removes a role from a user. |
| `GetAllUsers()` | Returns all users as a list. |

---

## `StartupStatusService`

- **Namespace**: `Abo.Services`
- **Lifecycle**: Singleton
- **Purpose**: Tracks and exposes the startup status of the application (e.g., whether all environments validated successfully). Used by the `GET /api/status` endpoint.

---

## `TrafficLoggerService`

- **Namespace**: `Abo.Core`
- **Lifecycle**: Singleton
- **Purpose**: Centralizes and standardizes LLM traffic and consumption logging.

### Storage

| File | Description |
|---|---|
| `Data/llm_traffic.jsonl` | Global traffic log (requests/responses) |
| `Data/llm_consumption.jsonl` | Global consumption log (tokens, costs) |
| `Data/IssueConsumption/{issueId}.json` | Per-issue aggregated data |

### API Surface

| Method | Description |
|---|---|
| `LogTrafficAsync(...)` | Captures raw LLM requests and responses |
| `LogConsumptionAsync(...)` | Tracks token usage, call counts, and costs |
| `GetTrafficAsync(limit)` | Retrieves traffic log entries for dashboard |
| `GetConsumptionAsync(limit)` | Retrieves consumption data for dashboard |

---

*See also: [Background Services](./services-background) | [Integrations](./services-integrations) | [Web API](../2-Architecture/architecture-web-api)*

---

| Property | Value |
|---|---|
| Last Updated | 2025-01-27 |
| Audience | Developers |
| Maintained By | Architecture Team |
