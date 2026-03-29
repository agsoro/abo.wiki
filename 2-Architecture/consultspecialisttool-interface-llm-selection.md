# ConsultSpecialistTool Interface & LLM Selection

**Issue**: #407  
**Parent**: #368 (Specialist Consultation Feature)  
**Status**: Implemented

---

## Overview

This document describes the `ConsultSpecialistTool` interface and the LLM selection strategy that ensures the specialist agent runs on a different model/vendor than the calling agent.

---

## 1. Implemented Components

### 1.1 Files Created

| Component | Location | Status |
|-----------|----------|--------|
| SpecialistModelSelector | `Abo.Core/Core/SpecialistModelSelector.cs` | ✅ Implemented |
| SpecialistSystemPrompt | `Abo.Core/Tools/SpecialistSystemPrompt.cs` | ✅ Implemented |
| ConsultationTrigger | `Abo.Core/Core/ConsultationTrigger.cs` | ✅ Implemented |
| AgentMetrics | `Abo.Core/Models/AgentMetrics.cs` | ✅ Implemented |
| ConsultSpecialistTool | `Abo.Core/Agents/ConsultSpecialistTool.cs` | ✅ Implemented (existing) |
| ConsultationSpecialistAgent | `Abo.Core/Agents/ConsultationSpecialistAgent.cs` | ✅ Implemented (existing) |
| ConsultationModels | `Abo.Core/Models/ConsultationModels.cs` | ✅ Implemented (existing) |

---

## 2. SpecialistModelSelector

**Location**: `Abo.Core/Core/SpecialistModelSelector.cs`

### 2.1 Key Features

- **Vendor Isolation**: Ensures specialist uses different vendor than caller
- **Domain-Aware Selection**: Supports domain hints for specialized models
- **Multiple Strategies**: Supports `vendor_isolation`, `cheapest`, `round_robin`, `domain_priority`
- **Configuration Integration**: Leverages existing `Config:CapableModelName`, `Config:ReviewModelName`, `Config:ModelName`

### 2.2 Vendor Isolation Matrix

| Caller Vendor | Eligible Specialist Vendors |
|---------------|----------------------------|
| OpenAI | Anthropic, Google, Mistral, Cohere |
| Anthropic | OpenAI, Google, Mistral, Cohere |
| Google | OpenAI, Anthropic, Mistral, Cohere |
| Mistral | OpenAI, Anthropic, Google, Cohere |
| Cohere | OpenAI, Anthropic, Google, Mistral |

### 2.3 Domain Mappings

```csharp
private static readonly Dictionary<string, (string[] Primary, string[] Fallback)> DomainMappings = new()
{
    ["architecture"] = (Primary: ["anthropic", "google"], Fallback: ["openai", "mistral"]),
    ["security"] = (Primary: ["anthropic", "openai"], Fallback: ["google", "mistral"]),
    ["performance"] = (Primary: ["google", "anthropic"], Fallback: ["openai", "mistral"]),
    ["database"] = (Primary: ["google", "openai"], Fallback: ["anthropic", "mistral"]),
    ["frontend"] = (Primary: ["anthropic", "openai"], Fallback: ["google", "mistral"]),
    ["backend"] = (Primary: ["openai", "google"], Fallback: ["anthropic", "mistral"]),
    ["devops"] = (Primary: ["google", "anthropic"], Fallback: ["openai", "mistral"]),
    ["testing"] = (Primary: ["openai", "anthropic"], Fallback: ["google", "mistral"]),
    ["implementation"] = (Primary: ["openai", "anthropic"], Fallback: ["google", "mistral"]),
    ["general"] = (Primary: ["anthropic", "google", "openai"], Fallback: ["mistral", "cohere"])
};
```

### 2.4 Usage Example

```csharp
var selector = new SpecialistModelSelector(logger, configuration);

// Select specialist model for a given caller model
var specialistModel = selector.SelectModel(
    callerModel: "anthropic/claude-3-sonnet",
    domain: "architecture"
);

// Validate selection
bool isValid = selector.IsValidSelection(specialistModel, callerModel);
```

---

## 3. SpecialistSystemPrompt

**Location**: `Abo.Core/Tools/SpecialistSystemPrompt.cs`

### 3.1 Key Features

- **Dynamic Prompt Generation**: Specialist generates its own system prompt based on task
- **Domain-Specific Guidance**: Includes expertise areas based on requested domain
- **Personality**: "Very special/nice specialist" - knowledgeable, friendly, clear, practical
- **Pure Advisory Role**: No tools available to specialist
- **Configurable Follow-ups**: Supports `Consultation:MaxFollowUps` configuration

### 3.2 Supported Domains

- `architecture` - Software architecture patterns, system design
- `security` - Authentication, encryption, vulnerabilities
- `performance` - Optimization, caching, profiling
- `database` - Schema design, indexing, query optimization
- `frontend` - UI/UX, state management, components
- `backend` - API design, business logic, microservices
- `devops` - CI/CD, containers, IaC
- `testing` - Test strategy, TDD, mocking
- `implementation` - Code patterns, refactoring
- `code_review` - Quality assessment, bug detection
- `debugging` - Root cause analysis, troubleshooting
- `planning` - Task breakdown, estimation
- `refactoring` - Code smell detection, pattern application
- `general` - General software engineering

### 3.3 Usage Example

```csharp
var promptGenerator = new SpecialistSystemPrompt(configuration);

var systemPrompt = promptGenerator.GenerateSystemPrompt(
    taskDescription: "Design a caching strategy for our API",
    contextSummary: "We have a REST API serving 10k req/min...",
    specialistDomain: "performance"
);
```

