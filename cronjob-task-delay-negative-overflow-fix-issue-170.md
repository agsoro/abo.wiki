# Issue #170 — Fix: CronjobAutoStartService `Task.Delay` Crash — Revised Spec (v2)

## Overview

`CronjobAutoStartService.TimeUntilNextTenMinuteMark()` contains a **broken date calculation** that produces a **negative `TimeSpan`** for most of each 10-minute block. The first fix attempt (clamping only) was rejected because clamping a structurally wrong calculation causes a busy-loop regression: the clamped 100 ms floor fires repeatedly, triggering hundreds of `RunCycleAsync()` calls (database queries, Mattermost DMs, ManagerAgent deployments) every second during the final portion of each 10-minute window.

This document supersedes the original spec and describes the **correct, complete fix**.

---

## Root Cause — Broken Calculation in `TimeUntilNextTenMinuteMark()`

### The broken code

```csharp
private static TimeSpan TimeUntilNextTenMinuteMark()
{
    var now = DateTime.UtcNow;
    var minutesIntoCurrentBlock = now.Minute % 10;
    var nextMark = now.Date
        .AddHours(now.Hour)
        .AddMinutes(now.Minute - minutesIntoCurrentBlock + 10)
        .AddSeconds(-now.Second)        // ← WRONG
        .AddMilliseconds(-now.Millisecond); // ← WRONG
    return nextMark - now;
}
```

### Why it is wrong

`now.Date` returns today's date with time set to **exactly `00:00:00.000`** — seconds and milliseconds are already zero.

By then calling `.AddSeconds(-now.Second)`, the code **subtracts** the current seconds from the already-zeroed baseline, pushing `nextMark` *backwards* in time.

### Concrete trace

| `now` | `minutesIntoCurrentBlock` | `nextMark` after `.AddSeconds(-now.Second)` | `delay = nextMark - now` |
|---|---|---|---|
| `12:09:45.500` | `9` | `12:10:00` − 45s − 500ms = **`12:09:14.500`** | **−31 s** ❌ |
| `12:10:30.000` | `0` | `12:20:00` − 30s = **`12:19:30.000`** | **−1 min 30 s from perspective of next cycle** ❌ |
| `12:10:01.000` | `0` | `12:20:00` − 1s = **`12:19:59.000`** | ~+9 min 58 s ✅ (works by coincidence for small seconds) |

The result is negative **any time `now.Second` is large enough** to push `nextMark` before `now`. Specifically, for `minutesIntoCurrentBlock == 9` (the last minute of every block), the calculation goes negative as soon as `now.Second > 0`.

### The busy-loop regression caused by the first fix

The first fix clamped negative delays to 100 ms. But since the calculation is structurally broken, the delay is *always* negative during the last `N` seconds of every 10-minute block. The loop therefore:

1. Wakes up every 100 ms.
2. Immediately calls `RunCycleAsync()`.
3. Triggers database queries, Mattermost DMs to the CEO, and ManagerAgent invocations **~10 times per second**.

This is worse than the original crash.

---

## Correct Fix

### Step 1 — Fix `TimeUntilNextTenMinuteMark()`

Remove the two erroneous lines. `now.Date` already zeros seconds and milliseconds, so subtracting them is incorrect.

**Before:**
```csharp
var nextMark = now.Date
    .AddHours(now.Hour)
    .AddMinutes(now.Minute - minutesIntoCurrentBlock + 10)
    .AddSeconds(-now.Second)
    .AddMilliseconds(-now.Millisecond);
```

**After:**
```csharp
var nextMark = now.Date
    .AddHours(now.Hour)
    .AddMinutes(now.Minute - minutesIntoCurrentBlock + 10);
```

This produces a `nextMark` that is always the **exact top of the next 10-minute UTC grid mark** with zero sub-minute precision — which is exactly what is needed.

### Why this produces the correct result

With the fix:

| `now` | `minutesIntoCurrentBlock` | `nextMark` | `delay = nextMark - now` |
|---|---|---|---|
| `12:09:45.500` | `9` | `12:10:00.000` | **+14.5 s** ✅ |
| `12:19:30.000` | `9` | `12:20:00.000` | **+30 s** ✅ |
| `12:10:00.000` | `0` | `12:20:00.000` | **+10 min exactly** ✅ |
| `12:10:00.001` | `0` | `12:20:00.000` | **+9 min 59.999 s** ✅ |

### Step 2 — Retain Clamping Guards as Defence-in-Depth

With the calculation fixed, the clamps in `ExecuteAsync` become true safety nets (not band-aids). They guard against:

