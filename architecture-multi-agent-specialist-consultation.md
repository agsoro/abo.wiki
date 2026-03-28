# Specialist Consultation Architecture

## Overview

This document provides an overview of the multi-agent consultation system architecture. Detailed specifications for each component are provided in separate documents.

## Problem Statement

- Avoid very lengthy conversations/threads
- Nudge agents to use specialists when conversations exceed certain thresholds
- Enable divide-and-conquer: caller uses results without re-checking everything

## High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                        SpecialistConsultant                         │
│  ┌──────────────┐    ┌────────────────────┐    ┌────────────────┐ │
│  │Consultation  │───▶│ConsultSpecialistTool│───▶│ Specialist    │ │
│  │Caller Agent  │    │  (consult_task)    │    │ Agent (diff LLM│ │
│  │              │◀───│                    │◀───│               │ │
│  └──────────────┘    └────────────────────┘    └────────────────┘ │
│         │                     │                        │          │
│         │              ┌──────▼──────┐                  │          │
│         └─────────────▶│  Orchestrator │◀─────────────────┘          │
│                        │ConsultationLoop│                            │
│                        └────────────────┘                            │
└─────────────────────────────────────────────────────────────────────┘
```

## Design Documents

| Document | Issue | Description |
|----------|-------|-------------|
| [Message Protocol & Termination](./consultation-message-protocol-termination-mechanism.md) | #406 | Message exchange format, termination signals, error handling |
| [ConsultSpecialistTool Interface](./consultspecialisttool-interface-llm-selection.md) | #407 | Tool definition, LLM selection, system prompt generation |
| [Data Models & Orchestrator Integration](./consultation-data-models-orchestrator-integration.md) | #408 | Data models, orchestrator changes, sentinel patterns |

## Key Components Summary

### 1. ConsultSpecialistTool

**Purpose**: Tool enabling any agent to request specialist consultation when a task is deemed complex.

**Interface**:
```csharp
Tool: consult_specialist
Parameters:
  - taskDescription: string (required)
  - contextSummary: string (required)
  - specialistDomain: string (optional)
```

### 2. Specialist Agent

**Characteristics**:
- Runs on a different LLM than caller (different vendor via `SpecialistModelSelector`)
- Generates its own system prompt autonomously
- Has **no tools** - pure advisory/consultation role
- Personality: "very special/nice specialist"
- Can allow follow-up questions (max 2)

### 3. Communication Protocol

**Message Exchange Format**:
```csharp
public class ConsultationMessage
{
    public string Role { get; set; }           // "caller" or "specialist"
    public string Content { get; set; }         // The message body
    public int TurnNumber { get; set; }        // Sequential turn count
    public string ConversationId { get; set; } // Unique consultation ID
    public DateTime Timestamp { get; set; }
    public ConsultationMessageMetadata? Metadata { get; set; }
}
```

### 4. Termination Mechanism

**Explicit Termination Signals**:

| Signal | Sender | Meaning |
|--------|--------|---------|
| `[CONSULTATION_COMPLETE]` | Specialist | Has provided full analysis, ready for caller to proceed |
| `[NEEDS_MORE_INFO]` | Specialist | Requires clarification before concluding |
| `[CONCLUSION]` | Specialist | Final recommendation provided |
| `[MAX_TURNS]` | System | Maximum turn limit reached |
| `[TIMEOUT]` | System | Turn timeout exceeded |

**Automatic Termination**:
- Maximum turns: 5 (configurable)
- Maximum follow-ups: 2 (configurable)
- Timeout: 60 seconds per turn
- Cost threshold exceeded

### 5. Orchestrator Integration

**New Service**: `IConsultationService`

```csharp
public interface IConsultationService
{
    Task<ConsultationResponse> RunConsultationLoopAsync(
        ConsultationRequest request,
        CancellationToken cancellationToken = default);
    
    ConsultationSession? GetSession(string sessionId);
    
    Task TerminateAsync(
        string sessionId,
        EarlyTerminationTrigger trigger,
        string? reason = null);
}
```

**Isolation**: Consultation sessions have separate message history from main task to prevent context pollution.

### 6. Data Models

```csharp
public class ConsultationRequest
{
    public string TaskDescription { get; set; }
    public string ContextSummary { get; set; }
    public string? SpecialistDomain { get; set; }
    public string CallerModel { get; set; }
    public string SessionId { get; set; }
    public int MaxTurns { get; set; } = 5;
}

public class ConsultationResponse
{
    public bool Success { get; set; }
    public string Findings { get; set; }
    public List<StructuredRecommendation> Recommendations { get; set; }
    public int TurnsUsed { get; set; }
    public string SpecialistModel { get; set; }
    public bool WasCompleted { get; set; }
    public string TerminationReason { get; set; }
}

public class ConsultationSession
{
    public string SessionId { get; set; }
    public string SpecialistModel { get; set; }
    public List<ConsultationMessage> Messages { get; set; }
    public int CurrentTurn { get; set; }
    public DateTime StartedAt { get; set; }
    public ConsultationStatus Status { get; set; }
}

public enum ConsultationStatus
{
    Active,
    Completed,
    TimedOut,
    MaxTurnsReached,
    Error,
    Cancelled
}
```

### 7. Sentinel Pattern

New sentinels in `AgentSentinels.cs`:
```csharp
public const string ConsultationComplete = "[CONSULTATION_COMPLETE]";
public const string ConsultationNeedsMoreInfo = "[NEEDS_MORE_INFO]";
public const string ConsultationConclusion = "[CONCLUSION]";
public const string ConsultationFollowUp = "[FOLLOW_UP:";
```

### 8. Divide-and-Conquer Trust Model

**Principle**: Caller trusts specialist results without re-validation

**Trust Assumptions**:
- Specialist operates on a capable model (different vendor)
- Specialist has comprehensive context provided by caller
- Specialist's advisory role means no direct code execution
- Caller remains accountable for final implementation

## LLM Selection Strategy

**Requirement**: Specialist must run on different LLM than caller

**Selection Algorithm**:
1. Extract vendor from caller model
2. Filter capable models to different vendor
3. If domain hint provided, prioritize matching models
4. Select based on strategy (random, cheapest, round-robin)

## Conversation Length Threshold

**Trigger**: Agent nudged to use specialist when:
1. Message count exceeds threshold (default: 100)
2. Cost per call exceeds threshold (default: $0.80)
3. Loop iteration reaches 90% of max (180 of 200)

## Configuration

```json
{
  "Consultation": {
    "Enabled": true,
    "MaxTotalTurns": 5,
    "MaxCallerFollowUps": 2,
    "TurnTimeoutSeconds": 60,
    "TotalTimeoutSeconds": 300,
    "CostThresholdPerConsultation": 2.00,
    "ModelSelectionStrategy": "random"
  },
  "ConsultationTriggers": {
    "MessageCountThreshold": 100,
    "CostThreshold": 0.80,
    "LoopPercentageThreshold": 0.90,
    "EnableAutoSuggestion": true
  }
}
```

## Implementation Status

| Issue | Title | Status |
|-------|-------|--------|
| #406 | Design consultation message protocol and termination mechanism | ✅ Designed |
| #407 | Design ConsultSpecialistTool interface and LLM selection | ✅ Designed |
| #408 | Design consultation data models and Orchestrator integration | ✅ Designed |
