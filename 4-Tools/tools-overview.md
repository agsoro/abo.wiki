# Tools Overview

Tools in ABO are local C# methods that act as plugins and can be triggered by the AI model via JSON-based tool calls.

---

## Table of Contents

- [IAboTool Pattern](#iabotool-pattern)
- [Security Model](#security-model)
- [Tool Categories](#tool-categories)
- [Tool Availability by Agent](#tool-availability-by-agent)

## IAboTool Pattern

Since ABO uses pure .NET without proprietary SDKs, tools are standard C# classes implementing the `IAboTool` interface.

```csharp
public interface IAboTool
{
    string Name { get; }
    string Description { get; }
    JsonElement ParameterSchema { get; }
    Task<string> ExecuteAsync(string argumentsJson);
}
```

Every tool:
- Has a unique `Name` (the tool identifier sent to the LLM).
- Has a `Description` (shown to the LLM for selection).
- Declares a `ParameterSchema` (JSON Schema, serialized into the `tools` array).
- Implements `ExecuteAsync` — called by the orchestrator with the LLM's arguments JSON.

---

## Security Model

The tool execution model ensures the AI has **no direct access** to databases or internal APIs:

### Execution Flow

1. The orchestrator serializes available tools into the standard JSON `tools` array format.
2. The LLM returns a tool call payload (JSON with `name` + `arguments`).
3. Parameters are safely deserialized using `System.Text.Json`.
4. The corresponding C# method is invoked locally.
5. The result is serialized and returned to the LLM as a tool result message.

---

## Tool Categories

| Category | Location | Description |
|---|---|---|
| **Global Tools** | `Abo.Pm/Tools/` | Available to `ManagerAgent` and the agent supervisor |
| **Connector Tools** | `Abo.Pm/Tools/Connector/` | Mounted for `SpecialistAgent` via `InitializeWorkspaceAsync()` |
| **Lifecycle Tools** | `SpecialistAgent` (inline) | `complete_task`, `postpone_task`, `request_ceo_help` |

---

## Tool Availability by Agent

| Agent | Tools |
|---|---|
| `ManagerAgent` | `list_issues`, `get_open_work`, `delegate_task` |
| `SpecialistAgent` | Lifecycle tools + Connector tools filtered by `AllowedTools` |

---

*See also: [Global Tools](./tools-general) | [PMO Tools](./tools-pmo) | [Connector Tools](./tools-connector) | [Roles Reference](../3-Agents/roles-reference) | [Agents Overview](../3-Agents/agents-overview)*

---

| Property | Value |
|---|---|
| Last Updated | 2025-01-27 |
| Audience | Developers |
| Maintained By | Architecture Team |
