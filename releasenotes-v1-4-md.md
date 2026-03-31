# Release Notes v1.4

> **Release Date:** 2025-02-15  
> **Status:** latest

---

## Added

- **Specialist Consultation System** — New multi-agent consultation architecture enabling agents to request specialist input
  - `ConsultantAgent` — Advisory agent with no tools, runs on different LLM than caller
  - `ConsultSpecialistTool` — Tool for requesting specialist consultation
  - `ConsultationService` — Orchestration service for consultation loops
  - `ConsultationModels` — Data models for structured consultation requests and responses
  - `ConsultationTrigger` — Automatic threshold evaluation system for proactive nudging

## Configuration Added

- `Config:NudgeSpecialistThreshold` (default: 50) — Loop count threshold for triggering specialist consultation nudge
- `Config:CapableModelName` — Different LLM model name for consultant (provides perspective diversity)
- `Consultation:Triggers` — Configurable threshold settings for automatic consultation suggestions
  - `MessageCount` — Message count threshold
  - `Cost` — Cost percentage threshold
  - `LoopPercentage` — Loop percentage threshold
  - `WarningPercentage` — Warning level threshold (80%)
  - `MaxLoops` — Maximum allowed loops

## Key Features

- **Automatic nudging** — Agents prompted to use consultation when conversations exceed threshold
- **Different LLM selection** — Consultant runs on different vendor than caller for perspective diversity
- **Clear termination signals** — `[CONSULTATION_COMPLETE]`, `[NEEDS_MORE_INFO]`, `[CONCLUSION]`
- **Divide-and-conquer trust model** — Caller trusts specialist results without re-validation

---

| Property | Value |
|---|---|
| Audience | All |
| Maintained By | Release Team |
