# ManagerAgent

The `ManagerAgent` is the Project Lead. It oversees running issues and delegates work to `SpecialistAgent` instances.

---

## Properties

| Property | Value |
|---|---|
| **Class** | `Abo.Agents.ManagerAgent` |
| **Description** | "The Project Lead / Manager. Identifies open tasks from active projects and delegates them to specialized agents who do the actual work." |
| **RequiresCapableModel** | `false` — uses `Config:ModelName` |
| **RequiresReviewModel** | `false` |
| **Registered in DI** | Yes (transient) |
| **Available to AgentSupervisor** | Yes |

---

## Tools

The `ManagerAgent` has exactly **3 tools**:

| Tool | Description |
|---|---|
| `list_issues` | Lists all active issues with status and current step. |
| `get_open_work` | Returns structured, prioritized open work items across all issues. |
| `delegate_task` | Delegates work to a `SpecialistAgent` and terminates the manager loop. |

> There is no `get_roles` or `get_system_time` tool. Role resolution is handled internally by the `WorkflowEngine`.

---

## Workflow

1. Use `get_open_work` to identify issues with actionable work.
2. Call `delegate_task` with `issueId` to hand off to a `SpecialistAgent`.
3. The `delegate_task` tool synchronously executes the specialist and returns `[TERMINATE_MANAGER_LOOP]` — ending the manager's loop.

### Priority Rule
Process all `open` (triage) issues first. When none remain, pick the in-progress issue closest to completion: prefer `review` > `check` > `work` > `planned`. The `get_open_work` tool returns issues sorted by priority.

---

## `delegate_task` Internals

When `delegate_task` is called:
1. The issue is fetched from the configured issue tracker(s) via `environments.json`.
2. The current workflow step is resolved via `WorkflowEngine.ResolveStepIdFallback`.
3. The required role is determined via `WorkflowEngine.GetStepInfo`.
4. The role definition (title, systemPrompt, allowedTools) is loaded from `AvailableRoles.AllRoles`.
5. A `SpecialistAgent` is instantiated with the role.
6. `SpecialistAgent.InitializeWorkspaceAsync()` is called — this mounts all connector tools.
7. `Orchestrator.RunAgentLoopAsync(specialist, ...)` executes the specialist's loop.
8. After completion, `[TERMINATE_MANAGER_LOOP]` is returned, ending the manager loop.

---

## Delegation Session Tracking

### How Delegation Creates Sub-Sessions

When `delegate_task` is called, ManagerAgent creates a sub-session for the SpecialistAgent. Sub-sessions follow the naming format `sub-{guid}` and run the SpecialistAgent independently within the parent session's context. This allows the system to track delegation chains and maintain a clear audit trail of which agent performed which work.

### The Tracking Fix

Previously, SpecialistAgent sub-sessions weren't linked to issues in the dashboard's Live Agent Sessions section. The fix was implemented in `Orchestrator.RunAgentLoopAsync`, which now calls `SessionService.SetCurrentIssue()` at the start of every agent loop run. This ensures that both ManagerAgent sessions and SpecialistAgent sub-sessions are properly linked to their parent issue, enabling accurate tracking across the delegation chain.

### Dashboard Visibility Improvement

The Live Agent Sessions section now properly shows:
- Active sessions linked to their issue ID and title
- Both ManagerAgent and SpecialistAgent session types
- Sessions automatically disappear after approximately 5 minutes of inactivity

This gives administrators a clear view of which agents are active on which issues at any given time.

### Technical Reference

The fix is implemented in `Abo.Core/Core/Orchestrator.cs` within the `RunAgentLoopAsync` method. The key addition is the `SessionService.SetCurrentIssue()` call that runs at the beginning of each agent loop iteration.

---

*See also: [SpecialistAgent](agents-specialist-agent) | [Agents Overview](agents-overview) | [Workflows](workflows-overview)*
