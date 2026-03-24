# Services – Integrations

ABO integrates with external platforms via typed `HttpClient` services. HTTP infrastructure is strictly separated from AI tool execution — integration clients handle authentication, retries, and serialization without any knowledge of AI tool-calling schemas.

---

## Mattermost

### `MattermostClient`
- **Namespace**: `Abo.Integrations.Mattermost`
- **Type**: Typed `HttpClient` (DI-registered via `IHttpClientFactory`)
- **Purpose**: REST communication with the Mattermost API (`/api/v4/`).
- **Configuration**: `Integrations:Mattermost:BaseUrl` and `Integrations:Mattermost:BotToken`

**Methods**:

| Method | Description |
|---|---|
| `SendMessageAsync(channelId, message, rootId?)` | Sends a message to a channel. Optionally as a thread reply with `rootId`. |
| `SendTypingAsync(channelId, parentId?)` | Sends a typing indicator to a channel. |
| `GetUsernameAsync(userId)` | Resolves a Mattermost user ID to a display username. |

### `MattermostOptions`
- Configuration class for the `Integrations:Mattermost` section.
- Fields: `BaseUrl`, `BotToken`

---

## XpectoLive

### `XpectoLiveClient`
- **Namespace**: `Abo.Integrations.XpectoLive`
- **Type**: Typed `HttpClient`
- **Purpose**: Communication with the XpectoLive Backoffice REST API.
- **Authentication**: `x-api-key` header (from `Integrations:XpectoLive:ApiKey`).
- **Configuration**: `Integrations:XpectoLive:BaseUrl` and `Integrations:XpectoLive:ApiKey`

**Methods**:

| Method | Description |
|---|---|
| `GetTicketsAsync(queryParameters)` | Retrieves tickets from the XpectoLive API. |

---

### `XpectoLiveWikiClient` / `IXpectoLiveWikiClient`
- **Namespace**: `Abo.Integrations.XpectoLive`
- **Purpose**: Full implementation for the XpectoLive Wiki API.
- **Configuration**: Identical to `XpectoLiveClient`.

**Methods** (selection):

| Method | Description |
|---|---|
| `GetSpacesAsync()` | Retrieve all wiki spaces. |
| `CreateSpaceAsync(spaceNew)` | Create a new wiki space. |
| `GetSpaceAsync(spaceId)` | Retrieve a specific space. |
| `GetSpaceInfoAsync(spaceId)` | Page information for a space. |
| `CreatePageAsync(spaceId, pageNew)` | Create a new wiki page. |
| `GetPageAsync(spaceId, pageId)` | Read a wiki page by ID. |
| `UpdatePageDraftAsync(spaceId, pageId, contentUpdate)` | Update a page draft. |
| `PublishPageDraftAsync(spaceId, pageId)` | Publish a draft page. |
| `MovePageAsync(...)` | Move a wiki page. |
| `CopyPageAsync(...)` | Copy a wiki page. |
| `JoinCollaborativeRoomAsync(...)` | Join a collaborative editing room. |
| `LeaveCollaborativeRoomAsync(...)` | Leave a collaborative editing room. |
| `RdpAsync(domain, user, computerName)` | Initiate an RDP session via XpectoLive. |

### `XpectoLiveOptions`
- Configuration class for the `Integrations:XpectoLive` section.
- Fields: `BaseUrl`, `ApiKey`

---

## GitHub

### `GitHubIssueTrackerConnector`
- **Namespace**: `Abo.Integrations.GitHub`
- **Purpose**: Full GitHub API integration for issue tracking and project board management.
- **APIs Used**: GitHub REST API (issues, comments) + GitHub GraphQL API (project board assignment).
- **Configuration**: `Integrations:GitHub:Token` and `Integrations:GitHub:UserAgent`

### `GitHubWikiConnector`
- **Namespace**: `Abo.Integrations.GitHub`
- **Purpose**: Reads and writes wiki pages via a local git clone of the GitHub wiki repository.
- **Local Clone**: `.github-wiki/` in the repository root.
- **Operations**: Create, update, and move wiki pages — each operation commits and pushes to the GitHub wiki remote.

---

*See also: [Background Services](background-services.md) | [Application Services](application-services.md) | [Configuration – Secrets](../Configuration/secrets.md) | [Architecture – Connectors](../Architecture/connectors.md)*
