# Solution Plan: Issue #167 — SpecialistAgent Graceful Loop-Limit Handling with LLM-Driven Sub-Issue Decomposition

**Status:** Ready for Implementation  
**Issue:** [#167 – feature: SpecialistAgent: graceful loop-limit handling with LLM-driven sub-issue decomposition](https://github.com/agsoro/abo2/issues/167)  
**Author:** Software Architect  
**Date:** 2025-07-22  

---

## 1. Problem Statement

When `Orchestrator.RunAgentLoopAsync` exhausts `maxLoops = 200`, it silently returns `"Error: Max agent loops reached."` with no recovery mechanism. All partial work done during that session is lost; no context is preserved for the next agent session; no sub-issues are created for outstanding work.

**Goal:** When the agent is approaching its loop cap, give the LLM agency to:
1. **Commit** — call `complete_task` with partial-work `resultNotes` and advance the workflow normally.
2. **Postpone** — call a new `postpone_task` tool to post a context comment and exit *without* advancing the workflow step, allowing the next agent session to resume intelligently.
3. **Discard** — call `complete_task` with a special condition keyword (where the workflow supports it) or simply use `postpone_task` with a note that work was discarded.
4. **Decompose** — use the already-registered `create_sub_issue` tool to break remaining work into smaller, scoped sub-issues before committing or postponing.

---

## 2. Current Architecture (Relevant Excerpt)

```csharp
// Abo.Core/Core/Orchestrator.cs

int maxLoops = 200;
int currentLoop = 0;
// ...
while (currentLoop < maxLoops)
{
    currentLoop++;
    // ... LLM call, tool handling, sentinel detection ...
}
// Falls through here when maxLoops exhausted:
return "Error: Max agent loops reached.";
```

The sentinel `[COMPLETE_TASK_RESULT]:` is already detected in the tool loop, causing immediate loop termination when `complete_task` returns success. This is the model used for the new `postpone_task` sentinel.

---

## 3. Proposed Solution

### 3.1 High-Level Design

Three coordinated changes:

| # | Change | Location |
|---|---|---|
| 1 | **Loop-limit warning injection** — inject a synthetic `user` message at 90 % of `maxLoops` | `Orchestrator.cs` |
| 2 | **New `postpone_task` tool** — lifecycle tool that posts a comment, leaves issue state unchanged, and triggers loop termination | New file `Abo.Pm/Tools/PostponeTaskTool.cs` + wired into `SpecialistAgent` |
| 3 | **New `PostponeTaskResult` sentinel** — `AgentSentinels` constant so Orchestrator can detect and short-circuit the loop | `AgentSentinels.cs` + `Orchestrator.cs` |

### 3.2 Threshold Calculation

```
warningThreshold = (int)(maxLoops * 0.90)   // default: 180 of 200
```

The warning is injected **once** (guarded by a `bool loopLimitWarningInjected` flag) at the top of the loop iteration when `currentLoop >= warningThreshold`. It does not affect `maxLoops` or the loop counter; the LLM still has the remaining ~20 iterations to react.

### 3.3 The Injected Warning Message

The message is injected as a synthetic `"user"` role message appended to `request.Messages` (not saved to persistent `_sessionService` history — it is ephemeral scaffolding for this session only). It is NOT added to the history that would survive a summarisation event.

```
⚠️ LOOP LIMIT WARNING — You are at loop {currentLoop} of {maxLoops} (90% threshold reached).

You must now choose ONE of the following actions and execute it IMMEDIATELY:

**Option A — COMMIT (partial work done, worth keeping):**
Call `complete_task` with resultNotes describing what was accomplished. The workflow will advance normally.

**Option B — POSTPONE (work is incomplete but context must be preserved):**
1. Optionally call `create_sub_issue` for each remaining piece of work, to decompose it into smaller tasks.
2. Call `postpone_task` with:
   - `contextNotes`: A detailed summary of what was done, what sub-issues were created (IDs), and exactly what remains. The next agent session will use this to resume.

**Option C — DISCARD (nothing useful was accomplished):**
Call `postpone_task` with `contextNotes` explaining why the work is being discarded and what should happen next.

You MUST call one of these two tools (complete_task or postpone_task) before loop {maxLoops} is reached.
Do NOT continue normal work — choose your exit strategy NOW.
```

### 3.4 New `postpone_task` Tool

#### Tool Definition
```
Name:        postpone_task
Description: Suspends work on the current task without advancing the workflow. Posts a context comment
             on the issue and exits the agent session gracefully. Use when you are approaching the loop
             limit and cannot fully complete the task. The issue remains in its current workflow step
             so the next agent session can resume it.
Parameters:
  contextNotes (string, required): Detailed summary posted as an issue comment. Must include:
    - What work was completed.
    - What sub-issues were created (IDs and titles).
    - What work remains and what the next agent should do first.
```

#### Tool Behaviour (in `SpecialistAgent.HandlePostponeTaskAsync`)
1. Validate `contextNotes` is non-empty.
2. Post `contextNotes` as a comment on `_currentIssueId` via `_currentIssueTracker.AddIssueCommentAsync`.
3. **Do NOT** call `UpdateIssueAsync` — leave issue `stepId`, `state`, and labels completely unchanged.
4. Clear agent state (`_currentIssueId`, `_currentWorkspace`, etc.).
5. Return sentinel string: `[POSTPONE_TASK_RESULT]:{contextNotes}`.

#### Sentinel Detection in Orchestrator
```csharp
if (toolResult.StartsWith(AgentSentinels.PostponeTaskResult))
{
    var contextNotes = toolResult.Substring(AgentSentinels.PostponeTaskResult.Length);
    _logger.LogInformation($"[Session: {sessionId}] postpone_task sentinel detected. Terminating agent loop gracefully.");
    await LogConsumptionAsync(sessionId, currentModelName, totalCalls, totalInputTokens, totalOutputTokens, totalCost, issueId);
    return $"[POSTPONED] {contextNotes}";
}
```

The `[POSTPONED]` prefix in the return value allows callers (e.g. ManagerAgent, UI) to distinguish a postpone outcome from a normal completion.

---

## 4. Detailed Technical Changes

### 4.1 `Abo.Core/Core/AgentSentinels.cs`

Add the new sentinel constant:

```csharp
/// <summary>
/// Prefix returned by SpecialistAgent.postpone_task.
/// The Orchestrator detects this and immediately returns the contextNotes
/// to the caller without advancing the workflow step.
/// Format: [POSTPONE_TASK_RESULT]:{contextNotes}
/// </summary>
public const string PostponeTaskResult = "[POSTPONE_TASK_RESULT]:";
```

### 4.2 `Abo.Core/Core/Orchestrator.cs`

#### Change A — Loop-limit warning injection (inside `while (currentLoop < maxLoops)` at the top of the loop body, before the LLM call)

```csharp
// --- Loop-limit warning injection ---
int warningThreshold = (int)(maxLoops * 0.90); // 180 of 200

if (!loopLimitWarningInjected && currentLoop >= warningThreshold)
{
    loopLimitWarningInjected = true;
    _logger.LogWarning($"[Session: {sessionId}] [Loop {currentLoop}] Approaching loop limit ({maxLoops}). Injecting warning message.");

    var warningText =
        $"⚠️ LOOP LIMIT WARNING — You are at loop {currentLoop} of {maxLoops} (90% threshold reached).\n\n" +
        "You must now choose ONE of the following actions and execute it IMMEDIATELY:\n\n" +
        "**Option A — COMMIT (partial work done, worth keeping):**\n" +
        "Call `complete_task` with resultNotes describing what was accomplished. The workflow will advance normally.\n\n" +
        "**Option B — POSTPONE (work is incomplete but context must be preserved):**\n" +
        "1. Optionally call `create_sub_issue` for each remaining piece of work.\n" +
        "2. Call `postpone_task` with `contextNotes`: a detailed summary of what was done, what sub-issues were created (IDs), and what remains.\n\n" +
        "**Option C — DISCARD (nothing useful was accomplished):**\n" +
        "Call `postpone_task` with `contextNotes` explaining why the work is being discarded.\n\n" +
        $"You MUST call `complete_task` or `postpone_task` before loop {maxLoops} is reached.\n" +
        "Do NOT continue normal work — choose your exit strategy NOW.";

    var warningMessage = new ChatMessage { Role = "user", Content = warningText };
    request.Messages.Add(warningMessage);
    // Note: intentionally NOT added to _sessionService history (ephemeral scaffolding only)
}
```

Declare `bool loopLimitWarningInjected = false;` alongside the other loop-state variables (e.g. next to `bool terminateAfterSynthesis = false;`).

#### Change B — `PostponeTaskResult` sentinel detection (inside the foreach tool-call loop, immediately after `CompleteTaskResult` detection)

```csharp
if (toolResult.StartsWith(AgentSentinels.PostponeTaskResult))
{
    var contextNotes = toolResult.Substring(AgentSentinels.PostponeTaskResult.Length);
    _logger.LogInformation($"[Session: {sessionId}] postpone_task sentinel detected. Terminating agent loop gracefully.");
    await LogConsumptionAsync(sessionId, currentModelName, totalCalls, totalInputTokens, totalOutputTokens, totalCost, issueId);
    return $"[POSTPONED] {contextNotes}";
}
```

### 4.3 `Abo.Pm/Agents/SpecialistAgent.cs`

#### Change A — `HandleToolCallAsync`: Route to new handler
```csharp
if (name == "postpone_task") return await HandlePostponeTaskAsync(args);
```

#### Change B — `GetToolDefinitions()`: Add `postpone_task` tool definition

Insert after the `complete_task` definition:

```csharp
definitions.Add(new ToolDefinition
{
    Type = "function",
    Function = new FunctionDefinition
    {
        Name = "postpone_task",
        Description = "Suspends work on the current task without advancing the workflow. Posts a context comment on the issue and exits the agent session gracefully. Use when approaching the loop limit and the task cannot be fully completed. The issue remains in its current workflow step so the next agent session can resume.",
        Parameters = new
        {
            type = "object",
            properties = new
            {
                contextNotes = new
                {
                    type = "string",
                    description = "Detailed summary posted as an issue comment. Must include: what work was completed, what sub-issues were created (with IDs), and what work remains with guidance for the next agent."
                }
            },
            required = new[] { "contextNotes" }
        }
    }
});
```

#### Change C — New private method `HandlePostponeTaskAsync`

```csharp
private async Task<string> HandlePostponeTaskAsync(string argsJson)
{
    if (string.IsNullOrEmpty(_currentIssueId) || _currentIssueTracker == null || _currentIssue == null)
        return "Error: No checked-out issue to postpone.";

    try
    {
        var args = JsonSerializer.Deserialize<Dictionary<string, JsonElement>>(argsJson);
        if (args == null || !args.TryGetValue("contextNotes", out var contextNotesElement))
            return "Error: 'contextNotes' is required for postpone_task.";

        var contextNotes = contextNotesElement.GetString();
        if (string.IsNullOrWhiteSpace(contextNotes))
            return "Error: 'contextNotes' must not be empty.";

        // Post context comment on the issue — intentionally the ONLY tracker operation
        // (issue state/step/labels are left completely unchanged)
        var commentPrefix = "## ⏸️ Task Postponed — Context for Next Agent Session\n\n";
        await _currentIssueTracker.AddIssueCommentAsync(_currentIssueId, commentPrefix + contextNotes);

        // Clear agent state
        _currentIssueId = null;
        _currentWorkspace = null;
        _currentIssueTracker = null;
        _currentIssue = null;
        _connectorTools.Clear();

        // Return sentinel so Orchestrator can terminate the loop immediately
        return $"{AgentSentinels.PostponeTaskResult}{contextNotes}";
    }
    catch (Exception ex)
    {
        return $"Error postponing task: {ex.Message}";
    }
}
```

### 4.4 No Changes Required

| File | Reason |
|---|---|
| `Abo.Pm/Tools/Connector/CreateSubIssueTool.cs` | Already registered; no changes needed |
| `IAgent.cs` | Interface unchanged |
| `WorkflowEngine.cs` | No new workflow states needed |
| `ManagerAgent.cs` | Unaffected |

---

## 5. Affected Files Summary

| File | Change Type | Description |
|---|---|---|
| `Abo.Core/Core/AgentSentinels.cs` | **Add** | New `PostponeTaskResult` sentinel constant |
| `Abo.Core/Core/Orchestrator.cs` | **Modify** | Add `loopLimitWarningInjected` flag + warning injection block; add `PostponeTaskResult` sentinel detection |
| `Abo.Pm/Agents/SpecialistAgent.cs` | **Modify** | Add `postpone_task` tool definition, route in `HandleToolCallAsync`, add `HandlePostponeTaskAsync` method |

Total: **3 files modified**, **0 new files** (the `HandlePostponeTaskAsync` method lives in the existing `SpecialistAgent.cs`).

---

## 6. Data Flow

### Normal completion (unchanged)

```
Loop 1..179: Normal LLM iterations
Orchestrator → LLM → tool calls → sentinel [COMPLETE_TASK_RESULT]: → return resultNotes
```

### Graceful postpone (new path)

```
Loop 180:   Warning message injected into request.Messages
Loop 181+:  LLM sees warning, may call create_sub_issue (optional)
            LLM calls postpone_task { contextNotes: "..." }
            HandlePostponeTaskAsync → posts comment → returns [POSTPONE_TASK_RESULT]: sentinel
            Orchestrator detects sentinel → LogConsumption → return "[POSTPONED] ..."
            Issue state: UNCHANGED (stays at current stepId, open)
            Next agent session: reads context comment and resumes
```

### Max loops exhausted (unchanged fallback)

```
If LLM ignores the warning and does not call complete_task or postpone_task within 200 loops:
  → "Error: Max agent loops reached." (existing behaviour, no regression)
```

---

## 7. Edge Cases & Considerations

### 7.1 Warning injection during cost-based summarization
If a cost-based summarization fires at the same iteration as the warning injection, both can run in the same loop iteration without conflict. The warning message is appended to `request.Messages` **after** the (pre-LLM-call) summarization block, so the warning is always present in the context sent to the model.

### 7.2 Warning message persistence across summarization
The warning message is added to `request.Messages` but NOT to `_sessionService` history. If a message-count-based emergency summarization fires subsequently, the warning message could be consumed into the summary. This is acceptable — the LLM will have already seen and (ideally) acted on the warning message. If it hasn't acted by then, it will receive the final "Max agent loops reached" termination anyway.

### 7.3 `postpone_task` called without prior warning
The tool is available throughout the entire session (not only after the warning). An LLM may choose to call it proactively. This is intentional — it is a valid exit path at any time.

### 7.4 `postpone_task` called when `_currentIssue` is null (e.g., after a prior `complete_task`)
The guard check at the top of `HandlePostponeTaskAsync` returns an error string; the LLM receives the error and can handle it conversationally.

### 7.5 Orchestrator return value `[POSTPONED]` prefix
The `[POSTPONED]` prefix in the Orchestrator's return value allows downstream callers (e.g. the ManagerAgent's `RunSubAgentLoopAsync`, HTTP API, or Mattermost integration) to distinguish a postpone result from a normal `complete_task` result. Callers that don't need to distinguish (e.g., a simple chat UI) can display the string as-is — `[POSTPONED] …` is a meaningful human-readable indication.

