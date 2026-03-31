# v1.4 (2025-02-10)

**Status:** latest

#### Added

- **Specialist Consultation System** — New multi-agent consultation architecture enabling agents to request specialist input
  - `ConsultantAgent` — Advisory agent with no tools, runs on different LLM than caller
  - `ConsultSpecialistTool` — Tool for requesting specialist consultation
  - `ConsultationService` — Orchestration service for consultation loops
  - `ConsultationModels` — Data models for structured consultation requests/responses
  - `ConsultationTrigger` — Automatic threshold evaluation system

#### Configuration

- `Config:NudgeSpecialistThreshold` (default: 50) — Loop count threshold for nudge
- `Config:CapableModelName` — Different LLM for consultant
- `Consultation:Triggers` — MessageCount, Cost, LoopPercentage thresholds
