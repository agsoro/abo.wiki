# Agents Overview

ABO supports a specialized multi-agent architecture. A **Supervisor** coordinates specialized agents, each with defined roles, tools, and constraints.

---

## Table of Contents

- [AgentSupervisor](#agentsupervisor)
- [IAgent Interface](#iagent-interface)
- [Registered Agents](#registered-agents)
- [Roles](#roles)

## AgentSupervisor

The `AgentSupervisor` is the entry point for all user interactions. It uses the LLM to analyze the user's intent and selects the most appropriate registered agent based on each agent's `Name` and `Description`.

**Agent selection logic** (from system prompt):
1. If the user is greeting or asking something casual, select the simplest suitable agent.
2. If the user is asking to manage or delegate issue work, select `ManagerAgent`.
3. `SpecialistAgent` is never directly selectable — it is only instantiated by `ManagerAgent`.

---

## IAgent Interface

All agents implement `IAgent` (`Abo.Core.Agents.IAgent`):

| Property / Method | Description |
|---|---|
| `Name` | Agent identifier used by `AgentSupervisor` for selection |
| `Description` | Natural language description used by the LLM for selection |
| `RequiresCapableModel` | If `true`, uses `Config:CapableModelName` instead of `Config:ModelName` |
| `RequiresReviewModel` | If `true`, uses `Config:ReviewModelName` (for QA/validation tasks) |
| `SystemPrompt` | The agent's instructions, injected at the start of every loop |
| `GetToolDefinitions()` | Returns the list of tools available to this agent |
| `HandleToolCallAsync(toolCall)` | Handles a tool invocation from the LLM |

---

## Registered Agents

Only agents registered in `Program.cs` are available to the `AgentSupervisor`:

| Agent | Registered | Available to Supervisor |
|---|---|---|
| `ManagerAgent` | ✅ Yes (transient) | ✅ Yes |
| `SpecialistAgent` | ❌ No (dynamically instantiated) | ❌ No |

---

## Roles

Roles are defined in `Abo.Core/Core/AvailableRoles.cs` (authoritative source). Each role specifies:
- `RoleId` — used in `WorkflowEngine` step definitions
- `Title` — displayed to the AI as its persona
- `SystemPrompt` — the agent's persona and constraints
- `AllowedTools` — which connector tools this role may invoke

| RoleId | Title | Allowed Tools |
|---|---|---|
| `Role_Productmanager` | Product Manager | `list_issues`, `get_issue`, `add_issue_comment`, `update_issue`, `get_wiki_page`, `read_file`, `list_dir`, `search_wiki` |
| `Role_Architect` | Software Architect | `read_file`, `list_dir`, `search_regex`, `get_issue`, `add_issue_comment`, `get_wiki_page`, `create_wiki_page`, `update_wiki_page`, `search_wiki`, `create_sub_issue` |
| `Role_Developer` | Developer | `read_file`, `write_file`, `patch_file`, `delete_file`, `list_dir`, `mkdir`, `git`, `dotnet`, `python`, `search_regex`, `http_get`, `get_issue`, `add_issue_comment`, `get_wiki_page`, `update_wiki_page`, `search_wiki` |
| `Role_QA` | QA Engineer | `read_file`, `list_dir`, `git`, `dotnet`, `python`, `search_regex`, `http_get`, `get_issue`, `add_issue_comment`, `get_wiki_page`, `create_wiki_page`, `update_wiki_page`, `search_wiki` |
| `Role_Releaseengineer` | Release Engineer | `read_file`, `list_dir`, `git`, `get_issue`, `add_issue_comment` |

---

*See also: [ManagerAgent](./agents-manager-agent) | [SpecialistAgent](./agents-specialist-agent) | [Workflows](../7-Workflows/workflows-overview)*

---

| Property | Value |
|---|---|
| Last Updated | 2025-01-27 |
| Audience | Developers |
| Maintained By | Architecture Team |