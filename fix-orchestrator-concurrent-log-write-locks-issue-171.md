# Fix: Orchestrator Concurrent Log Write Locks — Issue #171

## Problem Summary

`LogTrafficAsync` and `LogConsumptionAsync` in `Abo.Core/Core/Orchestrator.cs` call `File.AppendAllTextAsync` on two shared log files (`llm_traffic.jsonl`, `llm_consumption.jsonl`) with **no concurrency synchronization**. When multiple agent sessions run concurrently, two or more tasks can open the same file simultaneously, producing:

```
System.IO.IOException: The process cannot access the file 'llm_traffic.jsonl' because it is being used by another process.
```

This causes silent data loss of LLM traffic and consumption log entries during concurrent sessions.

---

## Existing Pattern (to reuse)

`AccumulateIssueConsumptionAsync` (in the same class) already uses a `ConcurrentDictionary<string, SemaphoreSlim>` (`_issueFileLocks`) to serialize writes per-file:

```csharp
private static readonly ConcurrentDictionary<string, SemaphoreSlim> _issueFileLocks = new();

private async Task AccumulateIssueConsumptionAsync(string issueId, int calls, double cost)
{
    var lockObj = _issueFileLocks.GetOrAdd(issueId, _ => new SemaphoreSlim(1, 1));
    await lockObj.WaitAsync();
    try
    {
        // ... file I/O ...
    }
    finally
    {
        lockObj.Release();
    }
}
```

The same pattern must be applied to the two shared log files.

---

## Technical Solution

### 1. Add Two Static `SemaphoreSlim` Fields

In `Orchestrator.cs`, alongside the existing `_issueFileLocks` declaration, add:

```csharp
private static readonly SemaphoreSlim _trafficLogLock    = new SemaphoreSlim(1, 1);
private static readonly SemaphoreSlim _consumptionLogLock = new SemaphoreSlim(1, 1);
```

**Why `static`?**  
`_logPath` and `_consumptionLogPath` are instance fields, but they resolve to the same path for all `Orchestrator` instances (both use `AppContext.BaseDirectory`). A `static` lock ensures cross-instance mutual exclusion just like `_issueFileLocks`.

---

### 2. Update `LogTrafficAsync`

**Before:**
```csharp
private async Task LogTrafficAsync(string sessionId, string type, string content)
{
    try
    {
        var logEntry = new { ... };
        var line = JsonSerializer.Serialize(logEntry) + Environment.NewLine;
        await File.AppendAllTextAsync(_logPath, line);
    }
    catch (Exception ex)
    {
        _logger.LogError(ex, "Failed to write LLM traffic log.");
    }
}
```

**After:**
```csharp
private async Task LogTrafficAsync(string sessionId, string type, string content)
{
    try
    {
        var logEntry = new { ... };
        var line = JsonSerializer.Serialize(logEntry) + Environment.NewLine;

        await _trafficLogLock.WaitAsync();
        try
        {
            await File.AppendAllTextAsync(_logPath, line);
        }
        finally
        {
            _trafficLogLock.Release();
        }
    }
    catch (Exception ex)
    {
        _logger.LogError(ex, "Failed to write LLM traffic log.");
    }
}
```

---

### 3. Update `LogConsumptionAsync`

**Before:**
```csharp
private async Task LogConsumptionAsync(...)
{
    try
    {
        var logEntry = new { ... };
        var line = JsonSerializer.Serialize(logEntry) + Environment.NewLine;
        await File.AppendAllTextAsync(_consumptionLogPath, line);
    }
    catch (Exception ex)
    {
        _logger.LogError(ex, "Failed to write LLM consumption log.");
    }

    if (!string.IsNullOrWhiteSpace(issueId))
    {
        await AccumulateIssueConsumptionAsync(issueId, callCount, totalCost);
    }
}
```

**After:**
```csharp
private async Task LogConsumptionAsync(...)
{
    try
    {
        var logEntry = new { ... };
        var line = JsonSerializer.Serialize(logEntry) + Environment.NewLine;

        await _consumptionLogLock.WaitAsync();
        try
        {
            await File.AppendAllTextAsync(_consumptionLogPath, line);
        }
        finally
        {
            _consumptionLogLock.Release();
        }
    }
    catch (Exception ex)
    {
        _logger.LogError(ex, "Failed to write LLM consumption log.");
    }

    if (!string.IsNullOrWhiteSpace(issueId))
    {
        await AccumulateIssueConsumptionAsync(issueId, callCount, totalCost);
    }
}
```

---

## Scope

| File | Change |
|---|---|
| `Abo.Core/Core/Orchestrator.cs` | Add 2 static `SemaphoreSlim` fields; wrap `AppendAllTextAsync` in both `LogTrafficAsync` and `LogConsumptionAsync` with `WaitAsync`/`Release` guards |

No other files require changes.

---

## Design Notes

- The lock scope is kept **tight**: serialization of the `logEntry` and `line` string is done before acquiring the lock; only the actual file I/O is guarded.
- The outer `try/catch` in each method continues to swallow exceptions so that a logging failure never disrupts an agent loop.
- The inner `try/finally` guarantees the semaphore is always released, even if `AppendAllTextAsync` throws.
- No lock ordering issues: `_trafficLogLock` and `_consumptionLogLock` are never acquired together.

---

*Related: [AccumulateIssueConsumptionAsync pattern — Issue #79](issue-79-per-issue-consumption-tracking-and-status-comment)*
