# Solution Plan: Issue #32 — `complete_task` Should End the Agent

**Status:** Ready for Implementation  
**Issue:** [#32 – specialistagent: complete_task should end the agent](https://github.com/agsoro/abo2/issues/32)  
**Author:** Software Architect  
**Date:** 2025-07-11  

---

## 1. Problem Statement

When a `SpecialistAgent` calls `complete_task`, the intent is unambiguous: the agent has finished its work. However, the current implementation has two problems:

1. **Extra LLM round-trip**: After `complete_task` returns its success string to the Orchestrator, the loop sets `terminateAfterSynthesis = true` but still sends the tool result back to the model for one more completion cycle ("synthesis"). This wastes tokens, adds latency, and introduces an unnecessary model-generated paraphrase between the user and the actual result.

2. **resultNotes are not shown to the user**: The `resultNotes` are stored as a GitHub issue comment (correct) but the string surfaced to the chat/UI is the model's synthesis of the success message — not the rich, human-readable `resultNotes` the agent carefully composed. The user sees something like *"I have successfully completed the task and advanced it to the next step"* instead of the actual summary of work done.

The issue explicitly states:
> *"show the resultNotes out of complete_task to the user/chat, there is no need for an additional roundtrip — keep the wording/agent instructions"*

---

## 2. Current Architecture

```
SpecialistAgent.HandleCompleteTaskAsync()
  → updates issue tracker (comment + state)
  → returns: "Success. Task completed for issue '32'. Advanced to next step: 'done'."

Orchestrator.RunAgentLoopAsync()
  → receives tool result string above
  → sets terminateAfterSynthesis = true
  → appends tool result to message history
  → sends ANOTHER request to the LLM (synthesis round-trip)
  → LLM generates a paraphrase of the success message
  → returns that paraphrase to the user
```

**Result shown to user:** LLM-generated synthesis (e.g. "The task has been completed successfully.")  
**resultNotes:** stored in GitHub, **never shown to user**

---

## 3. Proposed Solution

### 3.1 Design Principle

Introduce a **sentinel return value** from `HandleCompleteTaskAsync` that encodes the `resultNotes` payload and signals the Orchestrator to **immediately terminate** the agent loop — skipping the synthesis round-trip — and return `resultNotes` directly to the caller.

### 3.2 Sentinel Convention

Define a well-known prefix constant:

```csharp
public const string CompleteTaskSentinel = "[COMPLETE_TASK_RESULT]:";
```

`HandleCompleteTaskAsync` will return:

```
[COMPLETE_TASK_RESULT]:<resultNotes content here>
```

The Orchestrator detects this prefix, strips it, and immediately exits the agent loop with the `resultNotes` as the final output — **no additional LLM call**.

### 3.3 Why a Sentinel (not a structured exception or a flag)?

- The `IAgent.HandleToolCallAsync` interface returns `Task<string>` — adding a flag or exception would require interface changes that cascade across all agents.
- A sentinel prefix is a zero-interface-change, backward-compatible approach: unknown agents that don't return this prefix are unaffected.
- It is consistent with the existing pattern already used for `[TERMINATE_MANAGER_LOOP]` in `ManagerAgent.HandleDelegateTaskAsync`.

---

## 4. Affected Components

| Component | File | Change Required |
|---|---|---|
| `SpecialistAgent` | `Abo.Pm/Agents/SpecialistAgent.cs` | Return sentinel + resultNotes from `HandleCompleteTaskAsync` |
| `Orchestrator` | `Abo.Core/Core/Orchestrator.cs` | Detect sentinel, skip synthesis, return resultNotes immediately |
| `IAgent` / Contracts | `Abo.Core/Agents/IAgent.cs` | **No change** |
| `ManagerAgent` | `Abo.Pm/Agents/ManagerAgent.cs` | **No change** |
| System prompt / wording | `SpecialistAgent.SystemPrompt` | **No change** (issue requirement) |
| Tool definition description | `GetToolDefinitions()` | **No change** (issue requirement) |

---

## 5. Detailed Technical Changes

### 5.1 `SpecialistAgent.HandleCompleteTaskAsync` — `Abo.Pm/Agents/SpecialistAgent.cs`

**Current (success path):**
```csharp
if (reachedEndEvent)
    return $"Success. Task completed for issue '{oldProj}'. The issue has reached an end state and is now fully completed.";

return $"Success. Task completed for issue '{oldProj}'. Advanced to next step: '{nextStepInfo?.StepId}'.";
```

**Proposed:**
```csharp
// Return sentinel so Orchestrator can bypass synthesis and surface resultNotes directly
string completionSummary = reachedEndEvent
    ? $"Task completed. Issue '{oldProj}' has reached an end state.\n\n{resultNotes}"
    : $"Task completed. Issue '{oldProj}' advanced to next step: '{nextStepInfo?.StepId}'.\n\n{resultNotes}";

return $"[COMPLETE_TASK_RESULT]:{completionSummary}";
```

The `resultNotes` are prepended with a brief status line for context, then the full notes follow. This gives the user the richest possible output.

**Error paths remain unchanged** — they return plain error strings (no sentinel), so the LLM can handle error synthesis naturally.

### 5.2 `Orchestrator.RunAgentLoopAsync` — `Abo.Core/Core/Orchestrator.cs`

**Current (inside the tool-call loop):**
```csharp
if ((agent.Name == "SpecialistAgent" && toolCall.Function.Name == "complete_task") ||
    (agent.Name == "ManagerAgent" && toolCall.Function.Name == "delegate_task"))
{
    terminateAfterSynthesis = true;
}
```

**Proposed — add sentinel check immediately after tool execution:**
```csharp
// Check for immediate-termination sentinel from complete_task
const string completeTaskSentinel = "[COMPLETE_TASK_RESULT]:";
if (toolResult.StartsWith(completeTaskSentinel))
{
    var directOutput = toolResult.Substring(completeTaskSentinel.Length);
    // Log consumption before returning
    await LogConsumptionAsync(sessionId, currentModelName, totalCalls, totalInputTokens, totalOutputTokens, totalCost);
    _logger.LogInformation($"[Session: {sessionId}] SpecialistAgent complete_task: returning resultNotes directly.");
    return directOutput.Trim();
}

// Existing synthesis-termination flag (kept for delegate_task / ManagerAgent)
if ((agent.Name == "SpecialistAgent" && toolCall.Function.Name == "complete_task") ||
    (agent.Name == "ManagerAgent" && toolCall.Function.Name == "delegate_task"))
{
    terminateAfterSynthesis = true;
}
```

The sentinel check fires **before** the tool result is appended to the request messages and **before** the loop continues — ensuring zero extra LLM calls.

> **Note:** The `terminateAfterSynthesis` block for `complete_task` becomes unreachable after this change (the sentinel return exits first), but it is safe to leave it in place for belt-and-suspenders correctness. It can be cleaned up in a follow-up.

---

## 6. Data Flow After the Fix

```
SpecialistAgent.HandleCompleteTaskAsync()
  → updates issue tracker (comment + state)          [unchanged]
  → returns: "[COMPLETE_TASK_RESULT]:Task completed. Issue '32' advanced...\n\n<resultNotes>"

Orchestrator.RunAgentLoopAsync()
  → detects "[COMPLETE_TASK_RESULT]:" prefix
  → logs consumption                                  [unchanged]
  → returns resultNotes string DIRECTLY to caller
  → NO additional LLM call                           ✅ fixed

Chat / API / Mattermost
  → receives and displays resultNotes to user         ✅ fixed
```

---

## 7. Edge Cases & Considerations

### 7.1 resultNotes is null or empty
The `HandleCompleteTaskAsync` already validates `resultNotes` is present (it's `required` in the tool schema). If somehow it slips through as null/empty, the sentinel return will still fire but produce a short status-only message — acceptable behaviour.

### 7.2 complete_task called on multiple tool calls in one turn
The LLM should never call `complete_task` twice in one turn (it's a terminal action). If it does, the first sentinel return would cause `RunAgentLoopAsync` to return immediately, ignoring subsequent tool calls — which is the correct behaviour.

### 7.3 Error path from complete_task
Error strings from `HandleCompleteTaskAsync` (e.g. `"Error: 'resultNotes' is required."`) do **not** carry the sentinel prefix. The Orchestrator will treat them normally, feed them back to the LLM, and let the model respond/retry. This is intentional — errors should be handled conversationally.

### 7.4 Backward compatibility with ManagerAgent / delegate_task
The `[TERMINATE_MANAGER_LOOP]` pattern for `delegate_task` in `ManagerAgent` is **completely unaffected**. The sentinel strings are distinct and checked independently.

### 7.5 Session history integrity
By returning early, the sentinel path skips appending the tool result to `request.Messages`. The sentinel result itself is never stored in session history as a `tool` message. This is acceptable: the task is complete and the session's agent loop is done. The `resultNotes` are durably stored in the issue tracker regardless.

### 7.6 Consumption logging
The `LogConsumptionAsync` call is explicitly included in the sentinel early-return path to ensure token/cost tracking remains accurate.

### 7.7 No wording changes
The `SystemPrompt` and `GetToolDefinitions()` in `SpecialistAgent` are **not touched** — the tool description already says *"This will also terminate your session."* which remains accurate and unchanged.

---

## 8. Success Criteria

| # | Criterion | Verified by |
|---|---|---|
| 1 | `complete_task` causes the agent loop to return without an additional LLM call | Code inspection + log count |
| 2 | `resultNotes` content is what the user/chat sees | Manual test via `/api/interact` or Mattermost |
| 3 | Issue state is still updated correctly in the tracker | Integration test |
| 4 | `resultNotes` are still stored as issue comments | Integration test |
| 5 | Error cases from `complete_task` (missing notes, wrong keyword) still cycle back to the LLM | Manual test |
| 6 | `SystemPrompt` and tool description wording unchanged | Code diff |
| 7 | `ManagerAgent` / `delegate_task` behaviour unchanged | Regression test |

---

## 9. Implementation Scope

This is a **small, surgical, low-risk change**:

- **~10 lines changed** across 2 files
- Zero interface changes
- Zero new dependencies
- No migrations or data changes
- No configuration changes

Estimated developer effort: **< 1 hour**.

---

## 10. Files to Modify (Developer Checklist)

```
Abo.Pm/Agents/SpecialistAgent.cs
  └── HandleCompleteTaskAsync()
        → Change success return values to use "[COMPLETE_TASK_RESULT]:" sentinel prefix
        → Embed resultNotes in the returned string

Abo.Core/Core/Orchestrator.cs
  └── RunAgentLoopAsync() — inside the foreach (var toolCall in ...) loop
        → After toolResult is obtained, check for "[COMPLETE_TASK_RESULT]:" prefix
        → If detected: log consumption, log info, return directOutput immediately
```

No other files require modification.
