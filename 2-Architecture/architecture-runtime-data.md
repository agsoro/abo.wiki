# Runtime Data Structure

The `/Data/` directory (located under `bin/{config}/net9.0/Data/` at runtime) contains all ABO runtime data. These files are written and read at runtime and should **not** be checked into version control.

---

## Table of Contents

- [Directory Structure](#directory-structure)
- [Key Data Files](#key-data-files)
- [environments.json Example](#environmentsjson-example)
- [LLM Traffic Log](#llm-traffic-log)
- [TrafficLoggerService](#trafficloggerservice)

## Directory Structure

```
/Data
  /Environments/
    environments.json       - Configured connector environments (name → dir, issue tracker, wiki)
  /Roles/
    (role definitions if overridden)
  users.json                - All users (Mattermost ID, username, roles array)
  llm_traffic.jsonl         - LLM requests/responses log (JSONL format)
  llm_consumption.jsonl     - LLM token/cost tracking per agent run (JSONL format)
```

> **Note:** Issues are tracked directly in GitHub (or the configured issue tracker), not as local files. There are no `/Data/Issues/` or `/Data/Processes/` directories in the current architecture.

---

## Key Data Files

| File | Description |
|---|---|
| `environments.json` | Maps environment names (e.g., `abo`) to local directory paths, issue tracker configs, and wiki configs. Used by the connector for path resolution. |
| `users.json` | Persisted user data: Mattermost ID, username, roles array. |
| `llm_traffic.jsonl` | Debug log: every AI API request and response is logged as a JSON line. Useful for error analysis. Can grow large under heavy usage. |
| `llm_consumption.jsonl` | Token and cost tracking per agent run (prompt tokens, completion tokens, total tokens, cost in USD, session ID). |

---

## `environments.json` Example

```json
[
  {
    "Name": "abo",
    "Type": "local",
    "Os": "win",
    "Dir": "C:\\src\\agsoro\\abo",
    "IssueTracker": {
      "Type": "github",
      "Owner": "agsoro",
      "Repository": "abo",
      "ProjectTitles": {
        "planned": "planned",
        "requested": "requested",
        "release-current": "release 1.1",
        "release-next": "release 1.2"
      }
    },
    "Wiki": {
      "Type": "github",
      "RootPath": "agsoro/abo"
    }
  }
]
```

`ProjectTitles` maps logical project keys (used in issue labels) to the actual GitHub Project board titles. This is required for the `GitHubIssueTrackerConnector` to resolve and update project assignments via the GitHub GraphQL API.

---

## LLM Traffic Log

- **Path**: `Data/llm_traffic.jsonl`
- **Format**: One JSON object per line (JSONL), each with timestamp, request, and response.
- **Usage**: Error analysis, debugging unexpected agent behavior.
- **API**: Accessible via `GET /api/llm-traffic?limit=N` (returns newest entries first).
- **Warning**: Can grow very large under heavy usage. Add to `.gitignore`.

---

## TrafficLoggerService

The `TrafficLoggerService` centralizes and standardizes LLM logging:

| Responsibility | Description |
|---|---|
| Traffic Logging | Captures raw LLM requests and responses (JSONL format) |
| Consumption Logging | Tracks token usage, call counts, and costs per session/issue |
| Log Retention | Rolling window (default 500 entries) to manage disk space |
| Issue Accumulation | Aggregates total cost and calls per issue ID |

**Storage:**
- `Data/llm_traffic.jsonl` — Global traffic log
- `Data/llm_consumption.jsonl` — Global consumption log
- `Data/IssueConsumption/{issueId}.json` — Per-issue aggregated data

---

*See also: [Environments Configuration](../5-Configuration/configuration-environments) | [Web API](./architecture-web-api)*

---

| Property | Value |
|---|---|
| Last Updated | 2025-01-27 |
| Audience | Developers |
| Maintained By | Architecture Team |