# Tools – Overview & Security Model

Tools in ABO are local C# methods that act as plugins and can be triggered by the AI model via JSON-based tool calls. They are located in the `/Tools` directory.

---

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

1. The orchestrator (or a specialized agent) serializes the available tools into the standard JSON `tools` array format.
2. The LLM returns a tool call payload (JSON with `name` + `arguments`).
3. Parameters are safely deserialized using `System.Text.Json`.
4. The corresponding C# method is invoked locally.
5. The result is serialized and returned to the LLM as a tool result message.

### Tool Availability by Agent

| Agent | Tools |
|---|---|
| `ManagerAgent` | `list_issues`, `get_open_work`, `delegate_task` |
| `SpecialistAgent` | Lifecycle tools (`complete_task`, `request_ceo_help`) + Connector tools filtered by `AllowedTools` |

### Role-Based Tool Filtering

For `SpecialistAgent`, the active role's `AllowedTools` list restricts which connector tools are actually available. See [Roles Reference](roles-reference).

---

## Tool Categories

| Category | Location | Description |
|---|---|---|
| **Global Tools** | `Abo.Pm/Tools/` | Available to `ManagerAgent` and the agent supervisor |
| **Connector Tools** | `Abo.Pm/Tools/Connector/` | Mounted for `SpecialistAgent` via `InitializeWorkspaceAsync()` |
| **Lifecycle Tools** | `SpecialistAgent` (inline) | `complete_task`, `request_ceo_help` — always available to `SpecialistAgent` |

---

*See also: [Global Tools](tools-general) | [PMO Tools](tools-pmo) | [Connector Tools](tools-connector) | [Roles Reference](roles-reference) | [Agents Overview](agents-overview)*
