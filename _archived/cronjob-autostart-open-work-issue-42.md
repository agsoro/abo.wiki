# Cronjob AutoStart Open Work (Issue #42)

Implement a `CronjobAutoStartService` — a new `IHostedService` — that fires on every full hour, notifies the CEO via Mattermost DM, and invokes the `ManagerAgent`.

## Goals
1. Runs every full hour with dynamic timer recalculation
2. Reports to CEO via Mattermost DM before starting
3. Invokes ManagerAgent to process open work
4. Configurable on/off via `Config:CronjobEnabled`

## File Locations
| Artifact | Path |
|---|---|
| New service | `Abo.Pm/Services/CronjobAutoStartService.cs` |
| Registration | `Abo.Pm/Program.cs` |
| Config flag | `Abo.Pm/appsettings.json` |

---

*This is archived documentation. The technical implementation details were moved to this wiki for historical reference.*