- **Lower bound (100 ms):** Millisecond-level race between two `DateTime.UtcNow` calls at exact grid boundaries. Extremely rare, harmless.
- **Upper bound (10 min):** Corrupt system clock returning an absurdly large UTC timestamp. Theoretical only.

Keep both clamping guards exactly as the previous developer wrote them.

---

## Files Affected

| File | Change Type | Description |
|---|---|---|
| `Abo.Pm/Services/CronjobAutoStartService.cs` | **Modified** | Remove `.AddSeconds(-now.Second).AddMilliseconds(-now.Millisecond)` from `TimeUntilNextTenMinuteMark()` |

No other files need to change.

---

## Complete Corrected `TimeUntilNextTenMinuteMark()` Implementation

```csharp
/// <summary>
/// Calculates the time span until the next 10-minute grid mark (UTC).
/// Grid marks are :00, :10, :20, :30, :40, :50 of every hour.
/// </summary>
private static TimeSpan TimeUntilNextTenMinuteMark()
{
    var now = DateTime.UtcNow;
    var minutesIntoCurrentBlock = now.Minute % 10;
    // now.Date is already 00:00:00.000 — no need to subtract seconds or milliseconds.
    var nextMark = now.Date
        .AddHours(now.Hour)
        .AddMinutes(now.Minute - minutesIntoCurrentBlock + 10);
    return nextMark - now;
}
```

The `ExecuteAsync` clamping block **stays unchanged** from the previous fix:

```csharp
var delay = TimeUntilNextTenMinuteMark();

if (delay <= TimeSpan.Zero)
{
    _logger.LogWarning(
        "CronjobAutoStartService: Computed delay was non-positive ({Delay}); clamping to 100 ms.",
        delay);
    delay = TimeSpan.FromMilliseconds(100);
}
else if (delay > TimeSpan.FromMinutes(10))
{
    _logger.LogWarning(
        "CronjobAutoStartService: Computed delay exceeded 10 minutes ({Delay}); clamping to 10 min.",
        delay);
    delay = TimeSpan.FromMinutes(10);
}
```

---

## Developer Instructions

1. Open `Abo.Pm/Services/CronjobAutoStartService.cs`.
2. Locate `TimeUntilNextTenMinuteMark()` (near the bottom of the class, after `ExecuteAsync`).
3. In the `var nextMark = now.Date...` expression, **delete** the two lines:
   ```csharp
   .AddSeconds(-now.Second)
   .AddMilliseconds(-now.Millisecond)
   ```
4. Add the comment `// now.Date is already 00:00:00.000 — no need to subtract seconds or milliseconds.` above the `var nextMark =` line for clarity.
5. Verify the clamping block in `ExecuteAsync` is already present (it was added by the previous fix) — **do not change it**.
6. Run `dotnet build Abo.Pm/Abo.Pm.csproj` — expect **0 errors, 0 warnings**.
7. Effort: **XS** — 2 lines deleted, 1 comment added, nothing else changed.

---

## Risk Assessment

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| Calculation still produces negative result after fix | Negligible | Low | The clamping guard catches any remaining edge cases |
| Busy-loop regression (from first fix) | Eliminated | — | Root cause (wrong subtraction) is removed |
| Missing a 10-min tick | Very Low | Low | Clamping to 100 ms causes immediate re-loop into the next correct grid wait |
| Regression in other code | None | None | Only `TimeUntilNextTenMinuteMark()` is touched |

---

## Acceptance Criteria

1. `TimeUntilNextTenMinuteMark()` does **not** call `.AddSeconds(-now.Second)` or `.AddMilliseconds(-now.Millisecond)`.
2. For any valid `now`, `TimeUntilNextTenMinuteMark()` returns a value in `(0, 10 min]`.
3. The clamping block in `ExecuteAsync` is present and unchanged.
4. `dotnet build` succeeds with 0 errors.
5. No changes to any other file.
6. The crash described in issue #170 no longer occurs when `Config:CronjobEnabled = true`.
7. No busy-loop regression — `RunCycleAsync()` fires at most once per 10-minute window.

---

## Summary

| What | Detail |
|---|---|
| **File** | `Abo.Pm/Services/CronjobAutoStartService.cs` |
| **Method fixed** | `TimeUntilNextTenMinuteMark()` |
| **Change** | Delete `.AddSeconds(-now.Second)` and `.AddMilliseconds(-now.Millisecond)` |
| **Clamping (keep)** | Already present in `ExecuteAsync` from previous fix — retain as defence-in-depth |
| **Effort** | XS — 2 lines deleted |
| **Risk** | Minimal — isolated change in a pure calculation method |
