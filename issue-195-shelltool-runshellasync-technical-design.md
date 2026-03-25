# Issue #195 — ShellTool & RunShellAsync: Technical Design

**Parent:** Issue #164 (Linux support & multi-version Python management)  
**Type:** Feature | **Size:** M  
**Status:** Planned — ready for Developer implementation

---

## Overview

This feature adds a generic shell command execution capability to the agent toolchain, enabling agents to invoke arbitrary executables (such as `pyenv`, `bash`, `npm`) that are not covered by the existing `git`, `dotnet`, or `python` tools.

The implementation follows the established pattern of thin connector method → Tool class → registration in `SpecialistAgent`.

---

## Architecture

### Pattern Reference

The existing tool chain follows a consistent 3-layer pattern:

| Layer | Example |
|---|---|
| Interface method | `IWorkspaceConnector.RunGitAsync(string arguments)` |
| Implementation | `LocalWorkspaceConnector.RunGitAsync` → delegates to `RunProcessAsync` |
| Tool class | `GitTool` — wraps connector, exposes JSON schema, registered in `SpecialistAgent` |

`ShellTool` / `RunShellAsync` follow the exact same pattern, with the addition of a `command` parameter (since git/dotnet/python hardcode the executable, but shell is generic).

---

## Files to Create / Modify

| Action | File | Change Summary |
|---|---|---|
| **Modify** | `Abo.Core/Core/Connectors/IWorkspaceConnector.cs` | Add `RunShellAsync(string command, string arguments)` to interface |
| **Modify** | `Abo.Core/Core/Connectors/LocalWorkspaceConnector.cs` | Implement `RunShellAsync` — delegates to `RunProcessAsync(command, arguments)` |
| **Create** | `Abo.Pm/Tools/Connector/ShellTool.cs` | New tool class with `command` + `arguments` parameters |
| **Modify** | `Abo.Pm/Agents/SpecialistAgent.cs` | Register `ShellTool`, add `"shell"` to `connectorToolNames` array |
| **Modify** | `Abo.Core/Core/AvailableRoles.cs` | Add `"shell"` to `Role_Developer` and `Role_QA` `AllowedTools` |
| **Modify** | `Abo.Pm/Data/Roles/roles.json` | Add `"shell"` to `Role_Developer` and `Role_QA` `AllowedTools` |

---

## Detailed Implementation Spec

### 1. `IWorkspaceConnector.cs` — Add interface method

```csharp
/// <summary>
/// Runs a shell command (a named executable) in the workspace directory.
/// Use for pyenv commands, shell scripts, and other tools not covered by git/dotnet/python.
/// </summary>
/// <param name="command">The executable/command name (e.g., "pyenv", "bash", "npm").</param>
/// <param name="arguments">Arguments to pass to the command.</param>
Task<string> RunShellAsync(string command, string arguments);
```

Add after the existing `RunPythonAsync` declaration.

---

### 2. `LocalWorkspaceConnector.cs` — Implement method

Add after the existing `RunPythonAsync` method:

```csharp
public async Task<string> RunShellAsync(string command, string arguments)
{
    return await RunProcessAsync(command, arguments);
}
```

**Important:** This is a thin wrapper — it does NOT invoke a shell interpreter (`/bin/sh`, `cmd.exe`). It passes the command directly to `Process`, consistent with all other `Run*Async` methods. No shell injection risk is introduced beyond the existing tool surface.

---

### 3. `Abo.Pm/Tools/Connector/ShellTool.cs` — New file

```csharp
using System.Text.Json;
using Abo.Core.Connectors;

namespace Abo.Tools.Connector;

public class ShellTool : IAboTool
{
    private readonly IWorkspaceConnector _connector;

    public ShellTool(IWorkspaceConnector connector)
    {
        _connector = connector;
    }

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

    public async Task<string> ExecuteAsync(string argumentsJson)
    {
        try
        {
            var args = JsonSerializer.Deserialize<Dictionary<string, string>>(argumentsJson);
            if (args != null &&
                args.TryGetValue("command", out var cmd) &&
                args.TryGetValue("arguments", out var cmdArgs))
            {
                return await _connector.RunShellAsync(cmd, cmdArgs);
            }
            return "Error: 'command' and 'arguments' parameters are required.";
        }
        catch (Exception ex)
        {
            return $"Error parsing arguments: {ex.Message}";
        }
    }
}
```

