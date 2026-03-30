# Directory Structure

The ABO solution is organized into focused projects with clear separation of concerns.

---

## Solution Layout

```
/Abo.sln
  /Abo.Pm/                    - Main Product Management backend
  /Abo.Core/                  - Shared contracts, connectors, and core services
  /Abo.Tests/                 - Unit and integration tests
  /Ideas/                     - Experimental / parked features
```

---

## `/Abo.Pm/` — Main Backend

```
/Abo.Pm/
  /Agents/                    - Agent implementations
    ManagerAgent.cs           - Project Lead / delegation agent
    SpecialistAgent.cs        - Role-based worker agent (dynamically instantiated)
  /Data/                      - Runtime data (not checked in)
    /Environments/
      environments.json       - Configured connector environments
    /Roles/                   - Role override definitions (optional)
    llm_traffic.jsonl         - LLM call/response log
    llm_consumption.jsonl     - Token/cost tracking
    users.json                - User data
  /Docs/                      - In-repo documentation artifacts
    wiki_schemas.json         - Wiki API schemas
    xpectolive-swagger.json   - XpectoLive API spec
  /Properties/                - Launch settings
  /Services/                  - Application background services
    CronjobAutoStartService.cs
    EnvironmentValidationService.cs
    StartupStatusService.cs
  /Tools/                     - IAboTool global tool implementations
    GetSystemTimeTool.cs
    StartIssueTool.cs
    ListActiveIssuesTool.cs
    GetEnvironmentsTool.cs
    GetOpenWorkTool.cs
  /wwwroot/                   - Static Web UI files
    index.html                - Chat UI
    /agents/                  - Agent/session overview
    /open-work/               - Open work dashboard
    /llm-traffic/             - LLM traffic viewer
    /llm-stats/               - LLM stats dashboard
  appsettings.json
  Program.cs                  - DI registration, Minimal API endpoints
```

---

## `/Abo.Core/` — Shared Library

```
/Abo.Core/
  /Agents/                    - IAgent interface
  /Contracts/
    /Models/                  - DTOs: IssueRecord, ProcessStepInfo, ToolDefinition, etc.
    /OpenAI/                  - OpenAI-compatible request/response schemas
  /Core/
    /Connectors/              - Connector interfaces and implementations
      IWorkspaceConnector.cs
      IWikiConnector.cs
      IIssueTrackerConnector.cs
      LocalWorkspaceConnector.cs
      HttpGetSecurityHelper.cs
      ConnectorEnvironment.cs
      FileSystemWikiConnector.cs
      FileSystemIssueTrackerConnector.cs
    AgentSentinels.cs         - Sentinel string constants for loop termination
    AgentSupervisor.cs        - LLM-based agent selection
    AvailableRoles.cs         - Hardcoded role definitions (authoritative)
    Orchestrator.cs           - Core agent loop runner
    SessionService.cs         - In-memory conversation history
    WorkflowEngine.cs         - Step/transition resolution
  /Integrations/
    /GitHub/                  - GitHubIssueTrackerConnector, GitHubWikiConnector
    /Mattermost/              - MattermostClient, MattermostListenerService
    /XpectoLive/              - XpectoLiveClient, XpectoLiveWikiClient
  /Models/                    - Shared model types (User, etc.)
  /Services/                  - Shared services (UserService)
  /Tools/
    /Connector/               - Connector tool implementations
      ReadFileTool.cs, WriteFileTool.cs, DeleteFileTool.cs
      ListDirTool.cs, MkDirTool.cs
      GitTool.cs, DotnetTool.cs, PythonTool.cs
      SearchRegexTool.cs, HttpGetTool.cs
      ListIssuesTool.cs, GetIssueTool.cs, CreateIssueTool.cs
      AddIssueCommentTool.cs
      GetWikiPageTool.cs, CreateWikiPageTool.cs
      UpdateWikiPageTool.cs, MoveWikiPageTool.cs
      SearchWikiTool.cs
    IAboTool.cs               - Tool interface
```

---

## `/Abo.Tests/` — Tests

```
/Abo.Tests/
  HttpGetToolTests.cs         - SSRF and security tests (98 tests)
  (additional test files)
```

---

## `/Ideas/` — Experimental

```
/Ideas/
  /Abo.Quiz/                  - Standalone quiz bot (parked; not part of Abo.Pm)
  /Abo.Workflow/              - BPMN workflow prototype (parked)
```

---

*See also: [Architecture Overview](./architecture-overview) | [Connectors](./architecture-connectors)*

---

| Property | Value |
|---|---|
| Last Updated | 2025-01-27 |
| Audience | Developers |
| Maintained By | Architecture Team |