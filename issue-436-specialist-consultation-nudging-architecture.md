# Architecture: Specialist Consultation Nudging for Lengthy Conversations

**Issue:** #436  
**Parent Issue:** #368  
**Status:** Solution Planned  
**Type:** Feature

## Problem Statement

The Orchestrator implementation has no logic to suggest or prompt the agent to use `consult_specialist` when the conversation gets lengthy. This feature should reduce lengthy conversations/threads by nudging agents to use a specialist when the conversation exceeds a defined length threshold.

## Existing Infrastructure

The codebase already has supporting infrastructure that will be leveraged:

1. **`ConsultationTrigger`** (`Abo.Core/Core/ConsultationTrigger.cs`)
   - Configurable thresholds: MessageCount (100), Cost ($0.80), LoopPercentage (90%), WarningPercentage (80%)
   - `GetSuggestionMessage()` method to generate actionable specialist consultation prompts
   - Used for determining when to suggest specialist consultation

2. **`AgentMetrics`** (`Abo.Core/Models/AgentMetrics.cs`)
   - Tracks: MessageCount, AccumulatedCost, CurrentLoop, LoopPercentage

3. **`ConsultSpecialistTool`** (`Abo.Core/Agents/ConsultSpecialistTool.cs`)
   - Agent tool for invoking specialist consultation

4. **`AgentSentinels`** (`Abo.Core/Core/AgentSentinels.cs`)
   - Sentinel constants for agent lifecycle events

## Solution Design

### Approach: Inject Nudge Message (Option A + C)

Similar to the existing loop limit warning at 90% threshold, inject a non-blocking nudge message suggesting `consult_specialist` usage when a configurable threshold is reached.

### Implementation Details

#### 1. Add New Configuration Setting

In `appsettings.json` (or via environment variable):
```json
{
  "Config": {
    "NudgeSpecialistThreshold": 50  // Default: inject nudge after 50 loops
  }
}
```

Alternative: Use existing `Consultation:Triggers:LoopPercentage` (default 80%) with a lower threshold (50% = 100 loops).

#### 2. Add New Sentinel Constant

In `AgentSentinels.cs`:
```csharp
/// <summary>
/// Sentinel marker logged when specialist consultation nudge is injected.
/// Format: [NUDGE_SPECIALIST_CONSULTATION]
/// </summary>
public const string NudgeSpecialistConsultation = "[NUDGE_SPECIALIST_CONSULTATION]";
```

#### 3. Modify `Orchestrator.RunAgentLoopAsync()`

Add after the loop limit warning section (~line 526):

```csharp
// Change D: Specialist consultation nudge injection
bool specialistNudgeInjected = false;
int nudgeThreshold = int.TryParse(
    _configuration["Config:NudgeSpecialistThreshold"], 
    out var t) ? t : 50;

if (!specialistNudgeInjected && currentLoop >= nudgeThreshold)
{
    specialistNudgeInjected = true;
    _logger.LogWarning($"[Session: {sessionId}] [Loop {currentLoop}] " +
        $"Conversation length ({currentLoop} loops) suggests specialist consultation. Injecting nudge.");
    
    // Log sentinel for metrics/tracking
    await _trafficLoggerService.LogTrafficAsync(
        sessionId, AgentSentinels.NudgeSpecialistConsultation, 
        $"Loop {currentLoop} reached nudge threshold ({nudgeThreshold})");
    
    // Generate actionable nudge message using ConsultationTrigger
    var metrics = new AgentMetrics 
    { 
        CurrentLoop = currentLoop, 
        MessageCount = request.Messages.Count,
        AccumulatedCost = totalCost
    };
    var consultationTrigger = new ConsultationTrigger(
        _configuration as IConfiguration ?? throw new InvalidOperationException(),
        LoggerFactory.Create(builder => builder.AddConsole()).CreateLogger<ConsultationTrigger>());
    
    var triggerResult = new ConsultationTriggerResult 
    { 
        ShouldSuggest = true,
        SuggestionType = SuggestionType.LoopPercentage
    };
    triggerResult.Reasons.Add($"Conversation has {currentLoop} loops (threshold: {nudgeThreshold})");
    
    var nudgeText = consultationTrigger.GetSuggestionMessage(triggerResult);
    
    var nudgeMessage = new ChatMessage { Role = "user", Content = nudgeText };
    request.Messages.Add(nudgeMessage);
    // Intentionally NOT added to _sessionService history (ephemeral scaffolding only)
}
```