**Note:** Both `command` and `arguments` are required per the schema. The pattern mirrors `GitTool`/`PythonTool` with the addition of `command`.

---

### 4. `SpecialistAgent.cs` — Two changes required

#### 4a. Register tool in `InitializeWorkspaceAsync`

In the `_connectorTools.Add(...)` block, add `ShellTool` after `PythonTool`:

```csharp
_connectorTools.Add(new PythonTool(_currentWorkspace));
_connectorTools.Add(new ShellTool(_currentWorkspace));  // ← ADD THIS
_connectorTools.Add(new SearchRegexTool(_currentWorkspace));
```

#### 4b. Add `"shell"` to `connectorToolNames` in `HandleToolCallAsync`

In the `connectorToolNames` array, add `"shell"`:

```csharp
var connectorToolNames = new[] { "read_file", "write_file", "delete_file", "list_dir", "mkdir",
    "git", "dotnet", "python", "shell",   // ← ADD "shell"
    "search_regex", "http_get", ... };
```

---

### 5. `AvailableRoles.cs` — Role access control

Add `"shell"` to `AllowedTools` for `Role_Developer` and `Role_QA` **only**.

```csharp
// Role_Developer AllowedTools — add "shell":
new List<string> { "read_file", "write_file", "delete_file", "list_dir", "mkdir",
    "git", "dotnet", "python", "shell",   // ← ADD "shell"
    "search_regex", "http_get", "get_issue", "add_issue_comment",
    "get_wiki_page", "update_wiki_page", "search_wiki" }

// Role_QA AllowedTools — add "shell":
new List<string> { "read_file", "list_dir", "git", "dotnet", "python", "shell",  // ← ADD "shell"
    "search_regex", "http_get", "get_issue", "add_issue_comment",
    "get_wiki_page", "create_wiki_page", "update_wiki_page", "search_wiki" }
```

**Do NOT add** `"shell"` to `Role_Architect`, `Role_Productmanager`, or `Role_Releaseengineer`.

---

### 6. `roles.json` — Mirror AvailableRoles.cs changes

Add `"shell"` to `AllowedTools` for both `Role_Developer` and `Role_QA` entries in `Abo.Pm/Data/Roles/roles.json`.

---

## Security Considerations

- `RunShellAsync` calls `RunProcessAsync` directly — no shell interpreter is invoked.
- `Process` does NOT expand shell metacharacters or environment variables unless a shell is explicitly specified.
- Security surface is identical to `RunGitAsync` / `RunDotnetAsync` / `RunPythonAsync`.
- Restricting `shell` to `Developer` and `QA` roles limits blast radius to the same roles that already have `git`, `dotnet`, and `python` access.

---

## Cross-Platform Compatibility

- `RunProcessAsync` uses `Process` with `UseShellExecute = false` — works identically on Windows and Linux.
- On Linux, `pyenv` is available as a PATH-accessible binary; `Process` will locate it via PATH.
- No platform-specific code is required in `RunShellAsync`.

---

## Acceptance Criteria (for Developer and QA)

- [ ] `IWorkspaceConnector` declares `Task<string> RunShellAsync(string command, string arguments)`
- [ ] `LocalWorkspaceConnector` implements `RunShellAsync` (delegates to `RunProcessAsync`)
- [ ] `Abo.Pm/Tools/Connector/ShellTool.cs` exists with correct `Name = "shell"` and dual `command`+`arguments` schema
- [ ] `ShellTool` is instantiated and added to `_connectorTools` in `SpecialistAgent.InitializeWorkspaceAsync`
- [ ] `"shell"` is present in `connectorToolNames` in `SpecialistAgent.HandleToolCallAsync`
- [ ] `"shell"` is in `AllowedTools` for `Role_Developer` and `Role_QA` in both `AvailableRoles.cs` and `roles.json`
- [ ] `"shell"` is **not** in `AllowedTools` for `Role_Architect`, `Role_Productmanager`, or `Role_Releaseengineer`
- [ ] Solution builds without errors (`dotnet build`)
- [ ] `shell("pyenv", "versions")` would invoke `pyenv versions` in the workspace directory
