# Architecture Plan: Issue #66 — SpecialistAgent: Cost-Based Summarization Threshold

## Overview

Replace the current message-count-based auto-summarization trigger (`request.Messages.Count > 80`) in `Orchestrator.RunAgentLoopAsync` with a **cost-based threshold** that only fires summarization for the **SpecialistAgent** loop when the per-call input token cost exceeds **$0.80**. ManagerAgent behavior remains unchanged.

---

## Background & Current State

**File**: `Abo.Core/Core/Orchestrator.cs` → `RunAgentLoopAsync`

The current auto-summarization block (near the top of the while-loop) is:

```csharp
// Auto summarize if request.Messages is getting long
if (request.Messages.Count > 80)
{
    // ... summarization logic ...
}
```

This is a blunt heuristic. A 80-message conversation might cost very little (if messages are short), while a 10-message conversation with massive tool outputs could be extremely expensive. Replacing it with a per-call cost signal is more accurate and reduces unnecessary summarization overhead.

---

## Scope

- **Only `SpecialistAgent`** loops are affected. The `SpecialistAgent` always uses `RequiresCapableModel = true` which maps it to `Config:CapableModelName` (currently `anthropic/claude-sonnet-4.6`). These are the expensive calls that need guarding.
- **`ManagerAgent`** loops are typically short-lived (1–3 calls) and do not need this guard. The existing check at the top of the loop will be **removed from the SpecialistAgent path** only (see implementation detail below).
- The `SummarizeMessagesAsync` method itself is **not changed** — it is reused as-is.

---

## Design Decisions

### 1. Scope Guard
Use `agent.Name == "SpecialistAgent"` (or equivalently `agent.RequiresCapableModel`) as the condition for cost-based summarization. The old `> 80` guard is removed only on the SpecialistAgent path. A safety fallback of `> 200` messages is kept for all agents as an emergency cap.

### 2. Cost Measurement — Per-Call, Input-Token Based
- **Primary**: Use `aiResponse.Usage.Cost` if populated (non-null and > 0) by the OpenRouter API.
- **Fallback**: Compute `cost = PromptTokens * (InputTokenPricePerMillion / 1_000_000)` where `InputTokenPricePerMillion` is read from `Config:InputTokenPricePerMillion` in `appsettings.json`.
- Default value for `InputTokenPricePerMillion`: **3.0** (= $3.00/M tokens, which is the Sonnet-class pricing on OpenRouter).

### 3. Trigger Location
The cost check runs **after** the API response is received and usage data is parsed. This ensures the *current call's* cost is measured. The check is placed right after the usage accumulation block and before tool call processing.

### 4. Summarization Timing (Check-Then-Summarize Pattern)
Store the last call's per-call input cost in a loop-scoped variable `lastCallInputCost`. At the **top of the next loop iteration**, before sending the next request, check if `lastCallInputCost > 0.80`. This mirrors how the message-count check currently works at the top of the loop and avoids adding a second API call mid-loop (the summarization itself may happen inline before the next LLM call).

### 5. Configuration
- New key: `Config:InputTokenPricePerMillion` — added to `Abo.Pm/appsettings.json`.
- Default: `3.0`
- The threshold itself ($0.80) is **hardcoded as a constant** in the Orchestrator (not configurable) to keep complexity low. If configurability is needed later, a `Config:SummarizationCostThreshold` key can be added.

---

## Files to Change

| File | Change |
|------|--------|
| `Abo.Core/Core/Orchestrator.cs` | Core logic change (see detailed diff below) |
| `Abo.Pm/appsettings.json` | Add `"InputTokenPricePerMillion": 3.0` to `Config` block |

No other files need modification. `UsageInfo` in `Abo.Core/Contracts/OpenAIContracts.cs` already has `PromptTokens` and `Cost` — no changes needed there.

---

## Detailed Implementation Plan for `Orchestrator.cs`

### Step 1: Add loop-scoped variables (before the while-loop)

```csharp
// Cost-based summarization tracking (SpecialistAgent only)
double lastCallInputCost = 0.0;
const double SummarizationCostThreshold = 0.80;
```

### Step 2: Replace the existing summarization block at the top of the while-loop

**Remove** the entire old block:
```csharp
// Auto summarize if request.Messages is getting long
if (request.Messages.Count > 80) { ... }
```

**Replace with** the following logic:

