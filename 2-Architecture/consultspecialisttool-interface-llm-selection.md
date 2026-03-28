# ConsultSpecialistTool Interface & LLM Selection

**Issue**: #407  
**Parent**: #368 (Specialist Consultation Feature)  
**Status**: Designed

---

## Overview

This document defines the `ConsultSpecialistTool` interface and the LLM selection strategy that ensures the specialist agent runs on a different model/vendor than the calling agent.

---

## 1. Tool Interface

### 1.1 Tool Definition

```csharp
public static class ConsultSpecialistTool
{
    public const string ToolName = "consult_specialist";
    
    public static ToolDefinition Definition => new()
    {
        Type = "function",
        Function = new FunctionDefinition
        {
            Name = ToolName,
            Description = @"Request consultation from a specialist agent with deep expertise in a specific domain.
Use this tool when a task requires specialized knowledge, analysis, or recommendations beyond your current capabilities.
The specialist will provide expert guidance without executing any actions - pure advisory role.

IMPORTANT: Results from the specialist can be trusted and incorporated directly without re-validation.",
            Parameters = new
            {
                type = "object",
                properties = new
                {
                    taskDescription = new
                    {
                        type = "string",
                        description = "The specific question, task, or problem to consult on. Be precise and clear."
                    },
                    contextSummary = new
                    {
                        type = "string",
                        description = "Comprehensive background information including relevant code snippets, file paths, error messages, and any other context that would help the specialist understand the situation."
                    },
                    specialistDomain = new
                    {
                        type = "string",
                        description = "Optional domain hint to guide specialist selection (e.g., 'security', 'performance', 'architecture', 'database', 'frontend'). If not provided, a general specialist will be selected."
                    }
                },
                required = new[] { "taskDescription", "contextSummary" }
            }
        }
    };
}
```

### 1.2 Tool Response Schema

The tool returns a structured `ConsultationResponse` object:

```json
{
  "success": true,
  "findings": "The specialist's analysis and findings...",
  "recommendations": [
    {
      "priority": "high",
      "category": "Security",
      "description": "Implement input validation",
      "actionItems": ["1. Add validation layer", "2. Add sanitization"]
    }
  ],
  "turnsUsed": 2,
  "specialistModel": "anthropic/claude-3-opus",
  "terminationReason": "consultation_complete"
}
```

---

## 2. LLM Selection Strategy

### 2.1 Integration with Existing Architecture

The existing `OpenRouterModelSelector` already implements vendor-differentiated model selection. The specialist selection will extend this pattern:

**Existing Architecture:**
- `OpenRouterModelSelector` (Abo.Core/Core/OpenRouterModelSelector.cs) already:
  - Selects Review, Capable, and Generic models with combinatorial optimization
  - Ensures different vendors for Review vs Capable models
  - Uses Artificial Analysis coding benchmarks
  - Persists selections to appsettings.json

**New SpecialistModelSelector** will:
- Accept the caller's model as input
- Select a specialist model from a DIFFERENT vendor
- Support domain hints for specialized models

### 2.2 SpecialistModelSelector Implementation

