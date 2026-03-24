# Issue #84 — Architecture Plan: Priority System & Planned Issues

## Overview

Issue #84 has already been triaged by the Product Manager. The triage step confirmed:
- The priority sort order is correctly implemented in `GetOpenWorkTool.cs` as: `open(0) > planned(1) > work(2) > check(3) > review(4)`
- All 9 open issues were evaluated and should be processed in priority order
- This `planned` step (Architect) requires: **analyze issues, plan technical solutions, document approaches, and advance each issue to `work`**

---

## Current Priority Order (from triage)

| Priority | Issue | Title |
|----------|-------|-------|
| 1 | #48 | workflow: finalized issue stays on status=check, should be status=done |
| 2 | #81 | try to save calls to github |
| 3 | #82 | role Role_Productmanager: add a tool to update the ticket title/content |
| 4 | #79 | add a short status comment upon completion of an issue |
| 5 | #59 | bug: llm-traffic always shows hourglass "loading data" |
| 6 | #66 | specialistagent: only summarize if cost > $0.8 per call |
| 7 | #83 | role Role_Architect: add a tool to create sub issues |
| 8 | #57 | documentation: move /Docs to wiki |
| 9 | #56 | documentation: clean /Docs and update with current structure |

---

## Technical Analysis Per Issue

### Issue #48 — Workflow: finalized issue stays on status=check, should be status=done

**Root Cause Analysis:**

In `SpecialistAgent.cs → HandleCompleteTaskAsync()`, when `check` step completes, the transition is:
```
"check" → "done"  (via WorkflowEngine.GetTransitions)
```

Looking at `WorkflowEngine.cs`, `check` has one transition:
```csharp
"check" => new List<WorkflowTransition>
{
    new WorkflowTransition { ConditionName = "Release steps finished", NextStepId = "done" }
}
```

And `done` step has `RequiredRole = ""`, so `reachedEndEvent = true`, which calls:
```csharp
await _currentIssueTracker.UpdateIssueAsync(_currentIssueId, state: "closed", ...)
```

The GitHub issue is closed, but **the GitHub Projects V2 board column is NOT updated to "done"** because `stepId` is not passed when `reachedEndEvent = true`:
```csharp
await _currentIssueTracker.UpdateIssueAsync(_currentIssueId, state: "closed", labels: ..., project: _currentIssue.Project);
// ← stepId not passed! The GitHub Project board column stays at "check"
```

**Fix:** Pass `stepId: "done"` (or `stepId: nextStepInfo.StepId`) when calling `UpdateIssueAsync` for end events too.

**File to change:** `Abo.Pm/Agents/SpecialistAgent.cs`
- Line ~352: add `stepId: nextStepInfo.StepId` to the end-event `UpdateIssueAsync` call

---

### Issue #81 — Try to save calls to GitHub (rate limiting)

**Root Cause Analysis:**

GitHub has a REST API rate limit of 5,000 req/hour per token. Two main areas generate excess calls:

1. **`EnrichIssuesWithProjectFieldsAsync`** in `GitHubIssueTrackerConnector.cs`:
   - Called on EVERY `ListIssuesAsync()` AND `GetIssueAsync()` call
   - Makes **2 GraphQL calls** each time (org + user fallback)
   - `EnsureProjectsCachedAsync()` has a static dict guard but `EnrichIssuesWithProjectFieldsAsync` itself makes a second fresh call every time (it has no cache)

2. **`EnsureProjectsCachedAsync`** does cache the project node IDs/statuses in static dicts, but `EnrichIssuesWithProjectFieldsAsync` fetches full item data every call.

**Solution:**

- Add a **time-based cache** (e.g., 5-minute TTL) for the enrichment query results, keyed by project title + a short-lived `DateTimeOffset` bucket
- Add a **per-issue enrichment cache** (`Dictionary<string, (IssueRecord data, DateTime expiry)>`) on the static level
- Alternatively, move the project enrichment from `ListIssuesAsync` to only when explicitly requested (lazy enrichment)
- For `GetIssueAsync`, cache the individual issue result with a short TTL (30–60 seconds)

**Files to change:**
- `Abo.Core/Integrations/GitHub/GitHubIssueTrackerConnector.cs`
  - Add static `_enrichmentCache: Dictionary<string, (List<(string issueId, string project, string stepId)> data, DateTime expiry)>`
  - Add TTL logic (5-minute expiry) in `EnrichIssuesWithProjectFieldsAsync`
  - Add static `_issueCache: Dictionary<string, (IssueRecord record, DateTime expiry)>` for `GetIssueAsync`

