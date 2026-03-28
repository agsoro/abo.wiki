# Consultation Data Models & Orchestrator Integration

**Issue**: #408  
**Parent**: #368 (Specialist Consultation Feature)  
**Status**: Designed

---

## Overview

This document defines the data models, orchestrator integration patterns, and sentinel mechanisms needed to support specialist consultations within the existing agent infrastructure.

---

## 1. Complete Data Model Definitions

### 1.1 Core Consultation Models

```csharp
namespace Abo.Core.Models.Consultation;

#region Messages

/// <summary>
/// Represents a single message in a consultation conversation.
/// </summary>
public class ConsultationMessage
{
    /// <summary>
    /// Sender role: "caller" or "specialist"
    /// </summary>
    public string Role { get; set; }
    
    /// <summary>
    /// The message content (supports markdown, code blocks)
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

/// <summary>
/// Metadata for consultation messages
/// </summary>
public class ConsultationMessageMetadata
{
    public string MessageType { get; set; }  // "task", "response", "clarification"
    public List<StructuredRecommendation>? Recommendations { get; set; }
    public string? CodeLanguage { get; set; }
    public bool ContainsFollowUpQuestions { get; set; }
}

/// <summary>
/// Structured recommendation from specialist
/// </summary>
public class StructuredRecommendation
{
    public string Priority { get; set; }  // "high", "medium", "low"
    public string Category { get; set; }   // "implementation", "security", "performance"
    public string Description { get; set; }
    public List<string>? ActionItems { get; set; }
}

#endregion

#region Request/Response

/// <summary>
/// Request to start a specialist consultation
/// </summary>
public class ConsultationRequest
{
    public string TaskDescription { get; set; }
    public string ContextSummary { get; set; }
    public string? SpecialistDomain { get; set; }
    public string CallerModel { get; set; }
    public string SessionId { get; set; }
    public int MaxTurns { get; set; } = 5;
    public ConsultationTimeoutConfig? TimeoutConfig { get; set; }
}

/// <summary>
/// Response from a completed consultation
/// </summary>
public class ConsultationResponse
{
    public bool Success { get; set; }
    public string Findings { get; set; }
    public List<StructuredRecommendation> Recommendations { get; set; }
    public int TurnsUsed { get; set; }
    public string SpecialistModel { get; set; }
    public bool WasCompleted { get; set; }
    public string TerminationReason { get; set; }
    public List<ConsultationMessage> MessageHistory { get; set; }
    public ConsultationErrorInfo? Error { get; set; }
}

#endregion

#region Session

/// <summary>
/// Represents an active consultation session
/// </summary>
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

/// <summary>
/// Status of a consultation session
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

#region Configuration

/// <summary>
/// Timeout configuration for consultations
/// </summary>
public class ConsultationTimeoutConfig
{
    public int TurnTimeoutSeconds { get; set; } = 60;
    public int TotalTimeoutSeconds { get; set; } = 300;
    public bool AutoTerminateOnTimeout { get; set; } = true;
}

/// <summary>
/// Early termination trigger types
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

#region Error

/// <summary>
/// Error information for failed consultations
/// </summary>
public class ConsultationErrorInfo
{
    public ConsultationErrorType ErrorType { get; set; }
    public string Message { get; set; }
    public bool CanRetry { get; set; }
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

#endregion
```

---

## 2. Orchestrator Integration

### 2.1 New Service Interface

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
    /// Gets the current state of a consultation session
    /// </summary>
    ConsultationSession? GetSession(string sessionId);
    
    /// <summary>
    /// Terminates an active consultation early
    /// </summary>
    Task TerminateAsync(
        string sessionId,
        EarlyTerminationTrigger trigger,
        string? reason = null);
}
```

### 2.2 Consultation Loop Implementation

```csharp
public class ConsultationService : IConsultationService
{
    private readonly IAgentSupervisor _supervisor;
    private readonly ILLMClient _llmClient;
    private readonly SpecialistModelSelector _modelSelector;
    private readonly ILogger<ConsultationService> _logger;
    private readonly ConsultationSettings _settings;
    
