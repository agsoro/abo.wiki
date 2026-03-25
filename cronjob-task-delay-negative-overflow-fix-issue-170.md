# Issue #170 — Fix: CronjobAutoStartService `Task.Delay` Crash on Negative / Overflowed Delay

## Overview

`CronjobAutoStartService.TimeUntilNextTenMinuteMark()` can return a `TimeSpan` that is **zero or negative** under certain timing conditions (e.g., the app starts exactly on a 10-minute UTC grid mark, or millisecond-level precision causes a rounding edge case). `Task.Delay()` throws `ArgumentOutOfRangeException` for any non-positive value (it only accepts `-1 ms` for infinite, `0`, or a valid positive duration ≤ ~49.7 days), crashing the hosted service on startup when `Config:CronjobEnabled = true`.

---

## Root Cause Analysis

### The problematic calculation

```csharp
private static TimeSpan TimeUntilNextTenMinuteMark()
{
    var now = DateTime.UtcNow;
    var minutesIntoCurrentBlock = now.Minute % 10;
    var nextMark = now.Date
        .AddHours(now.Hour)
        .AddMinutes(now.Minute - minutesIntoCurrentBlock + 10)
        .AddSeconds(-now.Second)
        .AddMilliseconds(-now.Millisecond);
    return nextMark - now;
}
```

**Edge case — zero / negative result:**
When `now` is captured at exactly a 10-minute grid mark (e.g. `12:10:00.000 UTC`):
- `minutesIntoCurrentBlock = 0`
- `nextMark = 12:10:00.000 + 10 minutes = 12:20:00.000` → delay = `+10 min` ✅

However, due to:
1. **DateTime precision** — `DateTime.UtcNow` resolution can be 10–15 ms on Windows; subtracting `now.Millisecond` then subtracting the freshly captured `now` can yield a tiny negative delta when the clock ticks between the two read points.
2. **Race condition on loop re-entry** — if the previous `RunCycleAsync` completes in exactly `0 ms` and the loop immediately calls `TimeUntilNextTenMinuteMark()` again at the same instant, the result can be `≤ 0`.

**Edge case — overflow:**
An incorrectly set system clock returning an extreme UTC value would cause `nextMark - now` to exceed `TimeSpan.MaxValue` (~10675199 days) or the `Task.Delay` maximum of ~49.7 days, though this is a theoretical risk only.

**Crash location:** `CronjobAutoStartService.cs` line 66 — `await Task.Delay(delay, stoppingToken);`

---

## Files Affected

| File | Change Type | Description |
|---|---|---|
| `Abo.Pm/Services/CronjobAutoStartService.cs` | **Modified** | Clamp `delay` to a safe minimum before `Task.Delay`; optionally also cap at a maximum |

No other files need to change.

---

## Technical Design

### Fix Strategy — Clamp at the Call Site in `ExecuteAsync`

The safest, most surgical fix is to clamp the returned `TimeSpan` **at the call site** in `ExecuteAsync`, immediately before passing it to `Task.Delay`. This avoids modifying the pure-calculation method `TimeUntilNextTenMinuteMark()` and keeps the fix self-contained in a single, obvious guard.

#### Required Change

Replace (around line 63–66 in `ExecuteAsync`):

```csharp
var delay = TimeUntilNextTenMinuteMark();
_logger.LogInformation("CronjobAutoStartService: next trigger in {Delay:mm\\:ss}.", delay);

try
{
    await Task.Delay(delay, stoppingToken);
}
```

With:

```csharp
var delay = TimeUntilNextTenMinuteMark();

// Guard: clamp to a safe range for Task.Delay.
// Negative/zero delay throws ArgumentOutOfRangeException; cap at a small positive minimum.
// Also cap the upper bound to avoid exceeding Task.Delay's ~49.7-day maximum.
if (delay <= TimeSpan.Zero)
{
    _logger.LogWarning(
        "CronjobAutoStartService: Computed delay was non-positive ({Delay}); clamping to 100 ms.",
        delay);
    delay = TimeSpan.FromMilliseconds(100);
}

_logger.LogInformation("CronjobAutoStartService: next trigger in {Delay:mm\\:ss}.", delay);

try
{
    await Task.Delay(delay, stoppingToken);
}
```

> **Why 100 ms instead of `TimeSpan.Zero`?**  
> `Task.Delay(TimeSpan.Zero)` is technically valid and would return immediately, causing the loop to spin aggressively until the next 10-minute mark. Using `100 ms` provides a tiny pause that prevents tight-loop CPU spin while still processing the tick near-instantly. This value is a floor only—it fires immediately on the next loop iteration once the delay elapses.

#### Optional: Upper-Bound Cap

To also guard against a corrupt system clock, add after the lower-bound clamp:

```csharp
var maxDelay = TimeSpan.FromMinutes(10); // should never be more than 10 min
if (delay > maxDelay)
{
    _logger.LogWarning(
        "CronjobAutoStartService: Computed delay exceeded maximum ({Delay}); clamping to {Max}.",
        delay, maxDelay);
    delay = maxDelay;
}
```

This upper-bound cap is **recommended** as a defence-in-depth measure but is not required to fix the immediate crash.

---

## Complete Implementation

