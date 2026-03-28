# Issue #88 — Cronjob: Start Every 10 Minutes with Concurrency Guard

Change the `CronjobAutoStartService` timer from once per hour to every 10 minutes with a mandatory concurrency guard.

## Files Affected
| File | Change |
|---|---|
| `Abo.Pm/Services/CronjobAutoStartService.cs` | Replace `TimeUntilNextFullHour()` with 10-minute grid logic; add `SemaphoreSlim(1,1)` concurrency guard |

## Technical Design

### Timer Change
Replace `TimeUntilNextFullHour()` with `TimeUntilNextTenMinuteMark()` aligned to UTC grid (`:00`, `:10`, `:20`, etc.).

### Concurrency Guard
Add `SemaphoreSlim(1, 1)` to prevent parallel `RunCycleAsync` executions.

---

*This is archived documentation. The technical implementation details were moved to this wiki for historical reference.*