    // Session storage
    private readonly ConcurrentDictionary<string, ConsultationSession> _sessions = new();
    
    public async Task<ConsultationResponse> RunConsultationLoopAsync(
        ConsultationRequest request,
        CancellationToken cancellationToken = default)
    {
        var session = CreateSession(request);
        var messages = new List<ConsultationMessage>();
        
        try
        {
            // 1. Select specialist model (different vendor)
            var specialistModel = _modelSelector.SelectSpecialistModel(
                request.CallerModel,
                request.SpecialistDomain);
            
            session.SpecialistModel = specialistModel;
            
            // 2. Generate specialist system prompt
            var systemPrompt = SpecialistSystemPrompt.Generate(
                request.TaskDescription,
                request.ContextSummary,
                _settings.MaxCallerFollowUps);
            
            // 3. Run consultation loop
            var currentTurn = 0;
            var callerFollowUps = 0;
            var specialistResponses = 0;
            
            while (currentTurn < request.MaxTurns && 
                   session.Status == ConsultationStatus.Active)
            {
                cancellationToken.ThrowIfCancellationRequested();
                
                if (currentTurn == 0)
                {
                    // Turn 0: Initial task from caller
                    messages.Add(new ConsultationMessage
                    {
                        Role = "caller",
                        Content = $"Please consult on the following task:\n\n{request.TaskDescription}",
                        TurnNumber = currentTurn,
                        ConversationId = session.SessionId,
                        Timestamp = DateTime.UtcNow,
                        Metadata = new ConsultationMessageMetadata { MessageType = "task" }
                    });
                }
                else
                {
                    // Subsequent turns: Check for follow-ups
                    var lastMessage = messages.LastOrDefault();
                    if (lastMessage?.Metadata?.ContainsFollowUpQuestions == true && 
                        callerFollowUps < _settings.MaxCallerFollowUps)
                    {
                        // Caller sends follow-up question (would be injected by orchestrator)
                        messages.Add(new ConsultationMessage
                        {
                            Role = "caller",
                            Content = "[FOLLOW_UP_QUESTION_PLACEHOLDER]",
                            TurnNumber = currentTurn,
                            ConversationId = session.SessionId,
                            Timestamp = DateTime.UtcNow,
                            Metadata = new ConsultationMessageMetadata { MessageType = "clarification" }
                        });
                        callerFollowUps++;
                    }
                }
                
                // 4. Call specialist LLM
                var response = await CallSpecialistAsync(
                    specialistModel,
                    systemPrompt,
                    messages,
                    cancellationToken);
                
                specialistResponses++;
                
                // 5. Parse response and check for termination signal
                var responseMessage = ParseSpecialistResponse(
                    response,
                    session.SessionId,
                    currentTurn);
                
                messages.Add(responseMessage);
                
                // 6. Check for termination
                if (responseMessage.Content.Contains("[CONSULTATION_COMPLETE]"))
                {
                    session.Status = ConsultationStatus.Completed;
                    session.TerminationSignal = "[CONSULTATION_COMPLETE]";
                    break;
                }
                
                if (responseMessage.Metadata?.ContainsFollowUpQuestions == true &&
                    callerFollowUps >= _settings.MaxCallerFollowUps)
                {
                    // Caller exhausted follow-up limit, terminate
                    session.Status = ConsultationStatus.Completed;
                    session.TerminationSignal = "[MAX_FOLLOW_UPS]";
                    break;
                }
                
                currentTurn++;
            }
            
            // Check turn limit
            if (session.Status == ConsultationStatus.Active && currentTurn >= request.MaxTurns)
            {
                session.Status = ConsultationStatus.MaxTurnsReached;
                session.TerminationSignal = "[MAX_TURNS]";
            }
            
            // 7. Build response
            return BuildResponse(session, messages, specialistResponses);
        }
        catch (OperationCanceledException)
        {
            session.Status = ConsultationStatus.Cancelled;
            throw;
        }
        catch (Exception ex)
        {
            session.Status = ConsultationStatus.Error;
            _logger.LogError(ex, "Consultation failed for session {SessionId}", session.SessionId);
            return BuildErrorResponse(session, ex);
        }
        finally
        {
            session.Messages = messages;
            _sessions[session.SessionId] = session;
        }
    }
    
