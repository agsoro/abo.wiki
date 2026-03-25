# Architecture Plan – Issue #164: Linux Support & Multi-Version Python Management

## Overview

This document defines the technical approach for adding Linux support to ABO and introducing multi-version Python management via `pyenv` / `pyenv-win`. The work covers OS-aware Python executable resolution, a new `RunShellAsync` connector method for pyenv integration, updated configuration, and a Linux setup wiki guide.

---

## Problem Statement

1. **`RunPythonAsync()` hardcodes `python`** — on Debian/Ubuntu, the default executable is `python3`. Without this fix, all Python-based agent tools fail silently on Linux.
2. **No Python version management** — target repos may require specific Python versions (e.g., migrating from 2.7/3.6 to 3.11+). No mechanism exists for agents to install or switch Python versions.
3. **No Linux environment example** — `environments.json` only contains a Windows example, and there is no wiki documentation for running ABO on Linux.

---

## Scope

| Area | File | Change |
|---|---|---|
| Core connector | `Abo.Core/Core/Connectors/LocalWorkspaceConnector.cs` | OS-aware `RunPythonAsync()`, new `RunShellAsync()` |
| Interface | `Abo.Core/Core/Connectors/IWorkspaceConnector.cs` | Add `RunShellAsync()` to interface |
| Tool | `Abo.Pm/Tools/Connector/ShellTool.cs` (new file) | New `shell` connector tool wrapping `RunShellAsync()` |
| Config | `Abo.Pm/Data/Environments/environments.json` | Add Linux example entry (commented/documented) |
| Wiki | `.github-wiki/setup-linux.md` (new page) | Linux setup guide including `pyenv` |
| Wiki | `.github-wiki/tools-connector.md` | Document new `shell` tool |
| Wiki | `.github-wiki/configuration-environments.md` | Add Linux `Dir` example |

---

## Technical Design

### 1. OS-Aware Python Executable (`LocalWorkspaceConnector.cs`)

`RunPythonAsync()` must derive the executable name from the `ConnectorEnvironment.Os` field:

```csharp
public async Task<string> RunPythonAsync(string arguments)
{
    var executable = _environment.Os switch
    {
        "win" => "python",
        _ => "python3"   // "linux", "mac", and any future values
    };
    return await RunProcessAsync(executable, arguments);
}
```

**Rationale:**
- `"win"` maps to `python` (standard Windows convention and pyenv-win behavior).
- All other values (`"linux"`, `"mac"`, unknown) map to `python3` — the POSIX standard binary.
- Uses the existing `_environment.Os` field — no data model changes required.

---

### 2. `RunShellAsync()` — Pyenv & General Shell Command Support

To allow agents to call `pyenv install`, `pyenv local`, `pyenv versions`, etc., a new general-purpose shell command method must be added.

**`IWorkspaceConnector.cs`** — add:
```csharp
/// <summary>
/// Runs a shell command (bash on Linux/macOS, cmd on Windows) in the workspace directory.
/// Use for pyenv commands, shell scripts, and other non-standard executables.
/// </summary>
/// <param name="command">The executable/command name (e.g., "pyenv", "bash").</param>
/// <param name="arguments">Arguments to pass to the command.</param>
Task<string> RunShellAsync(string command, string arguments);
```

**`LocalWorkspaceConnector.cs`** — implementation delegates to the existing `RunProcessAsync`:
```csharp
public async Task<string> RunShellAsync(string command, string arguments)
{
    return await RunProcessAsync(command, arguments);
}
```

**Note:** `RunShellAsync` is a thin wrapper. It does NOT invoke a shell interpreter — it passes the command directly to `Process`. This is intentional: it avoids shell injection risks while still supporting named commands like `pyenv` that exist in PATH.

---

### 3. `ShellTool.cs` — New Connector Tool

A new `ShellTool` wraps `RunShellAsync()` to expose it to `Developer` and `QA` agents.

```csharp
// Abo.Pm/Tools/Connector/ShellTool.cs
public class ShellTool : IAboTool
{
    public string Name => "shell";
    public string Description => 
        "Runs a shell command (e.g., 'pyenv', 'bash', a custom script) in the project directory. " +
        "Provide the executable name as 'command' and any arguments as 'arguments'. " +
        "Use for pyenv version management, running scripts, or tools not covered by git/dotnet/python tools.";

    public object ParametersSchema => new
    {
        type = "object",
        properties = new
        {
            command = new { type = "string", description = "The command/executable to run (e.g., 'pyenv', 'bash', 'npm')." },
            arguments = new { type = "string", description = "Arguments to pass to the command (e.g., 'install 3.11.9', 'local 3.11.9', 'versions')." }
        },
        required = new[] { "command", "arguments" },
        additionalProperties = false
    };
}
```

