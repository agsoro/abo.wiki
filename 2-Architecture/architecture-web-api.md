# Web API

ABO exposes a minimal REST API (ASP.NET Core Minimal APIs) and a static Web UI.

---

## Table of Contents

- [Endpoints](#endpoints)
- [Static Web UI](#static-web-ui)

## Endpoints

### `GET /api/status`
**Description**: Returns the current status of the ABO application (health check).  
**Authentication**: None  
**Response (200)**:
```json
{
  "status": "Running",
  "model": "anthropic/claude-haiku-4.5",
  "hasApiKey": true
}
```

---

### `GET /api/issues`
**Description**: Lists all active issues across all configured environments.  
**Response (200)**:
```json
[
  {
    "id": "57",
    "title": "documentation: move /Docs to the wiki",
    "typeId": "",
    "project": "release-next",
    "currentStep": {
      "stepId": "planned",
      "stepName": "Solution Planning",
      "requiredRole": "Role_Architect"
    },
    "environmentName": "abo",
    "status": "open",
    "parentId": null
  }
]
```

> **Note**: The `project` field was added as part of issue #180 (Dashboard feature). Values: `requested`, `release-current`, `release-next`, `planned`, or empty.

---

### `GET /api/issues/{id}/status`
**Description**: Returns the current status of a specific issue.  
**Parameters**: `id` — The issue ID (e.g., `57`).  
**Response (200)**:
```json
{
  "status": "open",
  "lastUpdated": "2025-05-22T10:30:00Z"
}
```
**Response (404)**: If no issue with this ID is found.

---

### `GET /api/issues/{id}/notes`
**Description**: Retrieves the notes/annotations for a specific issue.  
**Parameters**: `id` — The issue ID (e.g., `372`).  
**Response (200)**:
```json
{
  "notes": "Additional context about this issue..."
}
```
**Response (404)**: If no issue with this ID is found.

> **Note**: For GitHub issues, notes are stored using a `--- **ABO Notes:**` delimiter in the issue body. This endpoint extracts and returns just the notes content.

---

### `PATCH /api/issues/{id}/notes`
**Description**: Updates the notes/annotations for a specific issue without modifying the issue body or other fields.  
**Parameters**: `id` — The issue ID (e.g., `372`).  
**Request Body** (`application/json`):
```json
{
  "notes": "Updated notes content for this issue."
}
```
**Response (200)**:
```json
{
  "success": true,
  "notes": "Updated notes content for this issue."
}
```
**Response (404)**: If no issue with this ID is found.

> **Note**: For GitHub issues, this endpoint preserves the original issue body and only updates the notes section (delimited by `--- **ABO Notes:**`).

---

### `GET /api/issues/{id}/details`
**Description**: Returns comprehensive details for a specific issue, including notes and comments.  
**Parameters**: `id` — The issue ID (e.g., `372`).  
**Response (200)**:
```json
{
  "id": "372",
  "title": "feature: abo: add annotation/note functionality to dashboard",
  "description": "Add the ability to annotate or add notes to issues directly through the dashboard interface...",
  "status": "open",
  "type": "feature",
  "labels": ["size: M", "env: abo"],
  "environmentName": "abo",
  "project": "release-current",
  "notes": "Additional context about this issue...",
  "comments": [
    {
      "id": 1,
      "body": "First comment on this issue",
      "author": "user@example.com",
      "createdAt": "2025-05-22T10:30:00Z"
    }
  ],
  "createdAt": "2025-05-20T08:00:00Z",
  "updatedAt": "2025-05-22T14:45:00Z"
}
```
**Response (404)**: If no issue with this ID is found.

---

### `GET /api/open-work`
**Description**: Returns all open (non-closed) issues with their current workflow step.  
**Response (200)**: JSON array of issue objects with `issueId`, `title`, `currentStep`, `environmentName`, `status`, `lastUpdated`.

---

### `GET /api/sessions`
**Description**: Returns active agent sessions with history length, timestamps, and current issue context.  
**Response (200)**: JSON array of session objects.

```json
[
  {
    "sessionId": "dashboard-action-290-1234567",
    "messageCount": 5,
    "lastActivity": "2024-01-15T10:30:45Z",
    "lastRole": "assistant",
    "currentIssueId": "290",
    "currentIssueTitle": "improve dashboard feedback"
  },
  {
    "sessionId": "web-session",
    "messageCount": 12,
    "lastActivity": "2024-01-15T10:25:30Z",
    "lastRole": "user",
    "currentIssueId": null,
    "currentIssueTitle": null
  }
]
```

**Response Fields:**
- `sessionId` (string): Unique session identifier.
- `messageCount` (integer): Number of messages in the session history.
- `lastActivity` (string): ISO 8601 timestamp of the most recent activity.
- `lastRole` (string): Role of the last message (`"user"` or `"assistant"`).
- `currentIssueId` (nullable string): ID of the issue currently being processed by this session. `null` if no issue context is set.
- `currentIssueTitle` (nullable string): Title of the current issue for dashboard display. `null` if not provided or no issue context is set.

---

### `GET /api/llm-traffic`
**Description**: Returns LLM API call/response log entries (newest first).  
**Query Parameters**: `?limit=N` (default: 100)  
**Response (200)**: JSON array of log entries from `Data/llm_traffic.jsonl`.

---

### `GET /api/llm-consumption`
**Description**: Returns LLM token/cost statistics per agent run (newest first).  
**Query Parameters**: `?limit=N` (default: 100)  
**Response (200)**: JSON array of consumption entries from `Data/llm_consumption.jsonl`.

---

### `POST /api/interact`
**Description**: Main chat endpoint. Processes a user message, selects the appropriate agent, and returns the AI response.  
**Request Body** (`application/json`):
```json
{
  "message": "Start working on open issues.",
  "userName": "max.muster",
  "userId": "mm-user-id-123",
  "sessionId": "channel-id-abc",
  "channelId": "channel-id-abc",
  "parentId": null,
  "issueId": "290",
  "issueTitle": "improve dashboard feedback"
}
```

**Request Parameters:**
- `message` (required): The user message.
- `userName` (optional): Display name. Default: `"Web User"`.
- `userId` (optional): Unique user ID. Default: `sessionId`.
- `sessionId` (optional): Session/channel ID for conversation history. Default: `"web-session"`.
- `channelId` (optional): Mattermost channel ID — when provided, a typing indicator is sent while the agent is processing.
- `parentId` (optional): Mattermost thread/parent post ID for threading the typing indicator.
- `issueId` (optional, string): ID of the issue this interaction is related to (e.g., `"290"`). When provided, the session is tagged with this issue context.
- `issueTitle` (optional, string): Title of the issue for dashboard display convenience.

**Response (200)**:
```json
{
  "output": "Task delegated successfully. Specialist completed: ..."
}
```
**Response (400)**: If `message` is empty.

---

## Static Web UI

ABO serves static files from `wwwroot/`:

| Path | Description |
|------|-------------|
| `/` or `/index.html` | Main Chat UI |
| `/dashboard/index.html` | Environment Dashboard (lifecycle overview + live agent status) |
| `/agents/index.html` | Agent / session overview |
| `/open-work/index.html` | Open work dashboard |
| `/llm-traffic/index.html` | LLM traffic log viewer |
| `/llm-stats/index.html` | LLM consumption statistics dashboard |

---

*See also: [Architecture Overview](./architecture-overview) | [Services](../6-Services/services-background)*

---

| Property | Value |
|---|---|
| Last Updated | 2025-01-27 |
| Audience | Developers |
| Maintained By | Architecture Team |