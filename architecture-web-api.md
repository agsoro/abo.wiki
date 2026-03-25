# Web API

ABO exposes a minimal REST API (ASP.NET Core Minimal APIs) and a static Web UI.

---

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

### `GET /api/open-work`
**Description**: Returns all open (non-closed) issues with their current workflow step.  
**Response (200)**: JSON array of issue objects with `issueId`, `title`, `currentStep`, `environmentName`, `status`, `lastUpdated`.

---

### `GET /api/sessions`
**Description**: Returns active agent sessions with history length and timestamps.  
**Response (200)**: JSON array of session objects.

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
  "parentId": null
}
```
- `message` (required): The user message.
- `userName` (optional): Display name. Default: `"Web User"`.
- `userId` (optional): Unique user ID. Default: `sessionId`.
- `sessionId` (optional): Session/channel ID for conversation history. Default: `"web-session"`.
- `channelId` (optional): Mattermost channel ID — when provided, a typing indicator is sent while the agent is processing.
- `parentId` (optional): Mattermost thread/parent post ID for threading the typing indicator.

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

*See also: [Architecture Overview](architecture-overview) | [Services](services-background)*
