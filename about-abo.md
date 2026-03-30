# About ABO

Welcome to **ABO (Agsoro Bot Orchestrator)** — a lightweight, privacy-first AI orchestration platform for automating issue management and project workflows.

ABO combines the power of multi-agent AI with a privacy-first design philosophy. Your data stays on your infrastructure, under your control, always.

---

## Table of Contents

- [Overview](#overview)
- [Security Model](#security-model)
- [Key Features](#key-features)
- [Architecture at a Glance](#architecture-at-a-glance)
- [Learn More](#learn-more)
- [Related Pages](#related-pages)

## Overview

### What is ABO?

ABO is a self-hosted AI orchestration platform that automates issue management and project workflows using specialized AI agents. Instead of relying on external cloud services for every task, ABO runs locally and connects to your existing tools — wiki, issue tracker, and team communication.

### Key Value Proposition

> **Privacy-first AI orchestration** — Leverage AI agents without sending sensitive data to external services.

ABO processes your issues, documentation, and workflows entirely within your environment. AI capabilities are handled through a configurable LLM endpoint of your choice, while all actual project data remains under your control.

### Use Cases

- **Issue Management Automation** — Auto-triage, prioritize, and route issues to the right team members
- **Project Workflow Orchestration** — Automate transitions between workflow states with intelligent validation
- **Team Productivity** — Reduce manual overhead by letting agents handle routine coordination tasks
- **Documentation Maintenance** — Keep your wiki and issue tracker synchronized automatically

---

## Security Model

### Privacy-First Architecture

ABO is built with privacy as a core principle, not an afterthought.

| Security Principle | Implementation |
|---|---|
| **Local Data Processing** | All issue and wiki data stays in your `/Data/` folder |
| **No External Transmission** | Data doesn't leave your environment by default |
| **SSRF Protection** | Connectors validate all URLs to prevent server-side request forgery |
| **Explicit Integrations** | Only connect to services you configure and approve |

### How Data Stays Local

1. **Connector Pattern** — ABO uses connector classes to interact with external systems (wiki, issue trackers). Connectors execute locally and only make outbound requests when specifically configured.
2. **Runtime Data Folder** — All working data, session state, and temporary files remain in the local `/Data/` directory.
3. **LLM Isolation** — The AI model processes text representations; actual file contents are only accessed by local tool execution.

### Security Best Practices

- **Keep credentials secure** — Use environment variables or a secrets manager for API keys
- **Validate connector URLs** — Always review URLs before allowing outbound connections
- **Restrict Mattermost access** — Limit which channels the bot listens to for commands
- **Regular updates** — Keep ABO updated to benefit from security patches

> [!IMPORTANT]
> ABO does not transmit your project data to external services automatically. All outbound network requests are initiated only through configured connectors and tools you enable.

---

## Key Features

### Multi-Agent Architecture
`[Architecture]`

ABO uses a **Supervisor-Worker pattern**. A ManagerAgent coordinates high-level planning while SpecialistAgents execute domain-specific tasks using tools scoped to their role.

### Local Tool Execution
`[Privacy]`

Agents perform actions through a **tool abstraction layer**. Tools operate on local files, your configured wiki, and issue tracker — never sending data elsewhere without explicit configuration.

### Issue Management Automation
`[Productivity]`

From creating issues to updating workflow states, ABO automates repetitive PM tasks. Agents can create sub-issues, update statuses, add labels, and maintain audit trails — all with proper authorization checks.

### Privacy Controls
`[Security]`

- No telemetry or analytics by default
- All data processing happens locally
- Configurable network allowlists
- Role-based tool access restrictions

---

## Architecture at a Glance

```
┌─────────────────────────────────────────────────────────────────┐
│                     AgentSupervisor                              │
│  (LLM-based agent selection)                                     │
└────────────────────────┬────────────────────────────────────────┘
                         │
         ┌───────────────┴───────────────┐
         ▼                               ▼
┌─────────────────┐           ┌─────────────────────┐
│  ManagerAgent  │           │   Mattermost Bot    │
│  (Coordinator)  │           │   (User Interface)  │
└────────┬────────┘           └─────────────────────┘
         │
         ▼
┌─────────────────────────────────────────────────────────────────┐
│                     SpecialistAgent                              │
│  (Role-based worker: Architect, Developer, QA, Release Eng.)    │
│                                                                     │
│  Tools: read_file, write_file, git, dotnet, python,              │
│         get_issue, update_issue, get_wiki_page, ...               │
└─────────────────────────────────────────────────────────────────┘
```

---

## Learn More

- **[Architecture Overview](2-Architecture/architecture-overview)** — Deep dive into agent loops, connectors, and runtime data structures
- **[Getting Started](1-Getting-Started/Home)** — Set up ABO on your infrastructure
- **[Tools Overview](4-Tools/tools-overview)** — Explore available automation tools and security model
- **[Workflows Overview](7-Workflows/workflows-overview)** — Understand the five-phase workflow system

---

## Related Pages

| Category | Page |
|----------|------|
| 🚀 Getting Started | [Quickstart](./1-Getting-Started/quickstart), [Installation](1-Getting-Started/setup-linux) |
| 🏗️ Architecture | [Architecture Overview](2-Architecture/architecture-overview), [Agents](3-Agents/agents-overview) |
| 📋 Workflows | [Workflows Overview](7-Workflows/workflows-overview), [Roles Reference](3-Agents/roles-reference) |
| 🔧 Configuration | [Configuration](5-Configuration/configuration-appsettings), [Environments](5-Configuration/configuration-environments) |

---

*See also: [Quickstart](./1-Getting-Started/quickstart) | [Installation](1-Getting-Started/setup-linux)*

---

| Property | Value |
|---|---|
| Last Updated | 2025-01-27 |
| Audience | All |
| Maintained By | Architecture Team |