---

### Issue #82 — Role_Productmanager: add a tool to update the ticket title/content

**Analysis:**

Currently `Role_Productmanager` allowed tools are:
```
list_issues, get_issue, add_issue_comment, get_wiki_page, read_file, list_dir, search_wiki
```

No `update_issue` tool exists in the SpecialistAgent connector tools. The `IIssueTrackerConnector` has `UpdateIssueAsync`, but there is no corresponding `UpdateIssueTool` exposed to agents.

**Solution:**

Create a new `UpdateIssueTool` that wraps `IIssueTrackerConnector.UpdateIssueAsync()` and exposes only `title` and `body` fields (not project/stepId/state to avoid misuse by Product Manager).

Then add `update_issue` to `Role_Productmanager.AllowedTools` in `AvailableRoles.cs`.

**New file:** `Abo.Pm/Tools/Connector/UpdateIssueTool.cs`
- Tool name: `update_issue`
- Parameters: `issueId` (required), `title` (optional), `body` (optional)
- Delegates to `_connector.UpdateIssueAsync(issueId, title, body)`

**Files to change:**
- `Abo.Pm/Tools/Connector/UpdateIssueTool.cs` — **new file**
- `Abo.Core/Core/AvailableRoles.cs` — add `"update_issue"` to `Role_Productmanager.AllowedTools`
- `Abo.Pm/Agents/SpecialistAgent.cs` — register `UpdateIssueTool` in `_connectorTools` inside `InitializeWorkspaceAsync()` (alongside `CreateIssueTool`)

---

### Issue #79 — Add a short status comment upon completion of an issue

**Analysis:**

Currently `LogConsumptionAsync` in `Orchestrator.cs` writes to `llm_consumption.jsonl` (file on disk). There's no mechanism to surface this data as a GitHub issue comment.

The `HandleCompleteTaskAsync` in `SpecialistAgent.cs` is the single exit point for every completed issue. It already posts a `resultNotes` comment.

**Solution:**

- Add a per-issue in-memory cost accumulator accessible from the `SpecialistAgent` context
- The simplest approach: expose the current session cost/call data from the `SessionService` or pass it through `Orchestrator → ManagerAgent → SpecialistAgent`
- Alternative (lower complexity): Add a **per-issue cost tracking file** in a temp data directory, keyed by issueId, written to by `Orchestrator.LogConsumptionAsync`, and read by `HandleCompleteTaskAsync` to append a summary comment

**Recommended approach (minimal coupling):**
- In `Orchestrator.RunAgentLoopAsync`: write running totals to `Data/issue-cost/{issueId}.json` whenever a sub-specialist loop completes
- In `SpecialistAgent.HandleCompleteTaskAsync`: read `Data/issue-cost/{issueId}.json` if it exists, append a short summary line to the comment, then delete the file

Format of the auto-appended comment line:
```
---
📊 **Issue Cost Summary**: X LLM calls | ~$Y.YY total cost | Z input tokens | W output tokens
```

**Files to change:**
- `Abo.Core/Core/Orchestrator.cs` — write per-issue cost tracking to `Data/issue-cost/{issueId}.json` after sub-agent completion
- `Abo.Pm/Agents/SpecialistAgent.cs` — read and append cost summary in `HandleCompleteTaskAsync`

---

### Issue #59 — Bug: llm-traffic always shows hourglass "loading data"

**Analysis:**

The frontend `/api/llm-traffic` endpoint returns data correctly (tested through `Program.cs`). The issue is in the frontend UI code in `wwwroot`.

**Files to investigate:**
- `Abo.Pm/wwwroot/` — look for the LLM traffic UI component

**Expected fix area:**
- The component likely makes a `fetch('/api/llm-traffic')` call and has a loading state that never transitions to "loaded" due to a missing state update, unhandled promise, or a response parsing issue

**Files to change:**
- `Abo.Pm/wwwroot/` (JS/HTML frontend) — fix the loading state logic

---

### Issue #66 — SpecialistAgent: only summarize if cost > $0.8 per call

**Analysis:**

