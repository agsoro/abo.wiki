# Consultation Message Protocol & Termination Mechanism

**Issue**: #406  
**Parent**: #368 (Specialist Consultation Feature)  
**Status**: Designed

## Overview

This document defines the communication protocol for the specialist consultation feature, including message exchange formats, turn-based conversation structure, explicit termination signals, and error handling mechanisms.

---

## 1. ConsultationMessage Protocol

### 1.1 Message Structure

```csharp
public class ConsultationMessage
{
    /// <summary>
    /// Sender role: "caller" or "specialist"
    /// </summary>
    public string Role { get; set; }
    
    /// <summary>
    /// The message content (supports markdown, code blocks, structured recommendations)
    /// </summary>
    public string Content { get; set; }
    
    /// <summary>
    /// Sequential turn count within the consultation session
    /// </summary>
    public int TurnNumber { get; set; }
    
    /// <summary>
    /// Unique identifier for this consultation session
    /// </summary>
    public string ConversationId { get; set; }
    
    /// <summary>
    /// Timestamp of message creation
    /// </summary>
    public DateTime Timestamp { get; set; }
    
    /// <summary>
    /// Optional metadata for structured responses
    /// </summary>
    public ConsultationMessageMetadata? Metadata { get; set; }
}

public class ConsultationMessageMetadata
{
    /// <summary>
    /// Message type: "task", "response", "clarification", "recommendation"
    /// </summary>
    public string MessageType { get; set; }
    
    /// <summary>
    /// For structured recommendations
    /// </summary>
    public List<StructuredRecommendation>? Recommendations { get; set; }
    
    /// <summary>
    /// For code blocks with language hints
    /// </summary>
    public string? CodeLanguage { get; set; }
    
    /// <summary>
    /// Indicates if this message contains follow-up questions
    /// </summary>
    public bool ContainsFollowUpQuestions { get; set; }
}

public class StructuredRecommendation
{
    public string Priority { get; set; }  // "high", "medium", "low"
    public string Category { get; set; }   // "implementation", "security", "performance", etc.
    public string Description { get; set; }
    public List<string>? ActionItems { get; set; }
}
```

### 1.2 Message Exchange Flow

```
┌─────────────────────────────────────────────────────────────────────┐
│                    CONSULTATION MESSAGE EXCHANGE                     │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  Turn 0 (Caller → Specialist)                                        │
│  ┌──────────────────────────────────────────────────────────────┐   │
│  │ Role: "caller"                                                │   │
│  │ Content: Task description + context summary + specialist hint│   │
│  │ Metadata: MessageType="task"                                 │   │
│  └──────────────────────────────────────────────────────────────┘   │
│                              ▼                                       │
│  Turn 1 (Specialist → Caller)                                        │
│  ┌──────────────────────────────────────────────────────────────┐   │
│  │ Role: "specialist"                                           │   │
│  │ Content: Initial analysis + recommendations                  │   │
│  │ Metadata: MessageType="response", ContainsFollowUpQuestions? │   │
│  └──────────────────────────────────────────────────────────────┘   │
│                              ▼                                       │
│  Turn 2 (Caller → Specialist) [Optional - max 2 follow-ups]          │
│  ┌──────────────────────────────────────────────────────────────┐   │
│  │ Role: "caller"                                                │   │
│  │ Content: Follow-up questions                                 │   │
│  │ Metadata: MessageType="clarification"                        │   │
│  └──────────────────────────────────────────────────────────────┘   │
│                              ▼                                       │
│  Turn 3 (Specialist → Caller)                                        │
│  ┌──────────────────────────────────────────────────────────────┐   │
│  │ Role: "specialist"                                           │   │
│  │ Content: Clarified analysis + [CONSULTATION_COMPLETE]        │   │
│  │ Metadata: MessageType="response"                             │   │
│  └──────────────────────────────────────────────────────────────┘   │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 2. Termination Protocol

### 2.1 Explicit Termination Signals

| Signal | Sender | Description |
|--------|--------|-------------|
| `[CONSULTATION_COMPLETE]` | Specialist | Full analysis provided, ready for caller to proceed |
| `[NEEDS_MORE_INFO]` | Specialist | Requires clarification before concluding |
| `[CONCLUSION]` | Specialist | Final recommendation with explicit end marker |
| `[TIMEOUT]` | System | Turn timeout exceeded |
| `[MAX_TURNS]` | System | Maximum turn limit reached |

### 2.2 Turn Limits

| Parameter | Default | Configurable | Description |
|-----------|---------|--------------|-------------|
| `MaxTotalTurns` | 5 | Yes | Total turns allowed (caller + specialist) |
| `MaxCallerFollowUps` | 2 | Yes | Maximum follow-up questions from caller |
| `MaxSpecialistResponses` | 4 | Yes | Maximum responses from specialist |

### 2.3 Timeout Configuration

```csharp
public class ConsultationTimeoutConfig
{
    /// <summary>
    /// Timeout per turn in seconds (default: 60)
    /// </summary>
    public int TurnTimeoutSeconds { get; set; } = 60;
    
