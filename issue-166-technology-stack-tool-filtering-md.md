# Architecture Plan – Issue #166: Filter Agent Tools Based on Configured Technology Stack

## Overview

This document defines the technical approach for adding a mandatory `Technology` field to `ConnectorEnvironment` and using it to filter the connector tools mounted per agent session in `SpecialistAgent.InitializeWorkspaceAsync()`. Missing or invalid `Technology` values are caught at startup by `EnvironmentValidationService`.

---

## Problem Statement

Currently, `SpecialistAgent.InitializeWorkspaceAsync()` unconditionally mounts all shell/runtime tools — `DotnetTool`, `PythonTool`, and (after issue #164) `ShellTool` — regardless of whether the environment's project uses that technology. This means:

- A `.NET`-only environment exposes `python` and `shell` (pyenv) tools to agents unnecessarily.
- A Python-only environment exposes `dotnet` to agents unnecessarily.
- The LLM may consider and attempt to use irrelevant tools, increasing noise and the potential for incorrect commands.

---

## Solution Summary

1. Add a `Technology` property (string, required) to `ConnectorEnvironment`.
2. Enforce its presence at startup in `EnvironmentValidationService`.
3. Apply technology-based conditional tool mounting in `SpecialistAgent.InitializeWorkspaceAsync()`.
4. Update `environments.json` with the `Technology` field for existing environments.
5. Update `configuration-environments.md` wiki page to document the new field.

---

## Allowed Technology Values

| Value | Description | Mounted Runtime Tools |
|---|---|---|
| `dotnet` | .NET projects only | `dotnet` only |
| `python` | Python projects only | `python` |
| `node` | Node.js projects only | `shell` (for `npm`/`npx`) |
| `mixed` | Multi-technology projects | `dotnet`, `python`, `shell` |

> **Note on `shell`**: The `ShellTool` (planned in issue #164) is a general-purpose command runner. For `dotnet` environments it should be suppressed. For `python` and `node` environments it may be included. For `mixed` it is always included.

### Runtime tool mounting matrix

| Technology | `dotnet` | `python` | `shell` |
|---|---|---|---|
| `dotnet` | ✅ | ❌ | ❌ |
| `python` | ❌ | ✅ | ✅ |
| `node` | ❌ | ❌ | ✅ |
| `mixed` | ✅ | ✅ | ✅ |

> Non-runtime connector tools (`git`, `read_file`, `write_file`, `list_dir`, `mkdir`, `search_regex`, `http_get`, issue tracker tools, and wiki tools) are **always mounted** regardless of `Technology`.

---

## Detailed Technical Design

### 1. `ConnectorEnvironment.cs` — Add `Technology` Property

Add a required `Technology` string property to `ConnectorEnvironment`:

```csharp
/// <summary>
/// The primary technology stack of the environment's projects.
/// Valid values: "dotnet", "python", "node", "mixed".
/// Required — used to filter which runtime tools are available to agents.
/// </summary>
public string Technology { get; set; } = string.Empty;
```

**File:** `Abo.Core/Core/Connectors/ConnectorEnvironment.cs`

---

### 2. `EnvironmentValidationService.cs` — Enforce `Technology` Field

In `EnvironmentValidationService.StartAsync()`, inside the `foreach (var env in environments)` loop, add a validation check after the existing `Dir` check:

```csharp
// Technology field check
var validTechnologies = new[] { "dotnet", "python", "node", "mixed" };
if (string.IsNullOrWhiteSpace(env.Technology))
{
    var err = $"Environment '{env.Name}': Missing required 'Technology' field. Valid values: dotnet, python, node, mixed.";
    _logger.LogError($"  [ERROR] {err}");
    _startupStatus.AddError(err);
}
else if (!validTechnologies.Contains(env.Technology, StringComparer.OrdinalIgnoreCase))
{
    var err = $"Environment '{env.Name}': Invalid 'Technology' value '{env.Technology}'. Valid values: dotnet, python, node, mixed.";
    _logger.LogError($"  [ERROR] {err}");
    _startupStatus.AddError(err);
}
else
{
    _logger.LogInformation($"  [OK] Technology: '{env.Technology}'.");
}
```

**Effect:** Environments with missing or invalid `Technology` values register a startup error via `StartupStatusService.AddError()`. This error is surfaced in the Mattermost startup greeting to the CEO. The `SpecialistAgent` itself guards against missing `Technology` gracefully (see below), so agent work on the affected environment is effectively blocked — the filtering will fall back to mounting all tools if `Technology` is empty/invalid, and a log warning is emitted.

**File:** `Abo.Pm/Services/EnvironmentValidationService.cs`

---

### 3. `SpecialistAgent.InitializeWorkspaceAsync()` — Technology-Based Tool Filtering

Replace the current unconditional runtime tool registrations:

```csharp
// BEFORE (unconditional):
_connectorTools.Add(new DotnetTool(_currentWorkspace));
_connectorTools.Add(new PythonTool(_currentWorkspace));
// (ShellTool from #164 would go here too)
```

With a technology-aware conditional block:

```csharp
// Determine technology-based tool set
var tech = targetEnv.Technology?.ToLowerInvariant() ?? string.Empty;

if (string.IsNullOrWhiteSpace(tech))
{
    // Fallback: mount all runtime tools; validation service already logged the error
    _connectorTools.Add(new DotnetTool(_currentWorkspace));
    _connectorTools.Add(new PythonTool(_currentWorkspace));
    // _connectorTools.Add(new ShellTool(_currentWorkspace));  // uncomment when #164 is merged
}
else
{
    bool includeDotnet = tech == "dotnet" || tech == "mixed";
    bool includePython = tech == "python" || tech == "mixed";
    bool includeShell  = tech == "python" || tech == "node" || tech == "mixed";

    if (includeDotnet) _connectorTools.Add(new DotnetTool(_currentWorkspace));
    if (includePython) _connectorTools.Add(new PythonTool(_currentWorkspace));
    // if (includeShell) _connectorTools.Add(new ShellTool(_currentWorkspace));  // uncomment when #164 is merged
}
```

**File:** `Abo.Pm/Agents/SpecialistAgent.cs`

> **Coordination note with #164:** The `ShellTool` lines are commented out pending the merge of issue #164's `ShellTool` implementation. The Developer implementing this issue should leave the `ShellTool` lines as comments with a TODO referencing #164, or coordinate a joint implementation if #164's sub-issues are already merged.

---

### 4. `environments.json` — Add `Technology` Field

Update the existing `abo` environment entry:

```json
[
    {
        "Name": "abo",
        "Type": "local",
        "Os": "win",
        "Technology": "dotnet",
        "Dir": "C:\\src\\agsoro\\abo",
        "IssueTracker": { ... },
        "Wiki": { ... }
    }
]
```

**File:** `Abo.Pm/Data/Environments/environments.json`

---

## Coordination Note: Issue #164

Issue #164 (Linux + multi-version python management) is currently in `work` state and touches:
- `ConnectorEnvironment.cs` — **no direct field changes** (only `Os` is used in #164)
- `environments.json` — adds a Linux example entry
- `SpecialistAgent.cs` — adds `ShellTool` registration

**Action required:** The Developer implementing issue #166 must check whether #164's `ShellTool` has already been merged to `main`. If it has, the `ShellTool` conditional lines should be uncommented and activated. If not, leave the `ShellTool` commented out with a TODO.

To check: look for `ShellTool.cs` in `Abo.Pm/Tools/Connector/`. If it exists and is registered in `SpecialistAgent.cs`, activate the shell lines in the filtering block.

---

## Files to Modify

| Action | File | Change |
|---|---|---|
| **Modify** | `Abo.Core/Core/Connectors/ConnectorEnvironment.cs` | Add `Technology` string property |
| **Modify** | `Abo.Pm/Services/EnvironmentValidationService.cs` | Add `Technology` presence + value validation |
| **Modify** | `Abo.Pm/Agents/SpecialistAgent.cs` | Replace unconditional tool mount with tech-based conditional |
| **Modify** | `Abo.Pm/Data/Environments/environments.json` | Add `"Technology": "dotnet"` to `abo` env |
| **Update** | `.github-wiki/configuration-environments.md` | Document `Technology` field |

---

## Sub-Issues

This improvement is broken into three focused sub-issues:

| Sub-issue | Scope | Size |
|---|---|---|
| #TBD (core model + validation) | `ConnectorEnvironment.cs` + `EnvironmentValidationService.cs` + `environments.json` | S |
| #TBD (agent filtering) | `SpecialistAgent.InitializeWorkspaceAsync()` technology-based tool mount | S |
| #TBD (wiki docs) | Update `configuration-environments.md` | S |

---

*See also: [Configuration – Environments](configuration-environments) | [Architecture – Connectors](architecture-connectors) | [Issue #164 Architecture Plan](issue-164-linux-support-multi-version-python)*
