# TrafficLoggerService Architecture

The `TrafficLoggerService` centralizes LLM traffic and consumption logging.

## Core Responsibilities
1. Traffic Logging: Captures raw LLM requests/responses (JSONL format)
2. Consumption Logging: Tracks token usage, call counts, costs per session/issue
3. Log Retention: Rolling window (default 500 entries)
4. Issue Accumulation: Aggregates total cost/calls per issue

## Storage
- `Data/llm_traffic.jsonl` — Global traffic log
- `Data/llm_consumption.jsonl` — Global consumption log
- `Data/IssueConsumption/{issueId}.json` — Per-issue aggregated data

---

*This is archived documentation. See consolidated architecture docs.*
