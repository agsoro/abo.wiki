# Consultation Data Models & Orchestrator Integration

**Issue**: #408  
**Parent**: #368 (Specialist Consultation Feature)  
**Status**: ✅ Implemented (via Issue #406)

---

## Overview

This document defines the data models, orchestrator integration patterns, and sentinel mechanisms needed to support specialist consultations within the existing agent infrastructure.

**Implementation Status**: The core components have been implemented. See the [Implementation Status](#implementation-status) section below for details.

---

## 1. Complete Data Model Definitions

### 1.1 Core Consultation Models

**Location**: `Abo.Core/Models/ConsultationModels.cs`

```csharp
namespace Abo.Core.Models;

#region Request/Response

/// <summary>
/// Represents a consultation request between an agent and a specialist.
/// Part of the Consultation Message Protocol (Issue #406).
/// </summary>
public class ConsultationRequest
{
    public string ConsultationId { get; set; } = Guid.NewGuid().ToString("N")[..12];
    public string CallerAgentName { get; set; } = string.Empty;
    public string? SpecialistDomain { get; set; }
    public string TaskDescription { get; set; } = string.Empty;
    public string ContextSummary { get; set; } = string.Empty;
    public string? ParentSessionId { get; set; }
    public string? IssueId { get; set; }
    public DateTime RequestedAt { get; set; } = DateTime.UtcNow;
    public int MaxTurns { get; set; } = 5;
    public ConsultationTimeoutConfig? TimeoutConfig { get; set; }
}

/// <summary>
/// Represents the result of a specialist consultation.
/// </summary>
public class ConsultationResult
{
    public string ConsultationId { get; set; } = string.Empty;
    public bool Success { get; set; }
    public string SpecialistResponse { get; set; } = string.Empty;
    public int TurnsTaken { get; set; }
    public string TerminationReason { get; set; } = string.Empty;
    public int TotalInputTokens { get; set; }
    public int TotalOutputTokens { get; set; }
    public double TotalCost { get; set; }
    public string ModelUsed { get; set; } = string.Empty;
    public DateTime CompletedAt { get; set; } = DateTime.UtcNow;
    public bool NeedsMoreInfo { get; set; }
    public string? InfoRequest { get; set; }
    public List<StructuredRecommendation>? Recommendations { get; set; }
    public List<ConsultationMessage>? MessageHistory { get; set; }
}

#endregion

#region Session

/// <summary>
/// Represents the current state of an active consultation session.
/// </summary>
public class ConsultationSession
{
    public string SessionId { get; set; } = string.Empty;
    public string SpecialistDomain { get; set; } = string.Empty;
    public string SpecialistModel { get; set; } = string.Empty;
    public List<ConsultationMessage> Messages { get; set; } = new();
    public int CurrentTurn { get; set; }
    public int CallerFollowUpCount { get; set; }
    public int SpecialistResponseCount { get; set; }
    public DateTime StartedAt { get; set; }
    public DateTime? LastActivityAt { get; set; }
    public ConsultationStatus Status { get; set; } = ConsultationStatus.Active;
    public string? TerminationSignal { get; set; }
    public EarlyTerminationTrigger? EarlyTerminationTrigger { get; set; }
}

/// <summary>
/// Status of a consultation session.
/// </summary>
public enum ConsultationStatus
{
    Active,
    Completed,
    TimedOut,
    MaxTurnsReached,
    Error,
    Cancelled
}

#endregion

#region Messages

/// <summary>
/// Represents a single message in a specialist consultation exchange.
/// </summary>
public class ConsultationMessage
{
    public string ConsultationId { get; set; } = string.Empty;
    public int TurnNumber { get; set; } = 1;
    public string Role { get; set; } = string.Empty;
    public string Content { get; set; } = string.Empty;
    public DateTime Timestamp { get; set; } = DateTime.UtcNow;
    public ConsultationMessageMetadata? Metadata { get; set; }
}

/// <summary>
/// Metadata for consultation messages, supporting structured responses.
/// </summary>
public class ConsultationMessageMetadata
{
    public string MessageType { get; set; } = "response";
    public List<StructuredRecommendation>? Recommendations { get; set; }
    public string? CodeLanguage { get; set; }
    public bool ContainsFollowUpQuestions { get; set; }
}

/// <summary>
/// A structured recommendation from the specialist agent.
/// </summary>
public class StructuredRecommendation
{
    public string Priority { get; set; } = "medium";
    public string Category { get; set; } = string.Empty;
    public string Description { get; set; } = string.Empty;
    public List<string>? ActionItems { get; set; }
}

#endregion

#region Configuration

/// <summary>
/// Configuration for consultation timeouts.
/// </summary>
public class ConsultationTimeoutConfig
{
    public int TurnTimeoutSeconds { get; set; } = 60;
    public int TotalTimeoutSeconds { get; set; } = 300;
    public bool AutoTerminateOnTimeout { get; set; } = true;
}

/// <summary>
/// Early termination triggers for consultations.
/// </summary>
public enum EarlyTerminationTrigger
{
    CostThresholdExceeded,
    OutOfScope,
    InvalidResponse,
    ApiFailure,
    CancelledByCaller
}

#endregion
```

---

## 2. Orchestrator Integration

### 2.1 Service Interface

**Location**: `Abo.Core/Services/IConsultationService.cs`

```csharp
public interface IConsultationService
{
    /// <summary>
    /// Runs a specialist consultation loop. The specialist agent runs on a different LLM
    /// than the caller, has no tools, and communicates in a turn-based protocol.
    /// </summary>
    Task<ConsultationResult> RunConsultationAsync(
        ConsultationRequest request,
        CancellationToken cancellationToken = default);

    /// <summary>
    /// Gets the current state of a consultation session.
    /// </summary>
    ConsultationSession? GetSession(string consultationId);

    /// <summary>
    /// Terminates an active consultation early.
    /// </summary>
    Task TerminateAsync(
        string consultationId,
        EarlyTerminationTrigger trigger,
        string? reason = null);
}
```

### 2.2 Consultation Loop Implementation

**Location**: `Abo.Core/Core/Orchestrator.cs` - `RunConsultationAsync` method

Key implementation details:
- Creates isolated session with separate `consultationSessionId`
- Uses `ConsultationSpecialistAgent` (no tools)
- Runs on different LLM model (`CapableModelName` if configured)
- Implements turn-based protocol with termination signals
- Tracks usage and logs traffic separately

```csharp
public async Task<ConsultationResult> RunConsultationAsync(ConsultationRequest request)
{
    var result = new ConsultationResult
    {
        ConsultationId = request.ConsultationId,
        ModelUsed = SelectSpecialistModel(request.SpecialistDomain)
    };

    // Create isolated session
    var consultationSessionId = $"consult-{request.ConsultationId}";
    
    // Create specialist agent (no tools)
    var specialist = new ConsultationSpecialistAgent(...);
    var systemPrompt = specialist.GenerateSystemPrompt();

    // Run consultation loop with max 5 turns
    // Detect termination signals and clean responses
}
```

### 2.3 Session Isolation Pattern

The consultation maintains **separate message history** from the main task:

| Storage | Main Task | Consultation |
|---------|-----------|--------------|
| Location | `SessionService.GetHistory()` | `consultationSessionId` (ephemeral) |
| Persistence | Persisted across sessions | Logged to TrafficLogger |
| Access | Via `sessionId` | Via `consultationId` |

---

## 3. Sentinel Pattern

### 3.1 AgentSentinels Extension

**Location**: `Abo.Core/Core/AgentSentinels.cs`

```csharp
public static class AgentSentinels
{
    #region Agent Lifecycle Sentinels
    public const string ConcludeStepResult = "[CONCLUDE_STEP_RESULT]:";
    public const string PostponeTaskResult = "[POSTPONE_TASK_RESULT]:";
    #endregion

    #region Consultation Protocol Sentinels (Issue #406)
    public const string ConsultationComplete = "[CONSULTATION_COMPLETE]";
    public const string NeedsMoreInfo = "[NEEDS_MORE_INFO]";
    public const string Conclusion = "[CONCLUSION]";
    public const string ConsultationTerminate = "[CONSULTATION_TERMINATE]";
    public const string OutOfScope = "[OUT_OF_SCOPE]";
    public const string Timeout = "[TIMEOUT]";
    public const string MaxTurns = "[MAX_TURNS]";
    #endregion

    #region Tool Result Sentinels
    public const string SpecialistConsultationComplete = "[SPECIALIST_CONSULTATION_COMPLETE]";
    public const string SpecialistNeedsMoreInfo = "[SPECIALIST_NEEDS_MORE_INFO]";
    #endregion
}
```

### 3.2 Sentinel Detection in Orchestrator

The `RunConsultationAsync` method detects termination signals:

```csharp
// Check for [CONSULTATION_COMPLETE] signal
if (assistantContent.Contains(AgentSentinels.ConsultationComplete))
{
    consultationComplete = true;
    result.TerminationReason = "Specialist concluded the consultation";
    break;
}

// Check for [CONCLUSION] signal
if (assistantContent.Contains("[CONCLUSION]"))
{
    consultationComplete = true;
    result.TerminationReason = "Specialist provided final conclusion";
    break;
}

// Check for [NEEDS_MORE_INFO] signal
if (assistantContent.Contains(AgentSentinels.NeedsMoreInfo))
{
    needsMoreInfo = true;
    pendingInfoRequest = ExtractInfoRequest(assistantContent);
    // Handle follow-up rounds...
}
```

---

## 4. Trust Model Implementation

### 4.1 Divide-and-Conquer Trust Contract

**Principle**: Caller trusts specialist results without re-validation.

```csharp
/// <summary>
/// Trust contract for consultation results.
///
/// PRINCIPLES:
/// 1. Caller trusts specialist results without re-validation
/// 2. Specialist operates on different LLM (different vendor)
/// 3. Specialist has comprehensive context from caller
/// 4. Specialist is advisory-only (no tools, no execution)
/// 5. Caller remains accountable for final implementation
/// </summary>
public static class ConsultationTrustContract
{
    /// <summary>
    /// Called by caller agent after receiving consultation results.
    /// Indicates acceptance of specialist's recommendations.
    /// </summary>
    public static void AcceptResults(ConsultationResponse response)
    {
        // Log acceptance for audit trail
        Logger.LogInformation(
            "Consultation results accepted. " +
            "SessionId={SessionId}, SpecialistModel={Model}, Turns={Turns}",
            response.SpecialistModel,
            response.TurnsUsed);
    }
}
```

### 4.2 When to Trust vs. Re-validate

| Scenario | Trust Specialist | Re-validate |
|----------|------------------|-------------|
| Analysis and recommendations | ✅ Yes | ❌ No |
| Code implementation suggestions | ✅ Yes | ⚠️ Use judgment |
| Security-critical decisions | ✅ Yes | ⚠️ Consider review |
| Factual verification | ❌ No | ✅ Yes |

### 4.3 Rationale

```
┌─────────────────────────────────────────────────────────────────┐
│                    TRUST MODEL RATIONALE                       │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  The divide-and-conquer trust model works because:               │
│                                                                  │
│  1. LLM Independence                                             │
│     ├── Specialist runs on a different LLM than caller          │
│     ├── Different model = different training, biases            │
│     └── Fresh perspective without contamination                │
│                                                                  │
│  2. Advisory-Only Pattern                                       │
│     ├── Specialist has NO tools (pure advisory)                │
│     ├── Cannot execute code or modify files                     │
│     └── Caller remains accountable for implementation           │
│                                                                  │
│  3. Rich Context Provision                                       │
│     ├── Caller provides full context summary                   │
│     ├── Specialist can make informed recommendations           │
│     └── Reduces need for verification                           │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## 5. Configuration Schema

### 5.1 appsettings.json

```json
{
  "Consultation": {
    "Enabled": true,
    "MaxTotalTurns": 5,
    "MaxCallerFollowUps": 2,
    "TurnTimeoutSeconds": 60,
    "TotalTimeoutSeconds": 300,
    "CostThresholdPerConsultation": 2.00,
    "ModelSelectionStrategy": "capable",
    "EnableStructuredRecommendations": true
  },
  "ConsultationTriggers": {
    "MessageCount": 100,
    "Cost": 0.80,
    "LoopPercentage": 90.0,
    "WarningPercentage": 80.0,
    "MaxLoops": 200,
    "EnableAutoSuggestion": true
  },
  "Config": {
    "CapableModelName": "anthropic/claude-3-5-sonnet",
    "ModelName": "default-model"
  }
}
```

---

## 6. Implementation Status

| Component | Status | Location |
|-----------|--------|----------|
| `ConsultationRequest` | ✅ Implemented | `Abo.Core/Models/ConsultationModels.cs` |
| `ConsultationResult` | ✅ Implemented | `Abo.Core/Models/ConsultationModels.cs` |
| `ConsultationSession` | ✅ Implemented | `Abo.Core/Models/ConsultationModels.cs` |
| `ConsultationMessage` | ✅ Implemented | `Abo.Core/Models/ConsultationModels.cs` |
| `StructuredRecommendation` | ✅ Implemented | `Abo.Core/Models/ConsultationModels.cs` |
| `IConsultationService` | ✅ Implemented | `Abo.Core/Services/IConsultationService.cs` |
| `Orchestrator.RunConsultationAsync` | ✅ Implemented | `Abo.Core/Core/Orchestrator.cs` |
| `ConsultationSpecialistAgent` | ✅ Implemented | `Abo.Core/Agents/ConsultationSpecialistAgent.cs` |
| `ConsultSpecialistTool` | ✅ Implemented | `Abo.Core/Agents/ConsultSpecialistTool.cs` |
| `ConsultationTrigger` | ✅ Implemented | `Abo.Core/Core/ConsultationTrigger.cs` |
| `AgentSentinels` (consultation) | ✅ Implemented | `Abo.Core/Core/AgentSentinels.cs` |
| Session Isolation | ✅ Implemented | Separate `consultationSessionId` |
| Trust Model Documentation | ✅ Documented | This page |
| Unit Tests | 🔲 Pending | - |

### 6.1 Known Gaps

1. **Session Storage**: `ConsultationService.GetSession()` currently returns `null`. Consider adding persistent session storage for debugging/audit purposes.

2. **Unit Tests**: No dedicated unit tests for the consultation components yet.

3. **Structured Recommendation Parsing**: Recommendations are not currently parsed into structured format in `ConsultationResult.Recommendations`.

---

## 7. Integration Checklist

### Orchestrator Changes
- [x] Add `ConsultationService` to DI container
- [x] Add `ConsultSpecialistTool` to available tools
- [x] Implement `RunConsultationAsync` with session isolation
- [x] Add termination signal detection

### SessionService Changes
- [x] No changes required - consultation uses separate storage

### AgentSentinels
- [x] Add consultation sentinel constants
- [x] Add termination pattern array
- [x] Add sentinel detection logic

### Logging
- [x] Add `Consultation.Session` category (via `consultationSessionId`)
- [x] Add `Consultation.Traffic` category (via TrafficLoggerService)

---

## 8. Related Documents

- [Consultation Message Protocol & Termination Mechanism](./consultation-message-protocol-termination-mechanism.md) — Issue #406
- [ConsultSpecialistTool Interface & LLM Selection](./consultspecialisttool-interface-llm-selection.md) — Issue #407
- [Specialist Consultation Architecture](./architecture-multi-agent-specialist-consultation.md)