**Note:** The `ConsultationTrigger` needs to be injectable via DI or instantiated with a simpler helper to avoid DI complexity.

#### 4. Simpler Alternative: Inline Nudge Message

To avoid instantiating `ConsultationTrigger`, use a simpler inline message:

```csharp
if (!specialistNudgeInjected && currentLoop >= nudgeThreshold)
{
    specialistNudgeInjected = true;
    _logger.LogWarning($"[Session: {sessionId}] [Loop {currentLoop}] " +
        $"Conversation length ({currentLoop} loops) suggests specialist consultation. Injecting nudge.");
    
    var nudgeText = $@"## Specialist Consultation Suggested

**Reason:** This conversation has reached {currentLoop} loops, suggesting complexity that may benefit from specialized expertise.

**Recommendation:** Consider consulting a specialist for a fresh perspective.

You can use the `consult_specialist` tool to get expert advice on complex aspects of this task.

This can help:
- Break through complex technical challenges
- Get specialized knowledge for unfamiliar domains
- Reduce accumulated cost by getting targeted advice

Example usage:
```
consult_specialist(
  taskDescription=""Describe the specific task or question"",
  contextSummary=""Summarize the current context and what's been tried""
)
```";

    var nudgeMessage = new ChatMessage { Role = "user", Content = nudgeText };
    request.Messages.Add(nudgeMessage);
    // Intentionally NOT added to _sessionService history
}
```

### Key Design Decisions

1. **Non-blocking (Option A)**: The nudge is injected as a user message but does not force the agent to take action. The agent can choose to ignore it.

2. **One-time injection (Guard flag)**: `specialistNudgeInjected` ensures the nudge appears only once per session.

3. **Configurable threshold**: `Config:NudgeSpecialistThreshold` allows tuning without code changes.

4. **Ephemeral message**: The nudge is NOT added to `_sessionService` history, similar to the loop limit warning. This prevents:
   - Message history bloat
   - Repeated nudges on context reload
   - Permanent changes to conversation history

5. **Logging**: Both the decision and injection are logged for observability.

## Files to Modify

1. **`Abo.Core/Core/AgentSentinels.cs`**
   - Add `NudgeSpecialistConsultation` constant

2. **`Abo.Core/Core/Orchestrator.cs`**
   - Add `specialistNudgeInjected` guard flag
   - Add `nudgeThreshold` configuration reading
   - Add nudge injection logic after loop limit warning
   - Add logging

3. **`Abo.Tests/` (new file)**
   - `OrchestratorNudgeTests.cs` - Unit tests for specialist nudge behavior

## Configuration Defaults

| Setting | Default | Description |
|---------|---------|-------------|
| `Config:NudgeSpecialistThreshold` | 50 | Loop count threshold for specialist nudge |

## Verification

1. **Unit Test**: Verify nudge is injected at correct threshold (e.g., at loop 50 with threshold 50)
2. **Unit Test**: Verify nudge is NOT injected if threshold not reached
3. **Unit Test**: Verify guard flag prevents duplicate nudges
4. **Unit Test**: Verify nudge message contains `consult_specialist` tool call example
5. **Unit Test**: Verify nudge is NOT added to session history (ephemeral)

## Integration Points

- Uses existing `ConsultationTrigger.GetSuggestionMessage()` pattern
- Follows same ephemeral message pattern as loop limit warning
- Compatible with existing `ConsultSpecialistTool`

## Risk Assessment

- **Size**: M (Medium) - Single orchestrator modification + tests
- **Complexity**: Low - Follows existing patterns
- **Risk**: Low - Non-blocking, configurable, ephemeral