### 7.6 Sub-issue creation before postpone
The LLM is instructed to optionally call `create_sub_issue` before `postpone_task`. `create_sub_issue` is already registered for SpecialistAgent and requires no changes. The LLM can call it multiple times (once per decomposed chunk), then call `postpone_task` once.

### 7.7 Multiple `postpone_task` calls
Like `complete_task`, `postpone_task` clears the agent state. A second call in the same loop would fail with `"Error: No checked-out issue to postpone."` and the Orchestrator would feed that back to the LLM for handling. This is acceptable.

### 7.8 Configurable threshold
`warningThreshold` is computed inline as `(int)(maxLoops * 0.90)`. It is not configurable via `appsettings.json` in this iteration. If configurability is needed later, it can be added as `Config:LoopLimitWarningThreshold` (integer, e.g. 180). This is deferred to keep the implementation minimal.

---

## 8. Success Criteria

| # | Criterion |
|---|---|
| 1 | At loop 180, the warning message is appended to `request.Messages` exactly once |
| 2 | The warning is NOT persisted to `_sessionService` history |
| 3 | `postpone_task` appears in `SpecialistAgent.GetToolDefinitions()` |
| 4 | Calling `postpone_task` posts a comment on the issue with the `## ⏸️ Task Postponed` prefix |
| 5 | After `postpone_task`, the issue `stepId`, `state`, and labels are unchanged |
| 6 | After `postpone_task`, the Orchestrator returns `[POSTPONED] <contextNotes>` immediately |
| 7 | After `complete_task`, behaviour is completely unchanged (no regression) |
| 8 | `create_sub_issue` remains available and functional (no regression) |
| 9 | If the LLM ignores the warning and hits loop 200, the existing `"Error: Max agent loops reached."` is returned |
| 10 | `AgentSentinels.PostponeTaskResult` is defined and used consistently |

