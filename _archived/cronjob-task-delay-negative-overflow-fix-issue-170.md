# Issue #170 — Fix: CronjobAutoStartService Task.Delay Crash

Fix a broken date calculation in `TimeUntilNextTenMinuteMark()` that produced negative `TimeSpan` values.

## Root Cause
The code called `.AddSeconds(-now.Second)` on `now.Date`, which already has time set to `00:00:00.000`, causing the result to be pushed backwards in time.

## Correct Fix
Remove the erroneous `.AddSeconds(-now.Second)` and `.AddMilliseconds(-now.Millisecond)` calls from `TimeUntilNextTenMinuteMark()`.

## Files Affected
| File | Change |
|---|---|
| `Abo.Pm/Services/CronjobAutoStartService.cs` | Remove two lines from `TimeUntilNextTenMinuteMark()` |

---

*This is archived documentation. The technical implementation details were moved to this wiki for historical reference.*
