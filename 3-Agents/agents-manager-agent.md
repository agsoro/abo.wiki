# ManagerAgent

The `ManagerAgent` is the Project Lead. It oversees running issues and delegates work to `SpecialistAgent` instances.

---

## Table of Contents

- [Properties](#properties)
- [Tools](#tools)
- [Workflow](#workflow)
- [delegate_task Internals](#delegate_task-internals)
- [Delegation Session Tracking](#delegation-session-tracking)
- [Related Documentation](#related-documentation)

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

### Session Hierarchy

When `delegate_task` is called, ManagerAgent creates a sub-session for the SpecialistAgent:

```
┌─────────────────┐     delegate_task      ┌──────────────────┐
│  ManagerAgent  │ ─────────────────────▶ │  SpecialistAgent  │
│  (parent)      │                        │  (sub-session)    │
└────────┬───────┘                        └────────┬─────────┘
         │                                          │
         │ SetCurrentIssue(sessionId, issueId)     │ SetCurrentIssue(subSessionId, issueId)
         ▼                                          ▼
┌─────────────────────────────────────────────────────────────────┐
│                        SessionService                            │
│  - _sessions: ConcurrentDictionary<sessionId, SessionInfo>       │
│  - _subSessions: ConcurrentDictionary<sessionId, SessionInfo>  │
└─────────────────────────────────────────────────────────────────┘
```

### Dashboard Features

1. **Issue Links**: Sessions display clickable links to their associated issues (`#ISSUE_ID: Issue Title`)
2. **Session Timeout**: Active sessions cutoff reduced to 30 minutes (aligns with frontend's 5-minute "live" filter)
3. **Activity Tracking**: Relative time shows recent agent activity (e.g., "5s ago", "2m ago")

### Session Lifecycle

| Phase | Session State | Dashboard Visibility |
|-------|--------------|---------------------|
| Action triggered | Session created with issue context | Shows in Live Agent Sessions with issue link |
| Manager delegates | ManagerAgent session active | Shows with issue link |
| Specialist running | Sub-session active (linked to same issue) | Shows in Live Agent Sessions |
| Work completes | Session becomes inactive | Disappears after ~5 minutes |

---

## Related Documentation

- [SpecialistAgent](agents-specialist-agent) — Role-based worker agent
- [Agents Overview](agents-overview) — AgentSupervisor, IAgent, agent selection
- [Roles Reference](roles-reference) — Per-role tool lists and system prompts
- [Workflows Overview](../7-Workflows/workflows-overview) — Workflow phases and transitions

---

*See also: [SpecialistAgent](./agents-specialist-agent) | [Workflows Overview](../7-Workflows/workflows-overview)*

---

| Property | Value |
|---|---|
| Last Updated | 2025-01-27 |
| Audience | Developers |
| Maintained By | Architecture Team |