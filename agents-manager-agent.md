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

### Session Tracking Architecture

The `SessionService` maintains session state including issue context for dashboard visibility:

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
│  ┌──────────────────────────────────────────────────────────┐   │
│  │ _sessions: ConcurrentDictionary<string, SessionInfo>      │   │
│  │   - sessionId: "dashboard-action-290-{timestamp}"        │   │
│  │   - currentIssueId: "290"                                │   │
│  │   - currentIssueTitle: "Improve dashboard feedback"       │   │
│  │                                                              │   │
│  │ _subSessions: ConcurrentDictionary<string, SessionInfo>    │   │
│  │   - sessionId: "sub-{guid}"                               │   │
│  │   - currentIssueId: "290"                                 │   │
│  │   - currentIssueTitle: "Improve dashboard feedback"        │   │
│  └──────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
```

### The Tracking Fix (Issue #347)

Previously, SpecialistAgent sub-sessions weren't linked to issues in the dashboard's Live Agent Sessions section. The fix was implemented in `Orchestrator.RunAgentLoopAsync`, which now calls `SessionService.SetCurrentIssue()` at the start of every agent loop run. This ensures that both ManagerAgent sessions and SpecialistAgent sub-sessions are properly linked to their parent issue, enabling accurate tracking across the delegation chain.

### Dashboard Visibility Improvement (Issue #352)

Two improvements to the Live Agent Sessions section:

1. **Session Timeout Reduction**: The backend cutoff for active sessions was reduced from 24 hours to 30 minutes. This aligns with the frontend's 5-minute "live" filter and ensures only genuinely active sessions are displayed.

2. **Issue Links**: Sessions now display clickable links to their associated issues. When a session has `currentIssueId` and `currentIssueTitle`, the Live Agent Sessions section shows:
   - A clickable badge: `#ISSUE_ID: Issue Title`
   - Clicking navigates to and highlights the issue row in the dashboard

### Session Lifecycle

| Phase | Session State | Dashboard Visibility |
|-------|--------------|---------------------|
| Action triggered | Session created with issue context | Shows in Live Agent Sessions with issue link |
| Manager delegates | ManagerAgent session active | Shows with issue link |
| Specialist running | Sub-session active (linked to same issue) | Shows in Live Agent Sessions |
| Work completes | Session becomes inactive | Disappears after ~5 minutes |
| Stale sessions | >30 minutes old | Not returned by `/api/sessions` |

### Dashboard Integration

The Live Agent Sessions section (`renderLiveAgentsSection()`) displays:

- **Session ID** — The unique identifier (e.g., `dashboard-action-290-1705318245000` or `sub-{guid}`)
- **Issue Link** — A clickable badge showing `#ISSUE_ID: Issue Title` when issue context is available
- **Message Count** — Number of messages exchanged in the session
- **Activity Time** — Relative time showing how recently the agent was active (e.g., "5s ago", "2m ago")

Sessions automatically disappear from the dashboard after approximately 5 minutes of inactivity.

### Technical Reference

The delegation session tracking is implemented across multiple components:

| File | Method | Purpose |
|------|--------|---------|
| `Orchestrator.cs` | `RunAgentLoopAsync` | Calls `SetCurrentIssue()` at start of every agent loop |
| `SessionService.cs` | `SetCurrentIssue(sessionId, issueId, issueTitle)` | Links session to issue context |
| `SessionService.cs` | `GetActiveSessions()` | Returns sessions with issue context (30-min cutoff) |
| `Program.cs` | `/api/interact` handler | Sets initial issue context when action triggered |
| `dashboard/index.html` | `renderLiveAgentsSection()` | Displays sessions with issue links |

---

## Related Documentation

- [SpecialistAgent](agents-specialist-agent) — Role-based worker agent
- [Agents Overview](agents-overview) — AgentSupervisor, IAgent, agent selection
- [Dashboard Agent Feedback](issue-290-complete-feature-summary-dashboard-agent-feedback) — Real-time action feedback
- [Specialist Delegation Tracking Fix](issue-347-dashboard-specialist-delegation-tracking-md) — Bug fix details
- [Stale Sessions Fix & Issue Links](issue-352-fix-stale-live-sessions-add-issue-links) — Session timeout improvements
- [Workflows Overview](workflows-overview) — Workflow phases and transitions