    /// <summary>
    /// Total consultation timeout in seconds (default: 300 = 5 minutes)
    /// </summary>
    public int TotalTimeoutSeconds { get; set; } = 300;
    
    /// <summary>
    /// Enable automatic termination on timeout
    /// </summary>
    public bool AutoTerminateOnTimeout { get; set; } = true;
}
```

### 2.4 Early Termination Triggers

```csharp
public enum EarlyTerminationTrigger
{
    /// <summary>
    /// Maximum cost threshold exceeded
    /// </summary>
    CostThresholdExceeded,
    
    /// <summary>
    /// Specialist indicates inability to help
    /// </summary>
    OutOfScope,
    
    /// <summary>
    /// Malformed response from LLM
    /// </summary>
    InvalidResponse,
    
    /// <summary>
    /// API failure or connectivity issue
    /// </summary>
    ApiFailure,
    
    /// <summary>
    /// Caller agent cancelled the consultation
    /// </summary>
    CancelledByCaller
}
```

---

## 3. Data Models

### 3.1 Request & Response

```csharp
public class ConsultationRequest
{
    /// <summary>
    /// The specific question or task to consult on
    /// </summary>
    public string TaskDescription { get; set; }
    
    /// <summary>
    /// Comprehensive overview of issue context, relevant files, background
    /// </summary>
    public string ContextSummary { get; set; }
    
    /// <summary>
    /// Optional domain hint for specialist selection
    /// </summary>
    public string? SpecialistDomain { get; set; }
    
    /// <summary>
    /// Model used by the caller (for vendor selection)
    /// </summary>
    public string CallerModel { get; set; }
    
    /// <summary>
    /// Unique session identifier
    /// </summary>
    public string SessionId { get; set; }
    
    /// <summary>
    /// Maximum turns allowed (default: 5)
    /// </summary>
    public int MaxTurns { get; set; } = 5;
    
    /// <summary>
    /// Timeout configuration
    /// </summary>
    public ConsultationTimeoutConfig? TimeoutConfig { get; set; }
}

public class ConsultationResponse
{
    /// <summary>
    /// Aggregated findings from the consultation
    /// </summary>
    public string Findings { get; set; }
    
    /// <summary>
    /// List of structured recommendations
    /// </summary>
    public List<StructuredRecommendation> Recommendations { get; set; }
    
    /// <summary>
    /// Total turns used in the consultation
    /// </summary>
    public int TurnsUsed { get; set; }
    
    /// <summary>
    /// Model used by the specialist
    /// </summary>
    public string SpecialistModel { get; set; }
    
    /// <summary>
    /// Whether the consultation completed successfully
    /// </summary>
    public bool WasCompleted { get; set; }
    
    /// <summary>
    /// Reason for termination
    /// </summary>
    public string TerminationReason { get; set; }
    
    /// <summary>
    /// Full message history for debugging/audit
    /// </summary>
    public List<ConsultationMessage> MessageHistory { get; set; }
}
```

### 3.2 Session State

```csharp
public class ConsultationSession
{
    public string SessionId { get; set; }
    public string SpecialistModel { get; set; }
    public List<ConsultationMessage> Messages { get; set; }
    public int CurrentTurn { get; set; }
    public int CallerFollowUpCount { get; set; }
    public int SpecialistResponseCount { get; set; }
    public DateTime StartedAt { get; set; }
    public DateTime? LastActivityAt { get; set; }
    public ConsultationStatus Status { get; set; }
    public string? TerminationSignal { get; set; }
}

public enum ConsultationStatus
{
    /// <summary>
    /// Consultation is actively in progress
    /// </summary>
    Active,
    
    /// <summary>
    /// Successfully completed with full analysis
    /// </summary>
    Completed,
    
    /// <summary>
    /// Timed out during execution
    /// </summary>
    TimedOut,
    
    /// <summary>
    /// Maximum turn limit reached
    /// </summary>
    MaxTurnsReached,
    
    /// <summary>
    /// Error occurred during consultation
    /// </summary>
    Error,
    
    /// <summary>
    /// Cancelled by caller agent
    /// </summary>
    Cancelled
}
```

---

## 4. Integration Points

### 4.1 Orchestrator Integration

```csharp
public interface IConsultationService
{
    /// <summary>
    /// Executes a complete consultation loop with the specialist
    /// </summary>
    Task<ConsultationResponse> RunConsultationLoopAsync(
        ConsultationRequest request,
        CancellationToken cancellationToken = default);
    
    /// <summary>
    /// Sends a message to an active consultation session
    /// </summary>
    Task<ConsultationMessage> SendMessageAsync(
        string sessionId,
        string content,
        ConsultationMessageMetadata? metadata = null);
    
    /// <summary>
    /// Terminates an active consultation early
    /// </summary>
    Task TerminateAsync(
        string sessionId,
        EarlyTerminationTrigger trigger,
        string? reason = null);
    
