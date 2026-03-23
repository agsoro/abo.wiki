# Technical Design: Cronjob AutoStart Open Work (Issue #42)

## Overview

Implement a `CronjobAutoStartService` — a new `IHostedService` (inheriting `BackgroundService`) — that fires on every full hour, notifies the CEO via Mattermost DM about the open work it intends to process, and then invokes the `ManagerAgent` to drive that work forward.

---

## Goals

1. **Runs every full hour** (e.g. 09:00, 10:00, …) — timer must be dynamically recalculated at each trigger to avoid drift.
2. **Reports to CEO** via Mattermost DM before starting, listing the open work found (mirroring the startup greeting format).
3. **Invokes ManagerAgent** to actually process/start work on actionable open issues.
4. **Configurable on/off** via `appsettings.json` flag `Config:CronjobEnabled`.

---

## File Locations

| Artifact | Path |
|---|---|
| New service | `Abo.Pm/Services/CronjobAutoStartService.cs` |
| Registration in DI | `Abo.Pm/Program.cs` |
| Config flag | `Abo.Pm/appsettings.json` |

---

## New File: `CronjobAutoStartService.cs`

### Namespace & Usings

```csharp
using Abo.Agents;
using Abo.Core;
using Abo.Core.Connectors;
using Abo.Integrations.GitHub;
using Abo.Integrations.Mattermost;
using Microsoft.Extensions.Hosting;
using Microsoft.Extensions.Logging;
using Microsoft.Extensions.Options;
using Microsoft.Extensions.DependencyInjection;
using System.Text.Json;
```

### Class Design

```csharp
namespace Abo.Services;

/// <summary>
/// Background service that triggers every full hour to:
///   1. Send a Mattermost DM to the CEO listing open work.
///   2. Invoke the ManagerAgent via the Orchestrator to start processing that work.
/// Can be disabled via Config:CronjobEnabled = false in appsettings.json.
/// </summary>
public class CronjobAutoStartService : BackgroundService
{
    private readonly IServiceProvider _serviceProvider;
    private readonly ILogger<CronjobAutoStartService> _logger;
    private readonly IConfiguration _configuration;

    public CronjobAutoStartService(
        IServiceProvider serviceProvider,
        ILogger<CronjobAutoStartService> logger,
        IConfiguration configuration)
    { ... }

    protected override async Task ExecuteAsync(CancellationToken stoppingToken) { ... }

    private TimeSpan TimeUntilNextFullHour()
    {
        var now = DateTime.UtcNow;
        var nextHour = now.Date.AddHours(now.Hour + 1);
        return nextHour - now;
    }

    private async Task RunCycleAsync(CancellationToken cancellationToken) { ... }
}
```

### ExecuteAsync Logic

```
1. Read Config:CronjobEnabled — if false/missing, log and return immediately.
2. Loop until cancellationToken cancelled:
   a. Compute delay = TimeUntilNextFullHour()
   b. await Task.Delay(delay, stoppingToken)   ← honours cancellation
   c. await RunCycleAsync(stoppingToken)
```

### RunCycleAsync Logic

```
1. Create a DI scope (IServiceScopeFactory / serviceProvider.CreateScope()).
2. Resolve: MattermostClient, MattermostOptions, IConfiguration, Orchestrator, ManagerAgent.
3. Fetch open issues using the same GetAllIssuesAsync pattern already in Program.cs
   (re-implemented inline or extracted to a shared helper — see "Shared Helper" note below).
4. Build a CEO notification message:
   - "⏰ Cronjob triggered at {UTC time}. Starting work on open issues:"
   - List issues grouped by project (same format as startup greeting)
   - If no open issues: "No open work found, skipping."
5. Send DM to CEO (mattermostClient.SendDirectMessageAsync(options.CeoUserName, message)).
6. If there ARE open issues:
   a. Build initialMessage = "Start working on open issues now."
   b. subSessionId = $"cronjob-{DateTime.UtcNow:yyyyMMddHHmm}"
   c. await orchestrator.RunAgentLoopAsync(managerAgent, initialMessage, subSessionId, "CronjobAutoStartService")
7. Log the run result.
8. Catch & log all exceptions — do NOT let them crash the loop.
```

---

## Changes to `Program.cs`

### Register the new service

After the existing `AddHostedService<EnvironmentValidationService>()` line, add:

```csharp
builder.Services.AddHostedService<CronjobAutoStartService>();
```

### (Optional) Extract `GetAllIssuesAsync` to a shared static helper

Currently `GetAllIssuesAsync` is a local function inside `Program.cs`. It is duplicated by `GetOpenWorkTool` and will need to be duplicated again in `CronjobAutoStartService` if kept local.

**Recommended**: Extract to a `static class IssueHelpers` in `Abo.Pm/Tools/` or `Abo.Core/` so all three consumers can call it without duplication.

If extraction is out of scope, the service may re-implement it inline (as done in other services like `ManagerAgent.HandleDelegateTaskAsync`).

---

## Changes to `appsettings.json`

Add the `CronjobEnabled` flag under `Config`:

```json
"Config": {
  ...
  "CronjobEnabled": true
}
```

---

## Key Design Decisions

| Decision | Rationale |
|---|---|
| `BackgroundService` (not `IHostedService`) | Cleaner `ExecuteAsync` pattern; loop + cancellation built in |
| Dynamic `TimeUntilNextFullHour()` recalculated each iteration | Prevents drift across DST changes, slow machines, etc. |
| `Task.Delay` with `stoppingToken` | Allows clean app shutdown mid-wait |
| New DI scope per cycle | `Orchestrator` and `ManagerAgent` are registered Transient; scope ensures clean lifetime |
| `subSessionId = "cronjob-{yyyyMMddHHmm}"` | Makes LLM traffic logs traceable per hourly run |
| Config flag `Config:CronjobEnabled` | CEO can disable automated runs without redeploying |
| Fire-and-don't-crash: all exceptions caught | Service must never die; if one cycle fails, the next full hour still triggers |

---

## ManagerAgent Invocation Details

The `ManagerAgent` is already registered as `Transient`. It requires:
- `IEnumerable<IAboTool>` (resolved from DI)
- `Orchestrator` (registered as typed `HttpClient` Transient)
- `IConfiguration`
- `ILogger<ManagerAgent>`
- `IXpectoLiveWikiClient`

The simplest invocation path is resolving `ManagerAgent` from the DI scope and calling `orchestrator.RunAgentLoopAsync(managerAgent, ...) `. This mirrors how the `Mattermost Listener` service and the `POST /api/interact` endpoint already invoke agents.

---

## Testing Considerations

- `CronjobEnabled: false` should result in immediate return and no Mattermost calls.
- `CronjobEnabled: true` with no open issues should send "no open work" DM but NOT invoke ManagerAgent.
- `CronjobEnabled: true` with open issues should send DM listing them, then invoke ManagerAgent.
- App restart should calculate the correct next full-hour without triggering immediately.

---

## Summary of Files Changed

1. **NEW** `Abo.Pm/Services/CronjobAutoStartService.cs`
2. **MODIFIED** `Abo.Pm/Program.cs` — `AddHostedService<CronjobAutoStartService>()`
3. **MODIFIED** `Abo.Pm/appsettings.json` — add `"CronjobEnabled": true`
