# Release Notes v1.4

**Release Date:** 2025-02-15  
**Status:** Latest

---

## Table of Contents

- [New Features](#new-features)
- [Configuration Changes](#configuration-changes)
- [Architecture Updates](#architecture-updates)
- [How to Run](#how-to-run)
- [Migration Notes](#migration-notes)

---

## New Features

### Specialist Consultation System

- **Multi-agent consultation architecture** — Enables agents to request specialist input when handling complex tasks
  - `ConsultantAgent` — Advisory agent with no tools, runs on a different LLM than the caller
  - `ConsultSpecialistTool` — Tool for requesting specialist consultation
  - `ConsultationService` — Orchestration service for consultation loops
  - `ConsultationModels` — Data models for structured consultation requests and responses
  - `ConsultationTrigger` — Automatic threshold evaluation system for proactive nudging

- **Automatic nudging** — Agents are prompted to use consultation when conversations exceed configurable thresholds
  - Message count threshold (default: 50 loops)
  - Cost percentage threshold
  - Loop percentage threshold
  - Warning level threshold at 80%

- **LLM diversity selection** — Consultant runs on a different LLM vendor than the caller for perspective diversity
  - Automatic vendor detection and selection
  - `CapableModelName` configuration for selecting different model

- **Clear termination signals** — Standardized communication protocol for consultation completion
  - `[CONSULTATION_COMPLETE]` — Specialist has provided full analysis
  - `[NEEDS_MORE_INFO]` — Specialist requires clarification
  - `[CONCLUSION]` — Final recommendation provided
  - `[MAX_TURNS]` — Maximum turn limit reached
  - `[TIMEOUT]` — Turn timeout exceeded

- **Divide-and-conquer trust model** — Caller trusts specialist results without re-validation
  - Specialist operates on a capable model (different vendor)
  - Specialist receives comprehensive context from caller
  - Caller remains accountable for final implementation

---

## Configuration Changes

### New Configuration Section: `Consultation`

- `Enabled` (default: `true`) — Enable or disable the consultation system
- `MaxTotalTurns` (default: `5`) — Maximum number of turns in a consultation
- `MaxCallerFollowUps` (default: `2`) — Maximum follow-up questions allowed
- `TurnTimeoutSeconds` (default: `60`) — Timeout for each turn
- `TotalTimeoutSeconds` (default: `300`) — Total consultation timeout
- `CostThresholdPerConsultation` (default: `2.00`) — Maximum cost per consultation
- `ModelSelectionStrategy` (default: `random`) — Strategy for selecting specialist model

### New Configuration Section: `ConsultationTriggers`

- `MessageCountThreshold` (default: `100`) — Message count threshold for auto-suggestion
- `CostThreshold` (default: `0.80`) — Cost threshold per call
- `LoopPercentageThreshold` (default: `0.90`) — Loop percentage threshold (90% of max)
- `EnableAutoSuggestion` (default: `true`) — Enable automatic consultation suggestions

### New AppSettings Configuration

- `Config:NudgeSpecialistThreshold` (default: `50`) — Loop count threshold for triggering specialist consultation nudge
- `Config:CapableModelName` — Different LLM model name for consultant

### Example Configuration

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

---

## Architecture Updates

### New Components

- **ConsultSpecialistTool** — Tool enabling any agent to request specialist consultation
  - Parameters: `taskDescription`, `contextSummary`, `specialistDomain`
  - Located in `ConsultSpecialistTool.cs`

- **ConsultantAgent** — Advisory agent implementation
  - No tools attached (pure advisory role)
  - Generates own system prompt autonomously
  - Personality: "very special/nice specialist"

- **ConsultationService** — Orchestration service
  - `RunConsultationLoopAsync` — Executes consultation loop
  - `GetSession` — Retrieves session by ID
  - `TerminateAsync` — Early termination support

- **Data Models** — Structured models for consultation workflow
  - `ConsultationRequest` — Input model for consultation
  - `ConsultationResponse` — Output model with findings and recommendations
  - `ConsultationSession` — Session tracking model
  - `ConsultationMessage` — Message exchange format

### New Sentinel Patterns

- `AgentSentinels.ConsultationComplete` — `"[CONSULTATION_COMPLETE]"`
- `AgentSentinels.ConsultationNeedsMoreInfo` — `"[NEEDS_MORE_INFO]"`
- `AgentSentinels.ConsultationConclusion` — `"[CONCLUSION]"`
- `AgentSentinels.ConsultationFollowUp` — `"[FOLLOW_UP:"`

### Message Protocol

- **Message Exchange Format** — Standardized communication structure
  - `Role` — "caller" or "specialist"
  - `Content` — Message body
  - `TurnNumber` — Sequential turn count
  - `ConversationId` — Unique consultation ID
  - `Timestamp` — Message timestamp
  - `Metadata` — Optional message metadata

---

## How to Run

### Prerequisites

- ABO v1.4 or later installed
- At least two different LLM providers configured
- Sufficient API quotas for both primary and consultation models

### Running with Consultation Enabled

1. **Update configuration** — Add consultation settings to `appsettings.json`

2. **Configure capable model** — Set `Config:CapableModelName` to a model from a different vendor than your primary model

3. **Start the application** — The consultation system activates automatically

4. **Monitor consultations** — Check logs for consultation triggers and completions

### Triggering a Consultation Manually

Agents can request consultation via the `ConsultSpecialistTool`:

```
Use consult_specialist tool with:
- taskDescription: Description of the complex task
- contextSummary: Current state and context
- specialistDomain: (optional) Domain hint for model selection
```

### Viewing Consultation Sessions

- Active sessions visible in the dashboard
- Session logs available for completed consultations
- Termination reasons logged for analysis

---

## Migration Notes

### Upgrading from v1.3

- **Backward compatible** — No breaking changes to existing functionality
- **Consultation disabled by default for existing deployments** — Set `Consultation:Enabled` to `true` to activate
- **New configuration required** — Add consultation sections to `appsettings.json`
- **LLM provider requirement** — Ensure at least two different LLM vendors are configured for full benefit

### Configuration Migration

Add the following to your `appsettings.json`:

```json
{
  "Consultation": {
    "Enabled": true
  },
  "ConsultationTriggers": {
    "EnableAutoSuggestion": true
  }
}
```

### First-Time Setup

For new installations, consultation is enabled by default. No additional configuration is required unless you want to customize thresholds.

---

## Related Documentation

| Document | Description |
|----------|-------------|
| [Specialist Consultation Architecture](./architecture-multi-agent-specialist-consultation.md) | Detailed architecture documentation |
| [Message Protocol & Termination](./consultation-message-protocol-termination-mechanism.md) | Communication protocol specification |
| [ConsultSpecialistTool Interface](./consultspecialisttool-interface-llm-selection.md) | Tool interface and LLM selection |
| [Data Models & Orchestrator](./consultation-data-models-orchestrator-integration.md) | Data models integration |

---

| Property | Value |
|---|---|
| Audience | All Users |
| Maintained By | Release Team |
| Last Updated | 2025-02-15 |
