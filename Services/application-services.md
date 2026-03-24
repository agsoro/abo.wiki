# Services – Application Services

Application services are singleton services that provide core business logic and state management.

---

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

---

## `UserService`

- **Namespace**: `Abo.Core.Services`
- **Lifecycle**: Singleton
- **Purpose**: Persists user data (Mattermost user ID, username, roles) in `Data/users.json`.

### Details

- **File format**: JSON dictionary with the username as the key.
- **Thread Safety**: All read and write operations are protected by a `lock` object.
- **Storage**: `Data/users.json` (relative to the `Abo.Pm` working directory at runtime).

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

*See also: [Background Services](background-services.md) | [Integrations](integrations.md) | [Web API](../Architecture/web-api.md)*
