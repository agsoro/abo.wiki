# Specialist Consultation Architecture

## Overview

This document outlines the architecture for a multi-agent consultation system where agents can delegate complex tasks to specialized agents running on different LLMs.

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

## Key Components

### 1. ConsultSpecialistTool

**Purpose**: Tool enabling any agent to request specialist consultation when a task is deemed complex.

**Interface Design**:
```csharp
// Tool Parameters Schema
{
    "type": "object",
    "properties": {
        "taskDescription": {
            "type": "string",
            "description": "The specific question or task to consult on"
        },
        "contextSummary": {
            "type": "string", 
            "description": "Comprehensive overview of the issue context, relevant files, and background"
        },
        "specialistDomain": {
            "type": "string",
            "description": "Optional domain hint for specialist (e.g., 'security', 'performance')"
        }
    },
    "required": ["taskDescription", "contextSummary"]
}
```

**Behavior**:
1. Caller prepares comprehensive issue overview
2. Calls `consult_specialist` tool
3. Specialist is spawned on different LLM
4. Consultation exchange occurs
5. Results returned to caller

### 2. Specialist Agent

**Characteristics**:
- Runs on a different LLM than caller (different vendor via `OpenRouterModelSelector`)
- Generates its own system prompt autonomously
- Has **no tools** - pure advisory/consultation role
- Personality: "very special/nice specialist"
- Can allow a few follow-up questions

**System Prompt Template**:
```
You are an expert consultant - highly knowledgeable, friendly, and helpful.
You provide thoughtful analysis and recommendations.

### YOUR TASK
{received taskDescription}

### CONTEXT
{provided contextSummary}

### INSTRUCTIONS
1. Analyze the task carefully
2. Provide your expert recommendations
3. If follow-up questions would help, indicate what additional information would be useful
4. Signal completion with [CONSULTATION_COMPLETE]

You have NO tools available. Provide your analysis through natural language response.
```

### 3. Communication Protocol

**Message Exchange Format**:
```csharp
public class ConsultationMessage
{
    public string Role { get; set; }           // "caller" or "specialist"
    public string Content { get; set; }          // The message body
    public int TurnNumber { get; set; }         // Sequential turn count
    public string ConversationId { get; set; }  // Unique consultation ID
    public DateTime Timestamp { get; set; }
}
```

**Turn Structure**:
1. **Turn 0**: Caller sends task + context to specialist
2. **Turn 1**: Specialist provides initial analysis
3. **Turn 2**: Caller can ask follow-up questions (optional, max 2)
4. **Turn 3-4**: Specialist responses
5. **Termination**: Specialist signals completion or max turns reached

### 4. Termination Mechanism

**Explicit Termination Signals**:

| Signal | Sender | Meaning |
|--------|--------|---------|
| `[CONSULTATION_COMPLETE]` | Specialist | Has provided full analysis, ready for caller to proceed |
| `[NEEDS_MORE_INFO]` | Specialist | Requires clarification before concluding |
| `[CONCLUSION]` | Specialist | Final recommendation provided |

**Automatic Termination**:
- Maximum turns: 5 (configurable)
- Timeout: 60 seconds per turn
- Cost threshold exceeded

**Termination Flow**:
```
Specialist has options:
├── Signal [CONSULTATION_COMPLETE] + recommendations → End
├── Ask follow-up question → Continue (max 2 follow-ups)
└── Max turns reached → Auto-terminate with current findings
```

### 5. Orchestrator Integration

**New Method**: `RunConsultationLoopAsync`

```csharp
public async Task<ConsultationResponse> RunConsultationLoopAsync(
    string taskDescription,
    string contextSummary,
    string? specialistDomain,
    string callerModel,
    string sessionId)
{
    // 1. Select specialist model (different vendor than caller)
    var specialistModel = SelectDifferentVendorModel(callerModel);
    
    // 2. Generate specialist system prompt
    var specialistSystemPrompt = GenerateSpecialistPrompt(taskDescription, contextSummary);
    
    // 3. Run consultation loop (isolated message history)
    var consultationHistory = new List<ConsultationMessage>();
    
    // 4. Track turns and enforce limits
    
    // 5. Return consultation response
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
    public string Findings { get; set; }
    public List<string> Recommendations { get; set; }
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
    Error
}
```

### 7. Sentinel Pattern

New sentinel in `AgentSentinels.cs`:
```csharp
/// <summary>
/// Prefix returned when a consultation completes successfully.
/// </summary>
public const string ConsultationComplete = "[CONSULTATION_COMPLETE]:";
```

### 8. Divide-and-Conquer Trust Model

**Principle**: Caller trusts specialist results without re-validation

**Caller Behavior After Consultation**:
1. Receive consultation results
2. Incorporate findings into main task solution
3. Proceed with implementation using specialist's guidance
4. NO re-validation of specialist's analysis

**Trust Assumptions**:
- Specialist operates on a capable model (different vendor)
- Specialist has comprehensive context provided by caller
- Specialist's advisory role means no direct code execution
- Caller remains accountable for final implementation

## LLM Selection Strategy

**Requirement**: Specialist must run on different LLM than caller

**Implementation**:
```csharp
private string SelectSpecialistModel(string callerModel)
{
    // Get current capable model (from OpenRouterModelSelector)
    var capableModel = _configuration["Config:CapableModelName"];
    
    // Ensure different vendor
    var callerVendor = callerModel.Split('/')[0];
    
    // Select from capable models with different vendor
    var eligibleModels = GetCapableModels()
        .Where(m => !m.Vendor.Equals(callerVendor, StringComparison.OrdinalIgnoreCase));
    
    return eligibleModels.FirstOrDefault() ?? capableModel;
}
```

## Conversation Length Threshold

**Trigger**: Agent nudged to use specialist when:
1. Message count exceeds threshold (default: 100)
2. Cost per call exceeds threshold (default: $0.80)
3. Loop iteration reaches 90% of max (180 of 200)

**Integration with Existing Logic**:
- Reuse existing summarization triggers
- Add consultation suggestion when triggers activate
- Make suggestion non-blocking (agent can choose to continue)

## Implementation Sub-Tasks

| ID | Title | Size |
|----|-------|------|
| #406 | Design consultation message protocol and termination mechanism | M |
| #407 | Design ConsultSpecialistTool interface and LLM selection | M |
| #408 | Design consultation data models and Orchestrator integration | M |

## Open Questions

1. Should specialist be random selection from a pool or task-specific?
2. How to handle specialist failures (retry, fallback, skip)?
3. Should consultation history be logged separately?
4. Maximum cost threshold per consultation?