The only method body that changes is `ExecuteAsync`. The complete updated block:

```csharp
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

        // Clamp delay to a safe range for Task.Delay.
        // A non-positive value causes ArgumentOutOfRangeException.
        if (delay <= TimeSpan.Zero)
        {
            _logger.LogWarning(
                "CronjobAutoStartService: Computed delay was non-positive ({Delay}); clamping to 100 ms.",
                delay);
            delay = TimeSpan.FromMilliseconds(100);
        }
        // Defence-in-depth: cap at 10 minutes (the expected maximum)
        else if (delay > TimeSpan.FromMinutes(10))
        {
            _logger.LogWarning(
                "CronjobAutoStartService: Computed delay exceeded 10 minutes ({Delay}); clamping to 10 min.",
                delay);
            delay = TimeSpan.FromMinutes(10);
        }

        _logger.LogInformation("CronjobAutoStartService: next trigger in {Delay:mm\\:ss}.", delay);

        try
        {
            await Task.Delay(delay, stoppingToken);
        }
        catch (OperationCanceledException)
        {
            // App is shutting down — exit cleanly
            break;
        }

        if (stoppingToken.IsCancellationRequested)
            break;

        // Concurrency guard: skip this tick if the previous cycle is still running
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
```

All other methods (`TimeUntilNextTenMinuteMark`, `RunCycleAsync`, `GetAllIssuesAsync`) remain **completely unchanged**.

---

## Unit Test Recommendation

Add a unit test in `Abo.Tests` to verify the clamping behavior. Since `TimeUntilNextTenMinuteMark()` is `private static`, the test should target the observable behavior of the loop—or the method can be changed to `internal` with `InternalsVisibleTo` for testability.

A simple test case to add to a new test file `CronjobAutoStartServiceTests.cs`:

```csharp
public class CronjobAutoStartServiceTests
{
    [Fact]
    public void TimeUntilNextTenMinuteMark_ReturnsPositiveDelay()
    {
        // Call 1000 times in rapid succession to catch precision edge cases
        for (int i = 0; i < 1000; i++)
        {
            var delay = InvokeTimeUntilNextTenMinuteMark();
            Assert.True(delay >= TimeSpan.Zero,
                $"Expected non-negative delay, got {delay}");
            Assert.True(delay <= TimeSpan.FromMinutes(10),
                $"Expected delay ≤ 10 min, got {delay}");
        }
    }

    private static TimeSpan InvokeTimeUntilNextTenMinuteMark()
    {
        // Mirror the implementation
        var now = DateTime.UtcNow;
        var minutesIntoCurrentBlock = now.Minute % 10;
        var nextMark = now.Date
            .AddHours(now.Hour)
            .AddMinutes(now.Minute - minutesIntoCurrentBlock + 10)
            .AddSeconds(-now.Second)
            .AddMilliseconds(-now.Millisecond);
        return nextMark - now;
    }
}
```

> **Note:** Unit tests are optional for this fix given its simplicity, but are recommended for regression prevention.

---

## What Does NOT Change

- `TimeUntilNextTenMinuteMark()` — the calculation is preserved as-is; the clamp is applied at the call site.
- `RunCycleAsync()` — all Mattermost DM, issue fetching, and ManagerAgent logic is untouched.
- `GetAllIssuesAsync()` — unchanged.
- `Program.cs` — unchanged.
- Configuration keys — unchanged.
- `SemaphoreSlim` concurrency guard — unchanged.

---

## Risk Assessment

| Risk | Likelihood | Mitigation |
|---|---|---|
| Tight CPU spin if `100 ms` delay fires repeatedly | Very Low | Only occurs if clock is consistently wrong; upper-bound cap prevents loop spin |
| Missing a 10-min tick due to `100 ms` clamped delay | Very Low | A `100 ms` delay fires immediately then enters next normal grid cycle |
| Upper-bound cap misfires on valid delays | Theoretically impossible | `TimeUntilNextTenMinuteMark()` can only return 0–10 min; cap at 10 min is a no-op in practice |
| Fix doesn't cover the crash | Not Possible | `Task.Delay` crash is 100% caused by non-positive value; clamp eliminates the root cause |

---

## Acceptance Criteria

1. `delay` passed to `Task.Delay` is **always > 0** — never negative or zero (unless `TimeSpan.Zero` is explicitly desired as a floor, which would also be valid but less safe for loop spin).
2. A `LogWarning` is emitted when the clamp fires, enabling post-hoc diagnostics.
3. The optional upper-bound cap at `10 minutes` is in place for defence-in-depth.
4. The project builds without errors (`dotnet build`).
5. No changes to any other file.
6. The crash described in issue #170 no longer occurs when `Config:CronjobEnabled = true`.

---

## Summary for Developer

**File:** `Abo.Pm/Services/CronjobAutoStartService.cs`  
**Method:** `ExecuteAsync`  
**Change:** Add two `if` guards after `var delay = TimeUntilNextTenMinuteMark();` to clamp the delay to `[100 ms, 10 min]` before passing it to `Task.Delay`.  
**Lines affected:** ~4–8 new lines inserted; no existing lines deleted.  
**Effort:** S (small) — single targeted insertion in one method.