    /// <summary>
    /// Gets the current state of a consultation session
    /// </summary>
    ConsultationSession? GetSession(string sessionId);
}
```

### 4.2 ConsultSpecialistTool Interface

```csharp
public class ConsultSpecialistTool
{
    public static ToolDefinition Definition => new()
    {
        Type = "function",
        Function = new FunctionDefinition
        {
            Name = "consult_specialist",
            Description = "Request consultation from a specialist agent with deep expertise. Use when a task requires specialized knowledge beyond your capabilities.",
            Parameters = new
            {
                type = "object",
                properties = new
                {
                    taskDescription = new
                    {
                        type = "string",
                        description = "The specific question or task to consult on"
                    },
                    contextSummary = new
                    {
                        type = "string",
                        description = "Comprehensive overview of the issue context, relevant files, and background"
                    },
                    specialistDomain = new
                    {
                        type = "string",
                        description = "Optional domain hint (e.g., 'security', 'performance', 'architecture')"
                    }
                },
                required = new[] { "taskDescription", "contextSummary" }
            }
        }
    };
}
```

### 4.3 Error Propagation

```csharp
public class ConsultationException : Exception
{
    public ConsultationErrorType ErrorType { get; }
    public string? SessionId { get; }
    public ConsultationSession? PartialSession { get; }

    public ConsultationException(
        ConsultationErrorType errorType,
        string message,
        string? sessionId = null,
        ConsultationSession? partialSession = null)
        : base(message)
    {
        ErrorType = errorType;
        SessionId = sessionId;
        PartialSession = partialSession;
    }
}

public enum ConsultationErrorType
{
    SessionNotFound,
    SessionExpired,
    MaxTurnsExceeded,
    TimeoutExceeded,
    SpecialistUnavailable,
    InvalidResponse,
    ApiError,
    CancellationRequested
}
```

---

## 5. Logging & Tracing

### 5.1 Log Categories

| Category | Events | Level |
|----------|--------|-------|
| `Consultation.Session` | Start, end, terminate | Information |
| `Consultation.Message` | Each message exchange | Debug |
| `Consultation.Turn` | Turn boundaries, limits | Information |
| `Consultation.Error` | All error conditions | Error |
| `Consultation.Performance` | Timing, token usage | Information |

### 5.2 Trace Context

```csharp
public class ConsultationTraceContext
{
    public string TraceId { get; set; }
    public string SessionId { get; set; }
    public string CallerAgentId { get; set; }
    public string SpecialistModel { get; set; }
    public int CurrentTurn { get; set; }
    public DateTime StartedAt { get; set; }
}
```

---

## 6. Divide-and-Conquer Trust Model

### 6.1 Trust Principles

1. **No Re-validation**: Caller trusts specialist results without re-checking
2. **Isolation**: Consultation history is separate from main task context
3. **Attribution**: Results clearly marked as specialist recommendations
4. **Auditability**: Full message history preserved for debugging

### 6.2 Result Consumption Pattern

```
┌─────────────────────────────────────────────────────────────────┐
│                    CALLER AGENT WORKFLOW                        │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  1. Prepare consultation request                                 │
│     ├── taskDescription (specific question)                     │
│     ├── contextSummary (relevant files, background)             │
│     └── specialistDomain (optional hint)                        │
│                        ↓                                         │
│  2. Call consult_specialist tool                                │
│                        ↓                                         │
│  3. Receive ConsultationResponse                                │
│     ├── Findings (analysis text)                                │
│     ├── Recommendations (structured list)                      │
│     └── MessageHistory (full transcript)                        │
│                        ↓                                         │
│  4. Incorporate findings into main task                         │
│     └── NO re-validation of specialist analysis                 │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## 7. Configuration

### 7.1 appsettings.json Schema

```json
{
  "Consultation": {
    "MaxTotalTurns": 5,
    "MaxCallerFollowUps": 2,
    "TurnTimeoutSeconds": 60,
    "TotalTimeoutSeconds": 300,
    "EnableStructuredRecommendations": true,
    "CostThresholdPerConsultation": 2.00,
    "IsolationMode": "separate_history"
  }
}
```

---

## 8. Implementation Checklist

- [ ] Create `ConsultationMessage`, `ConsultationRequest`, `ConsultationResponse` models
- [ ] Create `ConsultationSession` and `ConsultationStatus` enum
- [ ] Create `ConsultationException` and `ConsultationErrorType`
- [ ] Define termination signals as constants in `AgentSentinels`
- [ ] Implement `IConsultationService` interface
- [ ] Implement `ConsultSpecialistTool` with proper schema
- [ ] Add logging categories for consultation events
- [ ] Add configuration section for consultation settings
- [ ] Unit tests for message parsing and termination logic
- [ ] Integration tests for full consultation flow

---

## 9. Related Documents

- [Specialist Consultation Architecture](./architecture-multi-agent-specialist-consultation.md)
- [ConsultSpecialistTool Interface Design](./issue-407-consult-specialist-tool-interface.md) — Issue #407
- [Orchestrator Integration](./issue-408-consultation-orchestrator-integration.md) — Issue #408
