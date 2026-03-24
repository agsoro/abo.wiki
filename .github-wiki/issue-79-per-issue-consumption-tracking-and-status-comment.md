# Issue #79 — Per-Issue Consumption Tracking & Final Status Comment

## Goal

When an issue reaches a terminal workflow state (`done` or `invalid`), automatically post a **short, fact-only comment** to the issue containing the aggregated LLM statistics for the full issue lifecycle:

```
🤖 Completed in {N} LLM calls | Est. cost: ${cost:F4}
```

---

## Design Decisions

### 1. Per-Issue Accumulator File

A lightweight JSON file is written/updated after every agent sub-session that processes a given issue:

**Path**: `Data/IssueConsumption/{issueId}.json`

**Schema**:
```json
{
  "issueId": "79",
  "totalCalls": 12,
  "totalCost": 0.0042
}
```

- **Created** automatically (directory created if missing) on first write.
- **Updated** atomically via a `lock` on a per-file `SemaphoreSlim` (or static `ConcurrentDictionary<string, SemaphoreSlim>` keyed by issueId) to handle future concurrent writes safely.
- **Deleted** after the final status comment is posted (`reachedEndEvent == true`), keeping `Data/` clean.
- If the file is missing when the terminal comment is posted (system restart etc.), the comment uses only the current-session data or gracefully omits the cost line.

---

### 2. Passing `issueId` into the Orchestrator

The cleanest approach is to add an **optional `issueId?` parameter** to `Orchestrator.RunAgentLoopAsync`. This makes the correlation explicit, avoids parsing hacks on session IDs, and keeps the API clean.

**Signature change** (`Orchestrator.cs`):
```csharp
public async Task<string> RunAgentLoopAsync(
    IAgent agent,
    string userMessage,
    string sessionId,
    string? userName = null,
    string? userId = null,
    string? issueId = null)   // ← NEW optional parameter
```

`ManagerAgent.HandleDelegateTaskAsync` passes `issueId`:
```csharp
var result = await _orchestrator.RunAgentLoopAsync(
    specialist, initialMessage, subSessionId, "ManagerAgent",
    issueId: issueId);   // ← NEW
```

---

### 3. Accumulation in `LogConsumptionAsync`

`Orchestrator.LogConsumptionAsync` is extended to, in addition to appending to the global `llm_consumption.jsonl`, **read-modify-write** the per-issue accumulator file when `issueId` is provided.

```csharp
private static readonly ConcurrentDictionary<string, SemaphoreSlim> _issueFileLocks = new();

private async Task LogConsumptionAsync(
    string sessionId, string model,
    int callCount, int inputTokens, int outputTokens, double totalCost,
    string? issueId = null)
{
    // ... existing global JSONL write ...

    if (!string.IsNullOrWhiteSpace(issueId))
    {
        await AccumulateIssueConsumptionAsync(issueId, callCount, totalCost);
    }
}

private async Task AccumulateIssueConsumptionAsync(string issueId, int calls, double cost)
{
    var lockObj = _issueFileLocks.GetOrAdd(issueId, _ => new SemaphoreSlim(1, 1));
    await lockObj.WaitAsync();
    try
    {
        var dir = Path.Combine(AppContext.BaseDirectory, "Data", "IssueConsumption");
        Directory.CreateDirectory(dir);
        var filePath = Path.Combine(dir, $"{issueId}.json");

        IssueConsumptionRecord record;
        if (File.Exists(filePath))
        {
            var json = await File.ReadAllTextAsync(filePath);
            record = JsonSerializer.Deserialize<IssueConsumptionRecord>(json)
                     ?? new IssueConsumptionRecord { IssueId = issueId };
        }
        else
        {
            record = new IssueConsumptionRecord { IssueId = issueId };
        }

        record.TotalCalls += calls;
        record.TotalCost += cost;

        await File.WriteAllTextAsync(filePath,
            JsonSerializer.Serialize(record, new JsonSerializerOptions { WriteIndented = true }));
    }
    finally
    {
        lockObj.Release();
    }
}
```

**Model** (new file `Abo.Core/Models/IssueConsumptionRecord.cs`):
```csharp
namespace Abo.Core.Models;

public class IssueConsumptionRecord
{
    public string IssueId { get; set; } = string.Empty;
    public int TotalCalls { get; set; }
    public double TotalCost { get; set; }
}
```

> Note: `totalInputTokens` and `totalOutputTokens` are intentionally omitted from the per-issue file to keep it minimal (per issue requirements). They remain in the global `llm_consumption.jsonl`.

---

### 4. Final Comment in `SpecialistAgent.HandleCompleteTaskAsync`