---

## 4. ConsultationTrigger

**Location**: `Abo.Core/Core/ConsultationTrigger.cs`

### 4.1 Default Thresholds

| Threshold | Default | Configuration Key |
|-----------|---------|-------------------|
| Message Count | 100 | `Consultation:Triggers:MessageCount` |
| Cost | $0.80 | `Consultation:Triggers:Cost` |
| Loop Percentage | 90% | `Consultation:Triggers:LoopPercentage` |
| Warning Percentage | 80% | `Consultation:Triggers:WarningPercentage` |
| Max Loops | 200 | `Consultation:Triggers:MaxLoops` |

### 4.2 Trigger Types

```csharp
public enum SuggestionType
{
    MessageCount,     // Message count threshold reached
    Cost,             // Cost threshold reached
    LoopPercentage,   // Loop percentage threshold reached
    LoopDetection,    // Repetitive behavior detected
    Manual            // Agent manually requested
}
```

### 4.3 Usage Example

```csharp
var trigger = new ConsultationTrigger(logger, configuration);

var metrics = new AgentMetrics
{
    MessageCount = 85,
    AccumulatedCost = 0.65,
    CurrentLoop = 180,
    LoopPercentage = 50.0
};

var result = trigger.Evaluate(metrics);

// Check if suggestion should be shown
if (result.ShouldSuggest)
{
    var message = trigger.GetSuggestionMessage(result);
    // Show suggestion to agent
}

// Get early warning before thresholds are reached
var warning = trigger.GetWarningMessage(metrics);
```

---

## 5. AgentMetrics

**Location**: `Abo.Core/Models/AgentMetrics.cs`

### 5.1 Tracked Metrics

- `MessageCount` - Total messages in conversation
- `AccumulatedCost` - Total cost in dollars
- `CurrentLoop` - Current loop iteration
- `LoopPercentage` - Percentage of repetitive responses (0-100)
- `TokenUsage` - Input/output tokens
- `ToolCallCount` - Number of tool calls
- `SummarizationCount` - Number of summarizations triggered

### 5.2 Loop Detection

The metrics class automatically detects loops by:
1. Recording recent responses (up to 5)
2. Normalizing content for comparison
3. Calculating percentage of identical consecutive responses

---

## 6. Configuration

### 6.1 Configuration Keys

```json
{
  "Consultation": {
    "ModelSelectionStrategy": "vendor_isolation",
    "MaxFollowUps": 2,
    "SpecialistModels": [
      "anthropic/claude-3-opus",
      "google/gemini-pro-1.5"
    ],
    "DomainMappings": {
      "architecture": ["anthropic", "google"],
      "security": ["anthropic", "openai"],
      "performance": ["google", "anthropic"]
    },
    "Triggers": {
      "MessageCount": 100,
      "Cost": 0.80,
      "LoopPercentage": 90.0,
      "WarningPercentage": 80.0,
      "MaxLoops": 200
    }
  }
}
```

### 6.2 Strategy Options

| Strategy | Description |
|---------|-------------|
| `vendor_isolation` | Default - ensures different vendor than caller |
| `cheapest` | Selects cheapest configured model |
| `round_robin` | Distributes across configured models |
| `domain_priority` | Prefers models optimized for the requested domain |

---

## 7. Integration with Existing Architecture

### 7.1 ConsultSpecialistTool (Existing)

The tool at `Abo.Core/Agents/ConsultSpecialistTool.cs` provides:

```csharp
public class ConsultSpecialistTool : IAboTool
{
    public string Name => "consult_specialist";
    
    public object ParametersSchema => new
    {
        taskDescription = "A detailed description of the task...",
        contextSummary = "A comprehensive summary of the broader context...",
        specialistDomain = "Optional domain/specialty hint..."
    };
    
    public async Task<string> ExecuteAsync(string argumentsJson)
    {
        // Creates ConsultationRequest
        // Calls IConsultationService.RunConsultationAsync
        // Returns formatted result with [SPECIALIST_CONSULTATION_COMPLETE]
    }
}
```

### 7.2 ConsultationSpecialistAgent (Existing)

The agent at `Abo.Core/Agents/ConsultationSpecialistAgent.cs` provides:

- Turn-based consultation protocol
- Termination signals ([CONSULTATION_COMPLETE], [CONCLUSION], [NEEDS_MORE_INFO])
- No tools - pure advisory role
- Domain-specific expertise

### 7.3 Orchestrator Integration (Existing)

The Orchestrator's `RunConsultationAsync` method handles:
- Specialist model selection
- Turn-based conversation loop
- Usage tracking and logging
- Termination signal detection
- Result aggregation

---

## 8. Acceptance Criteria Status

| Criteria | Status |
|----------|--------|
| Tool can be called by any role agent | ✅ Available via `consult_specialist` tool |
| Specialist runs on different LLM than caller | ✅ SpecialistModelSelector ensures vendor isolation |
| Specialist generates its own system prompt | ✅ SpecialistSystemPrompt.GenerateSystemPrompt() |
| No tools exposed to specialist agent | ✅ ConsultationSpecialistAgent returns empty tool definitions |

---

## 9. Related Documents

- [Consultation Message Protocol & Termination Mechanism](./consultation-message-protocol-termination-mechanism.md) — Issue #406
- [Consultation Data Models & Orchestrator Integration](./consultation-data-models-orchestrator-integration.md) — Issue #408
