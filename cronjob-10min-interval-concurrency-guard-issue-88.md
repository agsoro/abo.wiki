# Issue #88 — Cronjob: Start Every 10 Minutes with Concurrency Guard

## Overview

Change the `CronjobAutoStartService` timer from **once per full hour** to **every 10 minutes**, while adding a mandatory **concurrency guard** to prevent a new cycle from starting while the previous one is still running on the same environment.

Both changes must be delivered together in the same commit.

---

## Problem Statement

**Current behavior:**
- `TimeUntilNextFullHour()` calculates the delay to the next `:00` UTC boundary.
- The ManagerAgent is invoked at most once per hour.

**Requested behavior:**
- Fire every 10 minutes (aligned to the 10-minute grid: `:00`, `:10`, `:20`, ...).

**Critical safety constraint (from issue body):**
> "do not start a parallel development phase on a single environment, that would collide"

Without a guard, a 10-minute interval risks launching a new `RunCycleAsync` (and ManagerAgent) before the previous one has completed. This causes:
- Parallel agents operating in the same git workspace → conflicts and corrupted state
- Duplicate PRs / competing issue state changes

---

## Files Affected

| File | Change |
|---|---|
| `Abo.Pm/Services/CronjobAutoStartService.cs` | **Modified** — Replace `TimeUntilNextFullHour()` with 10-minute grid logic; add `SemaphoreSlim(1,1)` concurrency guard |

No other files need to change.

---

## Technical Design

### 1. Timer Change — Replace `TimeUntilNextFullHour()`

Replace the existing `TimeUntilNextFullHour()` helper with a new `TimeUntilNextTenMinuteMark()` that aligns to the 10-minute grid (`:00`, `:10`, `:20`, `:30`, `:40`, `:50`) in UTC.

```csharp
/// <summary>
/// Calculates the time span until the next 10-minute grid mark in UTC.
/// Grid marks: :00, :10, :20, :30, :40, :50
/// </summary>
private static TimeSpan TimeUntilNextTenMinuteMark()
{
    var now = DateTime.UtcNow;
    // Minutes remaining until the next multiple of 10
    var minutesUntilNext = 10 - (now.Minute % 10);
    var nextMark = now.Date
        .AddHours(now.Hour)
        .AddMinutes(now.Minute - (now.Minute % 10) + 10); // next 10-min mark
    return nextMark - now;
}
```

Update the `ExecuteAsync` log message from `"every full hour"` to `"every 10 minutes"` and the delay call from `TimeUntilNextFullHour()` to `TimeUntilNextTenMinuteMark()`.

### 2. Concurrency Guard — `SemaphoreSlim(1, 1)`

Add a **class-level** `SemaphoreSlim(1, 1)` instance field named `_cycleSemaphore`. Before each `RunCycleAsync` invocation in `ExecuteAsync`, attempt a non-blocking acquire (`Wait(0)` / `TryWait`). If the semaphore cannot be acquired (i.e., a cycle is still in progress), **skip** the current tick and log a warning. Release the semaphore in a `finally` block at the end of `RunCycleAsync`.

**Key design decisions:**
- Use `SemaphoreSlim(1, 1)` rather than a lock or boolean flag — it is async-safe and thread-safe out of the box.
- The guard is checked in `ExecuteAsync` (not inside `RunCycleAsync`) to avoid an unnecessary `scope` allocation.
- Use **non-blocking** try (`WaitAsync(TimeSpan.Zero)` or `Wait(0)`) so the outer loop never blocks; it simply skips the tick.
- The semaphore is released in a `finally` block inside `RunCycleAsync` (wrap the entire body) to guarantee release even on unhandled exceptions.

**Alternatively:** The semaphore can be acquired and released entirely within `ExecuteAsync` with the actual cycle execution awaited between acquire and release — this is slightly simpler and equally correct since the loop is single-threaded.

### Recommended pattern — acquire in `ExecuteAsync`, release in `finally`:

```csharp
// In ExecuteAsync: 
if (!await _cycleSemaphore.WaitAsync(TimeSpan.Zero, stoppingToken))
{
    _logger.LogWarning("CronjobAutoStartService: Previous cycle still running — skipping this tick.");
    continue; // or skip to next iteration
}
try
{
    await RunCycleAsync(stoppingToken);
}
finally
{
    _cycleSemaphore.Release();
}
```

This pattern keeps `RunCycleAsync` unchanged internally (its own internal try/catch for Mattermost and ManagerAgent remains).

### 3. Updated Log Messages

Update the start-up log message to reflect the new interval:

```csharp
_logger.LogInformation("CronjobAutoStartService started. Will trigger every 10 minutes (UTC, aligned to grid).");
```

And the per-tick delay log:

```csharp
_logger.LogInformation("CronjobAutoStartService: next trigger in {Delay:mm\\:ss}.", delay);
```

---

## Complete Implementation Sketch

