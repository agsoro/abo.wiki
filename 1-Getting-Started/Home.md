# Getting Started

Welcome to ABO! This section covers everything you need to get up and running.

---

## Table of Contents

- [Quick Links](#quick-links)
- [Prerequisites](#prerequisites)
- [Installation Guides](#installation-guides)
- [Next Steps](#next-steps)

## Quick Links

- **[Quickstart](quickstart)** — Get up and running in under 10 minutes
- **[Linux Setup](setup-linux)** — Full production installation on Ubuntu/Debian
- **[Testing Overview](testing-overview)** — Test suite structure and execution

---

## Prerequisites

Before using ABO, ensure you have the following installed:

| Tool | Version | Purpose |
|------|---------|---------|
| .NET SDK | 9.0+ | Build and run the application |
| Git | Latest stable | Version control |
| Text editor | Any | VS Code recommended |
| Linux environment | Ubuntu/Debian | For production deployments |

> 🔧 **Tip:** Run `dotnet --version` in your terminal to verify .NET is installed.

---

## Installation Guides

### Quickstart (All Platforms)
The **[Quickstart](quickstart)** guide provides a 5-step process to get ABO running on any platform in under 10 minutes.

### Linux Production Setup
For production deployments on Ubuntu/Debian, follow the **[Linux Setup Guide](setup-linux)**. This includes:
- Installing .NET 9 SDK
- Setting up pyenv for Python management (no sudo required)
- Configuring environments.json for Linux
- Running ABO as a service

### Configuration
After installation, configure your environment:
- **[Environments](../5-Configuration/configuration-environments)** — Map directories to issue trackers and wikis
- **[Secrets](../5-Configuration/configuration-secrets)** — Secure credential management
- **[appsettings](../5-Configuration/configuration-appsettings)** — LLM and application settings

---

## Next Steps

Once ABO is running, explore these resources:

### For End Users
1. **[Usage Guide](../usage-guide)** — Common operations and workflows
2. **[Troubleshooting](../8-Troubleshooting/Home)** — FAQ and common issues
3. **[Configuration Guide](../5-Configuration/configuration-appsettings)** — Advanced configuration

### For Developers
1. **[Architecture Overview](../2-Architecture/architecture-overview)** — Understand the agent system
2. **[Agents Overview](../3-Agents/agents-overview)** — Learn about ManagerAgent and SpecialistAgent
3. **[Tools Overview](../4-Tools/tools-overview)** — Explore available automation tools
4. **[Contributing](../contributing)** — Development setup and PR guidelines

---

*For general configuration, see [Configuration](../5-Configuration/configuration-appsettings)*

---

*See also: [Quickstart](quickstart) | [Configuration](../5-Configuration/configuration-appsettings)*

---

| Property | Value |
|---|---|
| Last Updated | 2025-01-27 |
| Audience | All |
| Maintained By | Documentation Team |