**Tool registration:**
- Add `ShellTool` to the connector tools list in `SpecialistAgent.cs` (alongside `PythonTool`, `GitTool`, etc.).
- Add `"shell"` to `AllowedTools` for `Role_Developer` and `Role_QA` in `AvailableRoles.cs` and `Abo.Pm/Data/Roles/roles.json`.
- Do NOT add to `Role_Architect`, `Role_Productmanager`, or `Role_Releaseengineer`.

---

### 4. `environments.json` — Linux Example Entry

Add an example Linux environment entry showing correct `Os`, `Dir`, and path format. This is documentation-in-config — operators deploying on Linux will replace the values with their own paths.

```json
{
    "Name": "abo-linux",
    "Type": "local",
    "Os": "linux",
    "Dir": "/home/user/repos/abo",
    "IssueTracker": {
        "Type": "github",
        "Owner": "agsoro",
        "Repository": "abo",
        "ProjectTitles": {
            "planned": "planned",
            "requested": "requested",
            "release-current": "release 1.1",
            "release-next": "release 1.2"
        }
    },
    "Wiki": {
        "Type": "github",
        "RootPath": "agsoro/abo"
    }
}
```

**Important:** The actual `environments.json` file should only contain entries for active, configured environments. The Linux example entry should either be kept for reference and not activated (e.g., if a Linux deployment is not active yet) OR the operator updates `Dir` to the correct path.

---

### 5. Wiki — Linux Setup Guide (new page)

Create `.github-wiki/setup-linux.md` covering:
- Prerequisites (Ubuntu/Debian, .NET 9, git)
- Cloning the ABO repository
- `pyenv` installation (no sudo)
- Configuring `environments.json` for Linux
- Running ABO on Linux

See the wiki page created as part of this task for the full content.

---

## Pyenv Integration Design

`pyenv` and `pyenv-win` manage Python versions per-user without `sudo`:

| OS | Tool | Install Method |
|---|---|---|
| Linux/macOS | `pyenv` | `curl https://pyenv.run \| bash` |
| Windows | `pyenv-win` | `pip install pyenv-win --target $HOME/.pyenv` or via chocolatey/scoop |

Once installed, agents can use the new `shell` tool:

```
shell("pyenv", "install 3.11.9")     # Install a Python version
shell("pyenv", "local 3.11.9")       # Set version for current directory
shell("pyenv", "versions")            # List available/installed versions
shell("pyenv", "global 3.11.9")      # Set global default (use sparingly)
```

The `pyenv shims` directory (e.g., `~/.pyenv/shims`) must be in `PATH` for `python3` calls to be intercepted by pyenv. This is handled by the pyenv init instructions in the setup guide.

---

## Linux Cross-Platform Compatibility Assessment

ABO uses .NET 9 and the following APIs — all are cross-platform:

| API | Cross-platform? | Notes |
|---|---|---|
| `System.IO.File`, `Directory`, `Path` | ✅ Yes | POSIX paths work natively |
| `System.Diagnostics.Process` | ✅ Yes | Works on Linux; `CreateNoWindow` is a no-op on Linux |
| `HttpClient` | ✅ Yes | No OS differences |
| `Directory.CreateDirectory` | ✅ Yes | Handles POSIX paths |
| `Path.GetFullPath` / `Path.Combine` | ✅ Yes | Uses `/` separator on Linux |
| `startsWith(Path.GetFullPath(_environment.Dir))` | ✅ Yes | Path normalization works on Linux |

No significant cross-platform issues are anticipated beyond the `python` → `python3` executable name change.

---

## Files to Create / Modify

| Action | File |
|---|---|
| **Modify** | `Abo.Core/Core/Connectors/IWorkspaceConnector.cs` |
| **Modify** | `Abo.Core/Core/Connectors/LocalWorkspaceConnector.cs` |
| **Create** | `Abo.Pm/Tools/Connector/ShellTool.cs` |
| **Modify** | `Abo.Pm/Data/Environments/environments.json` |
| **Modify** | `Abo.Core/Core/AvailableRoles.cs` |
| **Modify** | `Abo.Pm/Data/Roles/roles.json` |
| **Modify** | `Abo.Pm/Agents/SpecialistAgent.cs` (tool registration) |
| **Create** | `.github-wiki/setup-linux.md` |
| **Update** | `.github-wiki/tools-connector.md` |
| **Update** | `.github-wiki/configuration-environments.md` |
| **Update** | `.github-wiki/architecture-connectors.md` |

---

## Sub-Issues

This feature is broken into focused sub-issues for the Developer:

1. **OS-aware Python executable** — modify `RunPythonAsync()` in `LocalWorkspaceConnector.cs`
2. **`RunShellAsync()` + `ShellTool`** — add interface method, implementation, and tool class; register tool and update roles
3. **`environments.json` Linux example** — add Linux entry
4. **Wiki: Linux setup guide** — create `setup-linux.md`
5. **Wiki: Update connector docs** — update `tools-connector.md`, `configuration-environments.md`, `architecture-connectors.md`

---

*See also: [Configuration – Environments](configuration-environments) | [Tools – Connector](tools-connector) | [Architecture – Connectors](architecture-connectors)*