```csharp
// Emergency hard cap for all agents (safety fallback)
if (request.Messages.Count > 200)
{
    // ... same summarization logic, triggered for any agent ...
    _logger.LogWarning($"[Session: {sessionId}] Emergency message cap (>200) reached. Summarizing...");
    // (same split/summarize/replace code as before)
}

// Cost-based summarization: only for SpecialistAgent, only when per-call input cost > $0.80
if (agent.Name == "SpecialistAgent" && lastCallInputCost > SummarizationCostThreshold)
{
    int keepTailCount = 4;
    int splitIndex = request.Messages.Count - keepTailCount;

    while (splitIndex < request.Messages.Count)
    {
        var msg = request.Messages[splitIndex];
        if (msg.Role == "tool")
        {
            splitIndex++;
        }
        else if (msg.Role == "assistant" && msg.ToolCalls != null && msg.ToolCalls.Count > 0)
        {
            break;
        }
        else
        {
            break;
        }
    }

    if (splitIndex > 1 && splitIndex < request.Messages.Count)
    {
        _logger.LogInformation($"[Session: {sessionId}] SpecialistAgent per-call input cost ${lastCallInputCost:F4} exceeded threshold ${SummarizationCostThreshold}. Summarizing older context...");
        var messagesToSummarize = request.Messages.GetRange(1, splitIndex - 1);
        var summaryText = await SummarizeMessagesAsync(messagesToSummarize, currentModelName, sessionId);

        var summaryMessage = new ChatMessage
        {
            Role = "user",
            Content = "Here is a summary of the earlier conversation and actions for context:\n\n" + summaryText
        };

        var newRequestMessages = new List<ChatMessage> { request.Messages[0] };
        newRequestMessages.Add(summaryMessage);
        newRequestMessages.AddRange(request.Messages.Skip(splitIndex));
        request.Messages = newRequestMessages;

        var newHistory = new List<ChatMessage>();
        newHistory.Add(summaryMessage);
        newHistory.AddRange(request.Messages.Skip(splitIndex));
        _sessionService.ReplaceHistory(sessionId, newHistory);
    }

    // Reset after summarization so we don't re-trigger immediately
    lastCallInputCost = 0.0;
}
```

### Step 3: Compute and store per-call input cost after usage parsing

After the existing usage accumulation block:
```csharp
// Accumulate usage data if available
totalCalls++;
if (aiResponse?.Usage != null)
{
    totalInputTokens += aiResponse.Usage.PromptTokens;
    totalOutputTokens += aiResponse.Usage.CompletionTokens;
    totalCost += aiResponse.Usage.Cost ?? 0.0;
}
```

Add:
```csharp
// Compute per-call input cost for cost-based summarization threshold
if (aiResponse?.Usage != null)
{
    if (aiResponse.Usage.Cost.HasValue && aiResponse.Usage.Cost.Value > 0.0)
    {
        // Use API-reported cost (primary)
        lastCallInputCost = aiResponse.Usage.Cost.Value;
    }
    else
    {
        // Fallback: compute from prompt tokens × configured price
        var inputPricePerMillion = double.TryParse(
            _configuration["Config:InputTokenPricePerMillion"],
            System.Globalization.NumberStyles.Any,
            System.Globalization.CultureInfo.InvariantCulture,
            out var parsedPrice) ? parsedPrice : 3.0;
        lastCallInputCost = aiResponse.Usage.PromptTokens * (inputPricePerMillion / 1_000_000.0);
    }
}
```

### Step 4: Update `appsettings.json`

```json
"Config": {
    "ApiEndpoint": "https://openrouter.ai/api/v1/chat/completions",
    "ModelName": "anthropic/claude-haiku-4.5",
    "CapableModelName": "anthropic/claude-sonnet-4.6",
    "ReviewModelName": "google/gemini-3.1-pro-preview",
    "ApiKey": "",
    "DefaultLanguage": "en-us",
    "CronjobEnabled": true,
    "InputTokenPricePerMillion": 3.0
}
```

---

## Acceptance Criteria (for Developer)

- [ ] Summarization for SpecialistAgent only triggers when per-call input token cost exceeds **$0.80**.
- [ ] `UsageInfo.Cost` (from API) is used as primary cost signal if non-null and > 0.
- [ ] Fallback: cost is computed from `PromptTokens * Config:InputTokenPricePerMillion / 1_000_000`.
- [ ] `Config:InputTokenPricePerMillion` is added to `Abo.Pm/appsettings.json` with default value `3.0`.
- [ ] Old message-count-based trigger (`> 80`) is **removed** from the SpecialistAgent path.
- [ ] An emergency hard-safety cap (`> 200` messages) remains for all agents as fallback.
- [ ] ManagerAgent loop behavior is **unchanged** (cost-based check scoped to `SpecialistAgent` only).
- [ ] Existing `SummarizeMessagesAsync` method is **reused as-is** (no modifications to it).
- [ ] `lastCallInputCost` is reset to `0.0` after summarization fires to prevent immediate re-trigger.

---

## Notes

- The `SpecialistAgent` always sets `RequiresCapableModel = true`, so it always uses the `CapableModelName` model. The fallback `InputTokenPricePerMillion = 3.0` is calibrated for Sonnet-class pricing.
- OpenRouter typically populates the `cost` field in the `usage` object (as a dollar value). If it's populated, the fallback computation is never used.
- The `lastCallInputCost` variable tracks the **most recent single call's cost**, not cumulative cost. This is intentional — we are measuring whether one individual call is "heavy" enough to warrant context compression.
- The $0.80 threshold is hardcoded as a `const` for simplicity. At $3.00/M input tokens, $0.80 corresponds to approximately **266,667 prompt tokens** — which is a very large context window. For Sonnet 4.6 (200K context), this means practically "full context," which is exactly when we want to summarize.
