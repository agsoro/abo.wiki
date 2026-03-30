# ABO – Agsoro Bot Orchestrator

[![Project Status](https://img.shields.io/badge/Project%20Status-Active-brightgreen)](https://github.com/agsoro/abo)
[![Version](https://img.shields.io/badge/Version-1.2.0-blue)](https://github.com/agsoro/abo/releases)
[![License](https://img.shields.io/badge/License-MIT-yellow)](LICENSE)

> **Last updated:** January 2025 | **Privacy-first AI orchestration for issue management**

---

## 🚀 Quick Navigation

| [Quickstart](./1-Getting-Started/quickstart) | [About ABO](./about-abo) | [Roadmap](./roadmap) | [Installation](#-for-end-users) | [Architecture](#-for-developers) |

---

## 📌 Root Level Pages

| Page | Purpose | Target Audience |
|------|---------|-----------------|
| **[Quickstart](./1-Getting-Started/quickstart)** | 5-step setup guide | End Users |
| **[Roadmap](./roadmap)** | Project milestones, progress | All |
| **[About ABO](./about-abo)** | Overview, key features, security model | Guests |
| **[Usage Guide](./usage-guide)** | Common operations and workflows | End Users |
| **[Changelog](./changelog)** | Version history | All |
| **[Contributing](./contributing)** | Dev setup, PR guidelines | Developers |

---

## 🌐 For Guests

Curious about what ABO does? Start here:

| Page | Purpose |
|------|---------|
| **[About ABO](./about-abo)** | Overview, key features, security model |
| **[Architecture Overview](./2-Architecture/architecture-overview)** | High-level diagram, concepts |
| **[Roadmap](./roadmap)** | Project direction and milestones |

---

## 👤 For End Users

If you're using ABO to manage your project, start here:

### Getting Started
| Page | Purpose |
|------|---------|
| **[Quickstart](./1-Getting-Started/quickstart)** | 5-step setup guide |
| **[Linux Setup](./1-Getting-Started/setup-linux)** | Full production setup on Ubuntu/Debian |
| **[Configuration](./5-Configuration/configuration-appsettings)** | appsettings, secrets, environments |

### Daily Operations
| Page | Purpose |
|------|---------|
| **[Usage Guide](./usage-guide)** | Common operations, workflows, best practices |
| **[Troubleshooting](./8-Troubleshooting/Home)** | FAQ, common issues, debugging |

---

## 👨‍💻 For Developers

Want to extend or integrate ABO? Start here:

### Architecture & Design
| Page | Purpose |
|------|---------|
| **[Architecture Overview](./2-Architecture/architecture-overview)** | Agent loop, connectors, runtime data |
| **[Directory Structure](./2-Architecture/architecture-directory-structure)** | Code organization |
| **[Runtime Data](./2-Architecture/architecture-runtime-data)** | Data files and storage |

### Core Components
| Page | Purpose |
|------|---------|
| **[Agents Overview](./3-Agents/agents-overview)** | ManagerAgent, SpecialistAgent, roles |
| **[Tools Overview](./4-Tools/tools-overview)** | IAboTool pattern, security model |
| **[Connector Tools](./4-Tools/tools-connector)** | Filesystem, shell, HTTP, issue tracker, wiki tools |
| **[Services](./6-Services/services-background)** | Background services, integrations |
| **[Workflows](./7-Workflows/workflows-overview)** | BPMN workflow phases |

### Reference
| Page | Purpose |
|------|---------|
| **[Roles Reference](./3-Agents/roles-reference)** | Per-role tool lists and system prompts |
| **[Web API](./2-Architecture/architecture-web-api)** | REST endpoint reference |
| **[Configuration Reference](./5-Configuration/configuration-appsettings)** | All configuration keys |

---

## 📦 Project Resources

| Page | Purpose | Audience |
|------|---------|----------|
| **[Roadmap](./roadmap)** | Project milestones, progress | All |
| **[Changelog](./changelog)** | Version history | All |
| **[Contributing](./contributing)** | Dev setup, PR guidelines | Developers |
| **[Testing Overview](./1-Getting-Started/testing-overview)** | Test suite structure | Developers |
| **[CI Configuration](./ci-configuration)** | Pipeline setup | Developers |

---

## 📂 Repository Layout

| Directory | Purpose |
|-----------|---------|
| `/Abo.Pm/` | Main backend: agents, API, services, tools |
| `/Abo.Core/` | Shared contracts, connectors, orchestrator |
| `/Abo.Tests/` | Unit and integration tests |
| `/Ideas/` | Experimental/parked features (Abo.Quiz, Abo.Workflow) |

---

## 🔗 Related Pages

| Section | Pages |
|---------|-------|
| Getting Started | [Home](./1-Getting-Started/Home), [Quickstart](./1-Getting-Started/quickstart), [Installation](./1-Getting-Started/setup-linux), [Testing](./1-Getting-Started/testing-overview) |
| Architecture | [Overview](./2-Architecture/architecture-overview), [Authentication](./2-Architecture/abo-authentication-architecture), [Connectors](./2-Architecture/architecture-connectors), [Agents](./3-Agents/agents-overview), [Tools](./4-Tools/tools-overview) |
| Configuration & Usage | [Configuration](./5-Configuration/configuration-appsettings), [Environments](./5-Configuration/configuration-environments), [Secrets](./5-Configuration/configuration-secrets), [Workflows](./7-Workflows/workflows-overview) |
| Support | [Troubleshooting](./8-Troubleshooting/Home), [Roadmap](./roadmap) |

---

## 🎯 What's New in v1.2

- Expanded troubleshooting documentation
- Improved error messages with actionable guidance
- Enhanced wiki navigation structure
- Integration test coverage expansion

*For repository-level entry points see the [README](https://github.com/agsoro/abo#readme). Non-documentation artifacts (`wiki_schemas.json`, `xpectolive-swagger.json`) remain in `/Abo.Pm/Docs/`.*

---

| Property | Value |
|---|---|
| Last Updated | 2025-01-27 |
| Audience | All |
| Maintained By | Documentation Team |