In `Orchestrator.RunAgentLoopAsync`, when `request.Messages.Count > 80`, the agent triggers `SummarizeMessagesAsync`. This runs regardless of cost.

The `aiResponse.Usage.Cost` is accumulated in `totalCost`. The check `request.Messages.Count > 80` is a message-count heuristic, not a cost gate.

**Solution:**

Add a secondary cost gate. The summarization should ONLY trigger when:
```
request.Messages.Count > 80 AND totalCost > 0.80 (dollars)
```

This prevents expensive summarization calls when the session is cheap enough.

**Files to change:**
- `Abo.Core/Core/Orchestrator.cs`
  - In the `request.Messages.Count > 80` block, add: `&& totalCost > 0.80`
  - Make the threshold configurable via `appsettings.json` as `Config:SummarizeCostThreshold` (default 0.80)

---

### Issue #83 — Role_Architect: add a tool to create sub-issues

**Analysis:**

Sub-issues need:
1. A new `CreateSubIssueTool` that creates a child issue linked to a parent
2. Sub-issue priority rules in `GetOpenWorkTool` and/or `WorkflowEngine`
3. Blocking logic: parent cannot be worked while child issues exist in the same or earlier step

**Solution Design:**

**New tool:** `CreateSubIssueTool`
- Parameters: `parentIssueId`, `title`, `body`, `type`
- Creates issue via `IIssueTrackerConnector.CreateIssueAsync` with:
  - Same `project` as parent
  - Label `parent: {parentIssueId}`
  - `stepId: "open"` (starts at triage)

**Blocking logic:**
- In `GetOpenWorkTool.cs`: if an issue has sub-issues with `StepId < parent.StepId` (earlier in workflow), mark it as "blocked" and skip it
- Add a `GetSubIssuesAsync(parentIssueId)` helper to check for open sub-issues

**Files to change/create:**
- `Abo.Pm/Tools/Connector/CreateSubIssueTool.cs` — **new file**
- `Abo.Core/Core/AvailableRoles.cs` — add `"create_sub_issue"` to `Role_Architect.AllowedTools`
- `Abo.Pm/Agents/SpecialistAgent.cs` — register `CreateSubIssueTool` in `_connectorTools`
- `Abo.Pm/Tools/GetOpenWorkTool.cs` — add blocking logic for parent issues with open sub-issues

---

### Issues #56 and #57 — Documentation: move and clean /Docs

**Analysis:**

These are pure documentation tasks. The Developer and QA roles handle these.

- **#57**: Move the existing `Abo.Pm/Docs/` directory content to the GitHub wiki
- **#56**: Clean and update the `/Docs` directory with the current system architecture

These are delegated as developer/documentation tasks with no core code changes required. They can proceed directly to `work` step.

---

## Implementation Order for Developer

Given the above analysis, the recommended implementation order for the `work` step:

1. **#48** — One-line fix in `SpecialistAgent.cs` (add `stepId` to end-event `UpdateIssueAsync`)
2. **#79** — Add per-issue cost tracking and append to completion comment
3. **#81** — Add caching layer to `GitHubIssueTrackerConnector`
4. **#82** — Add `UpdateIssueTool` and register it for `Role_Productmanager`
5. **#59** — Fix frontend loading state bug
6. **#66** — Add cost gate for summarization in `Orchestrator`
7. **#83** — Add `CreateSubIssueTool` + blocking logic in `GetOpenWorkTool`
8. **#57** — Move docs to wiki
9. **#56** — Clean and update docs

---

## Key Files Reference

| File | Purpose |
|------|---------|
| `Abo.Pm/Agents/SpecialistAgent.cs` | Agent lifecycle, workspace init, `complete_task` handler |
| `Abo.Core/Core/WorkflowEngine.cs` | Step definitions, transitions |
| `Abo.Core/Core/AvailableRoles.cs` | Role definitions and allowed tools |
| `Abo.Core/Core/Orchestrator.cs` | LLM loop, cost tracking, summarization |
| `Abo.Core/Integrations/GitHub/GitHubIssueTrackerConnector.cs` | GitHub API calls, project V2 sync |
| `Abo.Pm/Tools/GetOpenWorkTool.cs` | Work queue display and priority sorting |
| `Abo.Pm/Tools/Connector/` | All connector tools (CRUD for issues, wiki, files) |
| `Abo.Pm/wwwroot/` | Frontend UI |
