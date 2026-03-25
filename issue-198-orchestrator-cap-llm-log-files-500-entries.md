# Improvement: Orchestrator — Cap LLM Log Files to Last 500 Entries — Issue #198

## Problem Statement

`LogTrafficAsync` and `LogConsumptionAsync` in `Abo.Core/Core/Orchestrator.cs` currently append entries to `llm_traffic.jsonl` and `llm_consumption.jsonl` indefinitely. On long-running deployments this leads to unbounded disk growth.

Both log files must be capped to retain only the **last 500 entries** after each write.

---

## Affected File

**`Abo.Core/Core/Orchestrator.cs`**

### Relevant Methods

| Method | Log File |
|---|---|
| `LogTrafficAsync(string sessionId, string type, string content)` | `{BaseDir}/Data/llm_traffic.jsonl` |
| `LogConsumptionAsync(string sessionId, string model, int callCount, int inputTokens, int outputTokens, double totalCost, string? issueId)` | `{BaseDir}/Data/llm_consumption.jsonl` |

### Existing Lock Objects (already present — do NOT add new ones)

```csharp
private static readonly SemaphoreSlim _trafficLogLock     = new SemaphoreSlim(1, 1);
private static readonly SemaphoreSlim _consumptionLogLock = new SemaphoreSlim(1, 1);
```

Both locks were introduced in Issue #171. The file I/O in each method already runs inside `WaitAsync` / `Release` guards.

---

## Technical Design

### Cap Pattern

After appending the new line, still **inside the same lock block**, read all lines, filter blanks, trim to the last 500, and rewrite only if necessary. Define the constant once at class level (or as a local constant — developer's choice).

```csharp
const int MaxLogEntries = 500;

await File.AppendAllTextAsync(path, line);

var allLines = (await File.ReadAllLinesAsync(path))
    .Where(l => !string.IsNullOrWhiteSpace(l))
    .ToArray();

if (allLines.Length > MaxLogEntries)
{
    var trimmed = allLines.Skip(allLines.Length - MaxLogEntries);
    await File.WriteAllLinesAsync(path, trimmed);
}
```

This pattern must be applied **identically** to both log methods.

### Thread-Safety

The read-trim-rewrite block must occur **inside the existing `try` block that already holds the semaphore lock**. No additional locking is needed — the semaphore already serialises all access to each file.

### Why `File.WriteAllLinesAsync` (not `AppendAllText`)

`File.WriteAllLinesAsync` overwrites the file, automatically appending a trailing newline after each element. This is correct for a `.jsonl` file where each line is a complete JSON object.

---

## Required Code Changes

### `LogTrafficAsync` — updated lock body

**Before (current code):**
```csharp
await _trafficLogLock.WaitAsync();
try
{
    await File.AppendAllTextAsync(_logPath, line);
}
finally
{
    _trafficLogLock.Release();
}
```

**After:**
```csharp
await _trafficLogLock.WaitAsync();
try
{
    const int MaxLogEntries = 500;
    await File.AppendAllTextAsync(_logPath, line);
    var allLines = (await File.ReadAllLinesAsync(_logPath))
        .Where(l => !string.IsNullOrWhiteSpace(l))
        .ToArray();
    if (allLines.Length > MaxLogEntries)
    {
        var trimmed = allLines.Skip(allLines.Length - MaxLogEntries);
        await File.WriteAllLinesAsync(_logPath, trimmed);
    }
}
finally
{
    _trafficLogLock.Release();
}
```

---

### `LogConsumptionAsync` — updated lock body

**Before (current code):**
```csharp
await _consumptionLogLock.WaitAsync();
try
{
    await File.AppendAllTextAsync(_consumptionLogPath, line);
}
finally
{
    _consumptionLogLock.Release();
}
```

**After:**
```csharp
await _consumptionLogLock.WaitAsync();
try
{
    const int MaxLogEntries = 500;
    await File.AppendAllTextAsync(_consumptionLogPath, line);
    var allLines = (await File.ReadAllLinesAsync(_consumptionLogPath))
        .Where(l => !string.IsNullOrWhiteSpace(l))
        .ToArray();
    if (allLines.Length > MaxLogEntries)
    {
        var trimmed = allLines.Skip(allLines.Length - MaxLogEntries);
        await File.WriteAllLinesAsync(_consumptionLogPath, trimmed);
    }
}
finally
{
    _consumptionLogLock.Release();
}
```

---

## Scope

| File | Change |
|---|---|
| `Abo.Core/Core/Orchestrator.cs` | Extend the inner `try` block in `LogTrafficAsync` and `LogConsumptionAsync` to add a read-trim-rewrite step after each `AppendAllTextAsync` call |

No other files require changes.

---

## Design Notes

- **No new semaphore fields.** The existing `_trafficLogLock` and `_consumptionLogLock` (introduced in #171) already protect the file I/O. The trim logic runs inside the same guarded block.
- **Append-then-trim, not pre-trim.** Appending first guarantees the new entry is always written before any rewrite, avoiding data loss if the process crashes mid-trim.
- **Blank-line filter.** `.Where(l => !string.IsNullOrWhiteSpace(l))` guards against double-newlines or partial writes producing spurious empty lines that would inflate the count.
- **Rewrite only when needed.** The `if (allLines.Length > MaxLogEntries)` guard avoids the overhead of a full file rewrite on every single write when the log is below the cap.
- **Constant placement.** `MaxLogEntries` is declared as a `const int` local to each lock block. Alternatively it can be promoted to a `private const int MaxLogEntries = 500;` class-level field — either is acceptable.
- **Error handling.** The outer `try/catch` in each log method continues to swallow all exceptions so that a logging failure never disrupts an agent loop.

---

*Related: [Fix: Orchestrator Concurrent Log Write Locks — Issue #171](fix-orchestrator-concurrent-log-write-locks-issue-171)*