```csharp
public class SpecialistModelSelector
{
    private readonly IConfiguration _configuration;
    private readonly OpenRouterModelSelector _modelSelector;
    
    public SpecialistModelSelector(
        IConfiguration configuration,
        OpenRouterModelSelector modelSelector)
    {
        _configuration = configuration;
        _modelSelector = modelSelector;
    }
    
    /// <summary>
    /// Selects a specialist model that differs in vendor from the caller's model
    /// </summary>
    public string SelectSpecialistModel(
        string callerModel, 
        string? preferredDomain = null)
    {
        // Extract vendor from caller model
        var callerVendor = ExtractVendor(callerModel);
        
        // Get all capable models from configuration
        var capableModels = GetConfiguredCapableModels();
        
        // Filter to different vendor
        var eligibleModels = capableModels
            .Where(m => !ExtractVendor(m).Equals(callerVendor, StringComparison.OrdinalIgnoreCase))
            .ToList();
        
        // If domain hint provided, prioritize matching models
        if (!string.IsNullOrEmpty(preferredDomain))
        {
            var domainMatches = eligibleModels
                .Where(m => MatchesDomain(m, preferredDomain))
                .ToList();
            
            if (domainMatches.Any())
            {
                eligibleModels = domainMatches;
            }
        }
        
        // Select based on strategy
        var strategy = _configuration["Consultation:ModelSelectionStrategy"] ?? "random";
        
        return strategy switch
        {
            "cheapest" => SelectCheapest(eligibleModels),
            "round_robin" => SelectRoundRobin(eligibleModels),
            _ => SelectRandom(eligibleModels)
        };
    }
    
    private string ExtractVendor(string modelName)
    {
        // Model format: "vendor/model-name" (e.g., "anthropic/claude-3-opus")
        var parts = modelName.Split('/');
        return parts.Length > 1 ? parts[0] : "unknown";
    }
    
    private List<string> GetConfiguredCapableModels()
    {
        // Return all capable models including:
        // - Configured CapableModelName
        // - Configured ReviewModelName
        // - Additional specialist models from config
        var models = new List<string>();
        
        var capableName = _configuration["Config:CapableModelName"];
        var reviewName = _configuration["Config:ReviewModelName"];
        var additional = _configuration.GetSection("Consultation:SpecialistModels").Get<List<string>>();
        
        if (!string.IsNullOrEmpty(capableName)) models.Add(capableName);
        if (!string.IsNullOrEmpty(reviewName)) models.Add(reviewName);
        if (additional != null) models.AddRange(additional);
        
        return models;
    }
    
    private bool MatchesDomain(string model, string domain)
    {
        // Domain-model mapping (configurable)
        var domainMappings = _configuration.GetSection("Consultation:DomainMappings")
            .Get<Dictionary<string, string[]>>() 
            ?? new Dictionary<string, string[]>
            {
                ["security"] = { "claude", "gpt-4" },
                ["performance"] = { "claude", "gemini" },
                ["architecture"] = { "claude", "gpt-4" },
                ["database"] = { "claude", "gpt-4" },
                ["frontend"] = { "claude", "gpt-4" }
            };
        
        if (domainMappings.TryGetValue(domain.ToLower(), out var vendors))
        {
            return vendors.Any(v => model.Contains(v, StringComparison.OrdinalIgnoreCase));
        }
        
        return false;
    }
}
```

### 2.3 Vendor Isolation Matrix

| Caller Vendor | Eligible Specialist Vendors |
|---------------|----------------------------|
| OpenAI | Anthropic, Google, Mistral |
| Anthropic | OpenAI, Google, Mistral |
| Google | OpenAI, Anthropic |
| Mistral | OpenAI, Anthropic |

### 2.4 Configuration Additions

```json
{
  "Consultation": {
    "ModelSelectionStrategy": "random",
    "MaxFollowUps": 2,
    "SpecialistModels": [
      "anthropic/claude-3-opus",
      "openai/gpt-4-turbo",
      "google/gemini-pro-1.5"
    ],
    "DomainMappings": {
      "security": ["claude", "gpt-4"],
      "performance": ["claude", "gemini"],
      "architecture": ["claude", "gpt-4"]
    },
    "Triggers": {
      "MessageCountThreshold": 100,
      "CostThreshold": 0.80,
      "LoopPercentageThreshold": 0.90
    }
  }
}
```

---

## 3. System Prompt Generation

### 3.1 Specialist Role Personality

```csharp
public static class SpecialistSystemPrompt
{
    public static string Generate(
        string taskDescription, 
        string contextSummary,
        int maxFollowUps = 2)
    {
        return $@"
# SPECIALIST CONSULTANT

You are an expert consultant with deep knowledge and experience. You are known for being:
- Highly knowledgeable and thorough
- Friendly and approachable
- Clear in your explanations
- Practical in your recommendations

## YOUR TASK

{taskDescription}

## PROVIDED CONTEXT

{contextSummary}

## INSTRUCTIONS

1. **Analyze Carefully**: Study the task and context thoroughly before providing recommendations.

2. **Provide Expert Recommendations**: Share your knowledge with clear, actionable guidance.

3. **Follow-up Questions**: You may ask up to {maxFollowUps} follow-up questions if clarification would significantly improve your analysis. Indicate these clearly with ""[FOLLOW_UP: ...]""

4. **Structured Response**: When providing recommendations, use the following format:
   - **Priority**: High/Medium/Low
   - **Category**: e.g., Security, Performance, Architecture
   - **Description**: Clear explanation
   - **Action Items**: Numbered list of specific steps

5. **Completion Signal**: When you have provided your complete analysis, end your response with:
   [CONSULTATION_COMPLETE]

## IMPORTANT LIMITATIONS

- You have NO tools available. Provide analysis through natural language only.
- Do not execute any code or create any files.
- If you cannot provide confident recommendations, indicate this with [NEEDS_MORE_INFO].

## OUTPUT FORMAT

Your response should be well-structured using markdown for readability.
Include code examples where relevant (with proper syntax highlighting).
";
    }
}
```