Below is the full modified `CronjobAutoStartService.cs` showing only the structural changes. All existing `RunCycleAsync` and `GetAllIssuesAsync` logic remains unchanged.

```csharp
public class CronjobAutoStartService : BackgroundService
{
    private readonly IServiceProvider _serviceProvider;
    private readonly ILogger<CronjobAutoStartService> _logger;
    private readonly IConfiguration _configuration;

    // Concurrency guard: prevents parallel cycle execution
    private readonly SemaphoreSlim _cycleSemaphore = new SemaphoreSlim(1, 1);

    // ... constructor unchanged ...

    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        var enabled = _configuration.GetValue<bool?>("Config:CronjobEnabled");
        if (enabled != true)
        {
            _logger.LogInformation("CronjobAutoStartService is disabled (Config:CronjobEnabled is not true). Exiting.");
            return;
        }

        _logger.LogInformation("CronjobAutoStartService started. Will trigger every 10 minutes (UTC, aligned to grid).");

        while (!stoppingToken.IsCancellationRequested)
        {
            var delay = TimeUntilNextTenMinuteMark();
            _logger.LogInformation("CronjobAutoStartService: next trigger in {Delay:mm\\:ss}.", delay);

            try
            {
                await Task.Delay(delay, stoppingToken);
            }
            catch (OperationCanceledException)
            {
                break;
            }

            if (stoppingToken.IsCancellationRequested)
                break;

            // Concurrency guard: skip if previous cycle is still running
            if (!await _cycleSemaphore.WaitAsync(TimeSpan.Zero, stoppingToken))
            {
                _logger.LogWarning("CronjobAutoStartService: Previous cycle still running — skipping tick at {SkipTime:O}.", DateTime.UtcNow);
                continue;
            }

            try
            {
                await RunCycleAsync(stoppingToken);
            }
            finally
            {
                _cycleSemaphore.Release();
            }
        }

        _logger.LogInformation("CronjobAutoStartService stopped.");
    }

    /// <summary>
    /// Calculates the time span until the next 10-minute grid mark in UTC.
    /// Grid marks: :00, :10, :20, :30, :40, :50
    /// </summary>
    private static TimeSpan TimeUntilNextTenMinuteMark()
    {
        var now = DateTime.UtcNow;
        var minutesIntoCurrentBlock = now.Minute % 10;
        var nextMark = now.Date
            .AddHours(now.Hour)
            .AddMinutes(now.Minute - minutesIntoCurrentBlock + 10)
            .AddSeconds(-now.Second)          // align to second boundary
            .AddMilliseconds(-now.Millisecond); // align to millisecond boundary
        return nextMark - now;
    }

    // RunCycleAsync — NO CHANGES
    // GetAllIssuesAsync — NO CHANGES
}
```

> **Note on `WaitAsync` with `CancellationToken`:** If the app shuts down while waiting for the semaphore, `OperationCanceledException` will propagate; this is handled by the outer `stoppingToken.IsCancellationRequested` check and the `ExecuteAsync` loop already handles graceful shutdown. Alternatively, wrap the `WaitAsync` in a try/catch for `OperationCanceledException` inside the loop and `break`.

---

## What Does NOT Change

- `RunCycleAsync` method — all logic for Mattermost notification, issue fetching, and ManagerAgent invocation is preserved exactly.
- `GetAllIssuesAsync` method — unchanged.
- `Program.cs` registration (`builder.Services.AddHostedService<CronjobAutoStartService>()`) — unchanged.
- `subSessionId` format (`cronjob-{yyyyMMddHHmm}`) — already unique per 10-minute slot, no change needed.
- `initialMessage` to ManagerAgent — unchanged.
- Configuration key `Config:CronjobEnabled` — unchanged.

---

## Risk Assessment

| Risk | Mitigation |
|---|---|
| A ManagerAgent run exceeds 10 minutes | SemaphoreSlim guard skips the tick with a warning log — safe by design |
| App shutdown while cycle is running | `stoppingToken` propagated throughout; `finally` ensures semaphore release |
| Clock drift / DST | UTC-only; 10-minute modulo arithmetic is DST-immune |
| First trigger too soon after startup | Grid alignment means the first delay is 1–10 minutes; acceptable |

---

## Acceptance Criteria

1. `TimeUntilNextFullHour()` is replaced by `TimeUntilNextTenMinuteMark()`.
2. The service loop fires every 10 minutes aligned to the UTC grid (`:00`, `:10`, `:20`, ...).
3. A `SemaphoreSlim(1, 1)` guard prevents parallel `RunCycleAsync` executions.
4. If a cycle is still running at the next tick, a `LogWarning` is emitted and the tick is skipped.
5. All existing `RunCycleAsync` logic (Mattermost DM, ManagerAgent invocation, error handling) is preserved.
6. No other files are modified.
7. The project builds without errors (`dotnet build`).
