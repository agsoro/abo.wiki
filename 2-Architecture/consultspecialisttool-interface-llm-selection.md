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
  "type": "object",
  "properties": {
    "success": {
      "type": "boolean",
      "description": "Whether the consultation completed successfully"
    },
    "findings": {
      "type": "string",
      "description": "The specialist's analysis and findings"
    },
    "recommendations": {
      "type": "array",
      "description": "Structured list of recommendations",
      "items": {
        "type": "object",
        "properties": {
          "priority": {
            "type": "string",
            "enum": ["high", "medium", "low"]
          },
          "category": {
            "type": "string"
          },
          "description": {
            "type": "string"
          },
          "actionItems": {
            "type": "array",
            "items": { "type": "string" }
          }
        }
      }
    },
    "turnsUsed": {
      "type": "integer"
    },
    "specialistModel": {
      "type": "string"
    },
    "terminationReason": {
      "type": "string"
    }
  }
}
```

---

## 2. LLM Selection Strategy

### 2.1 Requirements

1. **Different Vendor**: Specialist must use a different LLM vendor than the caller
2. **Capable Model**: Specialist requires a capable model for quality analysis
3. **Configurable**: Selection strategy should be configurable

### 2.2 Selection Algorithm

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
        
        // Get capable models (from configuration)
        var capableModels = _modelSelector.GetCapableModels();
        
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
        
        // Select based on strategy (random, round-robin, or cheapest)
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
    
    private bool MatchesDomain(string model, string domain)
    {
        // Domain-model mapping (configurable)
        var domainMappings = new Dictionary<string, string[]>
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
    public bool ShouldSuggestConsultation(
        AgentMetrics metrics,
        ConsultationTriggerConfig config)
    {
        return metrics.MessageCount >= config.MessageCountThreshold
            || metrics.CostPerCall >= config.CostThreshold
            || metrics.LoopIteration >= (metrics.MaxLoops * config.LoopPercentageThreshold);
    }
}

public class ConsultationTriggerConfig
{
    /// <summary>
    /// Suggest consultation when message count exceeds this threshold
    /// </summary>
    public int MessageCountThreshold { get; set; } = 100;
    
    /// <summary>
    /// Suggest consultation when cost per call exceeds this amount (USD)
    /// </summary>
    public decimal CostThreshold { get; set; } = 0.80m;
    
    /// <summary>
    /// Suggest consultation when loop iteration reaches this percentage of max
    /// </summary>
    public double LoopPercentageThreshold { get; set; } = 0.90;
}
```

### 4.2 Integration with Existing Logic

The consultation trigger should:
1. Reuse existing summarization trigger logic in Orchestrator
2. Add consultation suggestion as a non-blocking option
3. Allow agent to choose between continuing, summarizing, or consulting

```csharp
// In Orchestrator when warning threshold reached (90% of 200 = 180):
var warningMessage = new ChatMessage
{
    Role = "system",
    Content = $@"Approaching loop limit (iteration {currentLoop}/{maxLoops}).
    
Consider your options:
1. Complete the task now with your current progress
2. Use [summarize_task] to condense context and continue
3. Use [consult_specialist] for expert guidance on remaining work
    
What would you like to do?"
};
```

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

## 6. Related Documents

- [Consultation Message Protocol & Termination Mechanism](./consultation-message-protocol-termination-mechanism.md) — Issue #406
- [Consultation Data Models & Orchestrator Integration](./issue-408-consultation-orchestrator-integration.md) — Issue #408