    private ConsultationSession CreateSession(ConsultationRequest request)
    {
        return new ConsultationSession
        {
            SessionId = request.SessionId ?? Guid.NewGuid().ToString(),
            StartedAt = DateTime.UtcNow,
            Status = ConsultationStatus.Active,
            CurrentTurn = 0
        };
    }
    
    private async Task<string> CallSpecialistAsync(
        string model,
        string systemPrompt,
        List<ConsultationMessage> history,
        CancellationToken cancellationToken)
    {
        // Convert consultation messages to ChatMessages for LLM call
        var llmMessages = new List<ChatMessage>
        {
            new ChatMessage { Role = "system", Content = systemPrompt }
        };
        
        llmMessages.AddRange(history.Select(m => new ChatMessage
        {
            Role = m.Role,
            Content = m.Content
        }));
        
        var request = new ChatCompletionRequest
        {
            Model = model,
            Messages = llmMessages,
            MaxTokens = 4000
        };
        
        var response = await _llmClient.CompleteAsync(request, cancellationToken);
        return response.Choices.FirstOrDefault()?.Message.Content ?? string.Empty;
    }
    
    private ConsultationMessage ParseSpecialistResponse(
        string content,
        string conversationId,
        int turnNumber)
    {
        var containsFollowUp = content.Contains("[FOLLOW_UP:");
        
        return new ConsultationMessage
        {
            Role = "specialist",
            Content = content,
            TurnNumber = turnNumber,
            ConversationId = conversationId,
            Timestamp = DateTime.UtcNow,
            Metadata = new ConsultationMessageMetadata
            {
                MessageType = "response",
                ContainsFollowUpQuestions = containsFollowUp
            }
        };
    }
    
    private ConsultationResponse BuildResponse(
        ConsultationSession session,
        List<ConsultationMessage> messages,
        int specialistResponses)
    {
        var specialistMessages = messages.Where(m => m.Role == "specialist").ToList();
        var allFindings = string.Join("\n\n---\n\n", 
            specialistMessages.Select(m => m.Content));
        
        return new ConsultationResponse
        {
            Success = true,
            Findings = allFindings,
            Recommendations = ExtractRecommendations(specialistMessages),
            TurnsUsed = messages.Count,
            SpecialistModel = session.SpecialistModel,
            WasCompleted = session.Status == ConsultationStatus.Completed,
            TerminationReason = session.TerminationSignal ?? 
                session.Status.ToString(),
            MessageHistory = messages
        };
    }
    
    private List<StructuredRecommendation> ExtractRecommendations(
        List<ConsultationMessage> specialistMessages)
    {
        // Parse structured recommendations from specialist responses
        // This would use regex or LLM-based extraction
        var recommendations = new List<StructuredRecommendation>();
        
        foreach (var message in specialistMessages)
        {
            // Extract markdown-formatted recommendations
            recommendations.AddRange(ParseRecommendationsFromMarkdown(message.Content));
        }
        
        return recommendations;
    }
}
```

### 2.3 Session Isolation Pattern

The consultation must maintain **separate message history** from the main task:

```csharp
public class ConsultationService
{
    // Isolated session storage - NOT shared with main task history
    private readonly ConcurrentDictionary<string, ConsultationSession> _consultationSessions = new();
    
    public ConsultationSession? GetSession(string sessionId)
    {
        return _consultationSessions.TryGetValue(sessionId, out var session) 
            ? session 
            : null;
    }
}
```

**Key Principle**: Consultation messages are stored in `_consultationSessions`, NOT in `SessionService.GetHistory()`. This prevents context pollution of the main task conversation.

---

## 3. Sentinel Pattern

### 3.1 AgentSentinels Extension

```csharp
public static class AgentSentinels
{
    // Existing sentinels...
    public const string CompleteTaskResult = "[COMPLETE_TASK_RESULT]:";
    public const string PostponeTaskResult = "[POSTPONE_TASK_RESULT]:";
    public const string SummarizeTask = "[SUMMARIZE_TASK]:";
    