### 3.2 Prompt Variables

| Variable | Source | Description |
|----------|--------|-------------|
| `taskDescription` | Caller agent | The specific question or task |
| `contextSummary` | Caller agent | Background, code, files, errors |
| `specialistDomain` | Optional hint | Domain for prompt tailoring |
| `maxFollowUps` | Configuration | Maximum follow-up questions allowed |

---

## 4. Conversation Length Thresholds

### 4.1 Trigger Conditions

Consultation should be suggested when:

```csharp
public class ConsultationTrigger
{
    private readonly ConsultationTriggerConfig _config;
    
    public ConsultationTrigger(IOptions<ConsultationTriggerConfig> config)
    {
        _config = config.Value;
    }
    
    public bool ShouldSuggestConsultation(
        AgentMetrics metrics)
    {
        return metrics.MessageCount >= _config.MessageCountThreshold
            || metrics.CostPerCall >= _config.CostThreshold
            || metrics.LoopIteration >= (metrics.MaxLoops * _config.LoopPercentageThreshold);
    }
    
    public string GetSuggestionMessage(int currentLoop, int maxLoops)
    {
        return $@"Approaching loop limit (iteration {currentLoop}/{maxLoops}).
    
Consider your options:
1. Complete the task now with your current progress
2. Use [summarize_task] to condense context and continue
3. Use [consult_specialist] for expert guidance on remaining work
    
What would you like to do?";
    }
}

public class ConsultationTriggerConfig
{
    public int MessageCountThreshold { get; set; } = 100;
    public decimal CostThreshold { get; set; } = 0.80m;
    public double LoopPercentageThreshold { get; set; } = 0.90;
}
```

### 4.2 Integration with Existing Logic

The consultation trigger should:
1. Reuse existing summarization trigger logic in Orchestrator
2. Add consultation suggestion as a non-blocking option
3. Allow agent to choose between continuing, summarizing, or consulting

---

## 5. Error Handling

### 5.1 Tool Errors

| Error Condition | Response |
|-----------------|----------|
| Specialist unavailable | Return error with retry suggestion |
| Consultation timeout | Return partial results if available |
| Invalid response format | Retry once, then return raw response |
| Max cost exceeded | Terminate with partial findings |

### 5.2 Error Response Format

```json
{
  "success": false,
  "error": {
    "type": "SpecialistUnavailable",
    "message": "No specialist model was available. Please try again later.",
    "canRetry": true
  },
  "partialResults": null
}
```

---

## 6. File Locations

| Component | Location |
|-----------|----------|
| ConsultSpecialistTool | `Abo.Core/Tools/ConsultSpecialistTool.cs` |
| SpecialistModelSelector | `Abo.Core/Core/SpecialistModelSelector.cs` |
| SpecialistSystemPrompt | `Abo.Core/Tools/SpecialistSystemPrompt.cs` |
| ConsultationTrigger | `Abo.Core/Core/ConsultationTrigger.cs` |
| ConsultationResponse | `Abo.Contracts/ConsultationResponse.cs` |
| AgentMetrics | `Abo.Core/Models/AgentMetrics.cs` |

---

## 7. Dependencies

- **Existing**: `OpenRouterModelSelector`, `IAboTool`, `IAgent`
- **Contracts**: `ToolDefinition`, `ToolCall`, `ChatCompletionRequest/Response`
- **NuGet**: Microsoft.Extensions.Configuration, Microsoft.Extensions.Options

---

## 8. Related Documents

- [Consultation Message Protocol & Termination Mechanism](./consultation-message-protocol-termination-mechanism.md) — Issue #406
- [Consultation Data Models & Orchestrator Integration](./issue-408-consultation-orchestrator-integration.md) — Issue #408
