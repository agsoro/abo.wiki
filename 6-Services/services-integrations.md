# Services – Integrations

ABO integrates with external platforms via typed `HttpClient` services. HTTP infrastructure is strictly separated from AI tool execution.

---

## Table of Contents

- [Mattermost](#mattermost)
- [XpectoLive](#xpectolive)
- [GitHub](#github)
- [HTTP Architecture Pattern](#http-architecture-pattern)

## Mattermost

### `MattermostClient`

- **Namespace**: `Abo.Integrations.Mattermost`
- **Type**: Typed `HttpClient` (DI-registered via `IHttpClientFactory`)
- **Purpose**: REST communication with the Mattermost API (`/api/v4/`).
- **Configuration**: `Integrations:Mattermost:BaseUrl` and `Integrations:Mattermost:BotToken`

**Methods**:

| Method | Description |
|---|---|
| `SendMessageAsync(channelId, message, rootId?)` | Sends a message to a channel. Optionally as a thread reply. |
| `SendTypingAsync(channelId, parentId?)` | Sends a typing indicator to a channel. |
| `GetUsernameAsync(userId)` | Resolves a Mattermost user ID to a display username. |

---

## XpectoLive

### `XpectoLiveClient`

- **Namespace**: `Abo.Integrations.XpectoLive`
- **Type**: Typed `HttpClient`
- **Purpose**: Communication with the XpectoLive Backoffice REST API.
- **Authentication**: `x-api-key` header.
- **Configuration**: `Integrations:XpectoLive:BaseUrl` and `Integrations:XpectoLive:ApiKey`

**Methods**:

| Method | Description |
|---|---|
| `GetTicketsAsync(queryParameters)` | Retrieves tickets from the XpectoLive API. |

---

### `XpectoLiveWikiClient`

- **Namespace**: `Abo.Integrations.XpectoLive`
- **Purpose**: Full implementation for the XpectoLive Wiki API.

**Methods** (selection):

| Method | Description |
|---|---|
| `GetSpacesAsync()` | Retrieve all wiki spaces. |
| `CreateSpaceAsync(spaceNew)` | Create a new wiki space. |
| `GetPageAsync(spaceId, pageId)` | Read a wiki page by ID. |
| `CreatePageAsync(spaceId, pageNew)` | Create a new wiki page. |
| `UpdatePageDraftAsync(...)` | Update a page draft. |
| `PublishPageDraftAsync(...)` | Publish a draft page. |
| `MovePageAsync(...)` | Move a wiki page. |
| `CopyPageAsync(...)` | Copy a wiki page. |
| `JoinCollaborativeRoomAsync(...)` | Join a collaborative editing room. |

---

## GitHub

### `GitHubIssueTrackerConnector`

- **Namespace**: `Abo.Integrations.GitHub`
- **Purpose**: Full GitHub API integration for issue tracking and project board management.
- **APIs Used**: GitHub REST API (issues, comments) + GitHub GraphQL API (project board assignment).

### `GitHubWikiConnector`

- **Namespace**: `Abo.Integrations.GitHub`
- **Purpose**: Reads and writes wiki pages via a local git clone of the GitHub wiki repository.
- **Local Clone**: `.github-wiki/` in the repository root.

---

## HTTP Architecture Pattern

```
┌─────────────────────────┐
│   AI Tool (IAboTool)     │  ← Receives LLM arguments as JSON
└────────────┬────────────┘
             │ DI
             ▼
┌─────────────────────────┐
│  Integration Client     │  ← Handles auth, retries, serialization
│  (MattermostClient,     │    No knowledge of AI tool-calling schemas
│   XpectoLiveClient,     │
│   GitHubClient)          │
└────────────┬────────────┘
             │ HTTP
             ▼
┌─────────────────────────┐
│   External Service      │
│  (Mattermost, GitHub,   │
│   XpectoLive)           │
└─────────────────────────┘
```

This pattern prevents LLM tools from being bloated with authentication and HTTP retry logic.

---

*See also: [Background Services](./services-background) | [Application Services](./services-application) | [Configuration – Secrets](../5-Configuration/configuration-secrets) | [Architecture – Connectors](../2-Architecture/architecture-connectors)*

---

| Property | Value |
|---|---|
| Last Updated | 2025-01-27 |
| Audience | Developers |
| Maintained By | Architecture Team |