    // Consultation sentinels (NEW)
    public const string ConsultationComplete = "[CONSULTATION_COMPLETE]";
    public const string ConsultationNeedsMoreInfo = "[NEEDS_MORE_INFO]";
    public const string ConsultationConclusion = "[CONCLUSION]";
    public const string ConsultationFollowUp = "[FOLLOW_UP:";
    
    // Sentinel patterns for detection
    public static readonly string[] ConsultationTerminationPatterns = new[]
    {
        ConsultationComplete,
        ConsultationNeedsMoreInfo,
        ConsultationConclusion,
        "[MAX_TURNS_REACHED]",
        "[TIMEOUT]"
    };
}
```

### 3.2 Sentinel Detection in Orchestrator

```csharp
public class Orchestrator
{
    private bool IsConsultationTerminationSignal(string content)
    {
        return AgentSentinels.ConsultationTerminationPatterns
            .Any(pattern => content.Contains(pattern));
    }
    
    private ConsultationResponse? ParseConsultationResult(string content)
    {
        // Extract consultation result from tool response
        if (content.Contains("[CONSULTATION_RESULT]:"))
        {
            var jsonStart = content.IndexOf("{");
            var jsonEnd = content.LastIndexOf("}") + 1;
            if (jsonStart >= 0 && jsonEnd > jsonStart)
            {
                var json = content.Substring(jsonStart, jsonEnd - jsonStart);
                return JsonSerializer.Deserialize<ConsultationResponse>(json);
            }
        }
        return null;
    }
}
```

### 3.3 Tool Result Sentinel Format

```csharp
public class ConsultSpecialistTool
{
    public static string FormatResult(ConsultationResponse response)
    {
        var json = JsonSerializer.Serialize(response, new JsonSerializerOptions
        {
            WriteIndented = true
        });
        
        return $@"
[CONSULTATION_RESULT]:
{json}

{Specialist guidance has been provided above. You may proceed with implementation using these recommendations without re-validation.}
";
    }
}
```

---

## 4. Trust Model Implementation

### 4.1 Divide-and-Conquer Trust Contract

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

### 4.2 Usage in Caller Agent

```
After calling consult_specialist and receiving results:

The caller should:
1. Read and understand the specialist's findings
2. Incorporate recommendations into the solution
3. Implement using specialist's guidance
4. Do NOT re-validate the specialist's analysis

Rationale: Specialist runs on a different, capable LLM.
Trust but verify is NOT required - the different vendor ensures
independence of analysis.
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
    "ModelSelectionStrategy": "random",
    "EnableStructuredRecommendations": true
  },
  "ConsultationTriggers": {
    "MessageCountThreshold": 100,
    "CostThreshold": 0.80,
    "LoopPercentageThreshold": 0.90,
    "EnableAutoSuggestion": true
  }
}
```

---

## 6. Integration Checklist

### Orchestrator Changes
- [ ] Add `ConsultationService` to DI container
- [ ] Add `ConsultSpecialistTool` to available tools
- [ ] Modify warning threshold message to include consultation option
- [ ] Add session isolation for consultation history

### SessionService Changes
- [ ] No changes required - consultation uses separate storage

### AgentSentinels
- [ ] Add consultation sentinel constants
- [ ] Add termination pattern array
- [ ] Add sentinel detection method

### Logging
- [ ] Add `Consultation.Session` category
- [ ] Add `Consultation.Message` category
- [ ] Add `Consultation.Performance` category

---

## 7. Related Documents

- [Consultation Message Protocol & Termination Mechanism](./consultation-message-protocol-termination-mechanism.md) — Issue #406
- [ConsultSpecialistTool Interface & LLM Selection](./consultspecialisttool-interface-llm-selection.md) — Issue #407