---

## 9. Developer Checklist

```
Abo.Core/Core/AgentSentinels.cs
  └── Add: public const string PostponeTaskResult = "[POSTPONE_TASK_RESULT]:";

Abo.Core/Core/Orchestrator.cs
  └── RunAgentLoopAsync()
        → Add: bool loopLimitWarningInjected = false;  (alongside terminateAfterSynthesis)
        → Add: warning injection block at top of while-loop (before LLM call), guarded by flag
        → Add: PostponeTaskResult sentinel detection block (after CompleteTaskResult detection)

Abo.Pm/Agents/SpecialistAgent.cs
  └── GetToolDefinitions()
        → Add: postpone_task ToolDefinition (after complete_task definition)
  └── HandleToolCallAsync()
        → Add: if (name == "postpone_task") return await HandlePostponeTaskAsync(args);
  └── Add: private async Task<string> HandlePostponeTaskAsync(string argsJson)
```

**Estimated developer effort:** ~2 hours (clean, contained changes).

---

## 10. Wiki & Documentation Updates (Post-Implementation)

After implementation, the following wiki pages should be updated:

- **`agents-specialist-agent.md`** — Add `postpone_task` to Lifecycle Tools table.
- **`tools-overview.md`** or **`tools-connector.md`** — If `postpone_task` is documented as a PMO lifecycle tool.

---

*See also: [SpecialistAgent](agents-specialist-agent) | [Solution Plan #32 — complete_task terminates agent](solution-plan-32-complete-task-terminates-agent) | [Workflows Overview](workflows-overview)*