`SpecialistAgent` already has access to `_currentIssueId` at the time `HandleCompleteTaskAsync` runs. After the `reachedEndEvent` check and **before** clearing `_currentIssueId`, read the accumulator and post a status comment.

```csharp
if (reachedEndEvent)
{
    // Read per-issue accumulator (best-effort)
    var consumptionFilePath = Path.Combine(
        AppContext.BaseDirectory, "Data", "IssueConsumption", $"{_currentIssueId}.json");

    int totalCalls = 0;
    double totalCost = 0.0;
    bool hasData = false;

    if (File.Exists(consumptionFilePath))
    {
        try
        {
            var json = await File.ReadAllTextAsync(consumptionFilePath);
            var record = JsonSerializer.Deserialize<IssueConsumptionRecord>(json);
            if (record != null)
            {
                totalCalls = record.TotalCalls;
                totalCost = record.TotalCost;
                hasData = true;
            }
        }
        catch { /* ignore – graceful degradation */ }
    }

    if (hasData)
    {
        var statusComment = $"🤖 Completed in {totalCalls} LLM calls | Est. cost: ${totalCost:F4}";
        try
        {
            await _currentIssueTracker.AddIssueCommentAsync(_currentIssueId, statusComment);
        }
        catch { /* non-blocking */ }

        // Clean up accumulator file
        try { File.Delete(consumptionFilePath); } catch { }
    }
}
```

**Placement**: After the `UpdateIssueAsync` call (issue already closed), before the state-clearing block (`_currentIssueId = null`, etc.).

---

### 5. `issueId` Availability in `SpecialistAgent`

`SpecialistAgent` already holds `_currentIssueId` as an instance field set during construction and `InitializeWorkspaceAsync`. No additional plumbing is needed here.

However, `SpecialistAgent` does **not** currently have a reference to the `Orchestrator` for reading the accumulator — **it doesn't need one**. The accumulator file is a plain JSON file in a well-known path, read directly via `System.IO`.

---

## Files to Modify

| File | Change |
|------|--------|
| `Abo.Core/Core/Orchestrator.cs` | Add `issueId?` param to `RunAgentLoopAsync`; pass to all `LogConsumptionAsync` call sites; add `AccumulateIssueConsumptionAsync`; add static `_issueFileLocks` dict |
| `Abo.Pm/Agents/ManagerAgent.cs` | Pass `issueId` to `RunAgentLoopAsync` in `HandleDelegateTaskAsync` |
| `Abo.Pm/Agents/SpecialistAgent.cs` | In `HandleCompleteTaskAsync`: read accumulator file on terminal event; post short status comment; delete accumulator file |
| `Abo.Core/Models/IssueConsumptionRecord.cs` | **NEW** — POCO for per-issue accumulator JSON schema |

No schema/contract changes. No new NuGet dependencies. No DB migrations.

---

## Data Flow Summary

```
ManagerAgent.HandleDelegateTaskAsync(issueId)
  → RunAgentLoopAsync(..., issueId: "79")
      → [each loop, on complete_task sentinel] LogConsumptionAsync(..., issueId: "79")
          → AccumulateIssueConsumptionAsync("79", calls, cost)
              → Data/IssueConsumption/79.json  (read-modify-write)

SpecialistAgent.HandleCompleteTaskAsync
  [if reachedEndEvent]
  → Read Data/IssueConsumption/79.json
  → AddIssueCommentAsync("🤖 Completed in 12 LLM calls | Est. cost: $0.0042")
  → Delete Data/IssueConsumption/79.json
```

---

## Edge Cases

| Scenario | Handling |
|----------|----------|
| File missing at terminal step (e.g., system restart) | `hasData = false` → skip status comment gracefully |
| Concurrent agent runs for same issue (future) | `SemaphoreSlim` per `issueId` in `ConcurrentDictionary` |
| Issue never reaches terminal state | Accumulator file remains in `Data/IssueConsumption/` — harmless, can be cleaned manually |
| `AddIssueCommentAsync` fails for status comment | Wrapped in `try/catch` — non-blocking, issue already closed |
| Zero cost (local/free model) | Comment still posts: `🤖 Completed in 5 LLM calls | Est. cost: $0.0000` |

---

## Acceptance Criteria

- [ ] After an issue closes (`done` or `invalid`), a comment is automatically posted with total LLM call count and estimated cost.
- [ ] The comment is short and fact-only (no verbose text).
- [ ] Cost accumulates across multiple agent sub-sessions for the same issue.
- [ ] Accumulator file is deleted after posting.
- [ ] System handles missing accumulator file gracefully (no exception).
- [ ] Thread-safe file writes for the accumulator.
