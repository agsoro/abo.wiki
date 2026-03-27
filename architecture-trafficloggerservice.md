# TrafficLoggerService Architecture

The `TrafficLoggerService` is designed to centralize and standardize the logging of LLM traffic and consumption across the ABO platform. It replaces scattered logging logic in `Orchestrator.cs` and provides a thread-safe, asynchronous API for both writing and reading logs.

## Core Responsibilities

1.  **Traffic Logging:** Captures raw LLM requests and responses (JSONL format).
2.  **Consumption Logging:** Tracks token usage, call counts, and costs per session and per issue.
3.  **Log Retention:** Implements a rolling window to keep the last $N$ entries (default 500) to manage disk space.
4.  **Issue Accumulation:** Aggregates total cost and calls per issue ID in separate JSON files.

## Technical Details

-   **Service Lifetime:** `Singleton`
-   **Concurrency:** Managed via `SemaphoreSlim` for file access.
-   **Storage:** 
    -   `Data/llm_traffic.jsonl`: Global traffic log.
    -   `Data/llm_consumption.jsonl`: Global consumption log.
    -   `Data/IssueConsumption/{issueId}.json`: Per-issue aggregated data.
-   **Configuration:** `Config:MaxLogEntries` (int, default 500).

## API Surface

### Logging
- `Task LogTrafficAsync(string sessionId, string type, string content)`
- `Task LogConsumptionAsync(string sessionId, string model, int callCount, int inputTokens, int outputTokens, double totalCost, string? issueId = null)`

### Reading (for Dashboard)
- `Task<List<JsonElement>> GetTrafficAsync(int limit)`
- `Task<List<JsonElement>> GetConsumptionAsync(int limit)`
