# Architecture Overview

The Agsoro Bot Orchestrator (ABO) is built on a **Controller-Worker** loop that ensures maximum data privacy and data sovereignty. It implements a "Native Orchestrator" pattern.

---

## Table of Contents

- [The Agent Loop](#the-agent-loop)
- [Lightweight Architecture (vs. MCP)](#lightweight-architecture-vs-mcp)
- [Data Privacy](#data-privacy)
- [Sentinel-Based Loop Termination](#sentinel-based-loop-termination)
- [Issue and Project Management](#issue-and-project-management)
- [External Integration Pattern](#external-integration-pattern)
- [Authentication Architecture](#authentication-architecture)

## The Agent Loop

The core orchestration loop ensures that the AI never has direct, uncontrolled access to internal data. All actions are mediated by the C# orchestrator:

1. **Intelligent Selection**: When a request comes in, the `AgentSupervisor` uses the LLM to analyze the intent and select the most appropriate specialized agent (e.g., `ManagerAgent`).
2. **Reasoning**: The selected agent provides its `SystemPrompt` and `ToolDefinitions`. The orchestrator sends a REST `POST` request to the AI endpoint. The model returns a "Tool Call" in JSON.
3. **Local Execution**: The C# orchestrator parses the JSON tool call and invokes the corresponding internal C# method.
4. **Synthesis**: The result is sent back to the AI model to generate a final, human-readable summary or action confirmation.

---

## Lightweight Architecture (vs. MCP)

ABO deliberately avoids the full MCP server/client overhead (Model Context Protocol) in favor of a simpler, lightweight architecture:

- Instead of managing external MCP servers, tools are defined directly in C#.
- Instead of complex transport protocols, ABO serializes its internal capabilities in the widely used standard JSON `tools` array format (compatible with OpenRouter, OpenAI, and most major models).
- This keeps the orchestrator extremely lightweight — only basic JSON serialization is required to expose private C# methods to the AI.

---

## Data Privacy

Since all tool executions run locally in C#, sensitive systems are never directly exposed to the AI service. The AI only sees the specific data provided during the reasoning and synthesis phases.

---

## Sentinel-Based Loop Termination

The agent loop uses sentinel string prefixes for clean termination without extra LLM round-trips:

- **`complete_task` sentinel** (`AgentSentinels.CompleteTaskResult` = `[COMPLETE_TASK_RESULT]:`):
  - `SpecialistAgent.HandleCompleteTaskAsync` returns the sentinel prefix + `resultNotes`.
  - `Orchestrator.RunAgentLoopAsync` detects this prefix and immediately returns `resultNotes` to the caller — **no extra LLM synthesis call**.
  - `resultNotes` are also persisted as an issue comment before the sentinel is returned.

- **`delegate_task` sentinel** (`[TERMINATE_MANAGER_LOOP]`):
  - `ManagerAgent.HandleDelegateTaskAsync` returns this prefix after the specialist completes.
  - The `Orchestrator` ends the manager's agent loop.

---

## Issue and Project Management

ABO integrates with GitHub as its issue and project tracker:

- **Issues** are tracked directly in GitHub (no local issue storage).
- **Project assignment** is driven by issue labels (e.g., `env: abo`, step IDs like `open`, `planned`, `work`, `review`, `check`).
- The `ManagerAgent` delegates work to `SpecialistAgent` instances via `delegate_task`.
- The current issue status is accessible via `GET /api/issues/{id}/status`.

---

## External Integration Pattern

When ABO interacts with external services (e.g., XpectoLive or Mattermost), HTTP infrastructure is strictly separated from AI tool execution:

- **`/Integrations/{Platform}`**: Typed HTTP clients (`XpectoLiveClient`, `MattermostClient`) handle authentication, retries, serialization, and API routing — no knowledge of AI or tool-calling schemas.
- **`/Tools/{Domain}`**: Lightweight C# plugins implementing `IAboTool`. These receive LLM arguments as JSON, request the needed client via DI, and convert responses into plain text for the LLM.

This pattern prevents LLM tools from being bloated with authentication and HTTP retry logic.

---

## Authentication Architecture

ABO implements a comprehensive authentication system with session-based token authentication and secure credential management:

- **[Authentication Overview](./abo-authentication-architecture)** - Core AuthService vs API authentication, CEO initialization flow
- **[AuthService Architecture](./authservice-architecture)** - Core authentication infrastructure, models, and services
- **[Auth API Architecture](./auth-api-architecture)** - API endpoints, DTOs, and configuration
- **[Auth API Endpoints (Issue #410)](./auth-api-endpoints-issue-410)** - Implementation details and sub-issues
- **[HTTP Context Authentication Extension](./architecture-httpcontext-authentication-extension)** - HttpContext extension for Bearer token validation

---

*See also: [Connectors](./architecture-connectors) | [Runtime Data](./architecture-runtime-data) | [Web API](./architecture-web-api) | [Directory Structure](./architecture-directory-structure)*

---

| Property | Value |
|---|---|
| Last Updated | 2025-01-27 |
| Audience | Developers |
| Maintained By | Architecture Team |