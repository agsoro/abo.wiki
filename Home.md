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

---

## 🌐 For Guests

Curious about what ABO does? Start here:

| Page | Purpose | Target Audience |
|------|---------|-----------------|
| **[About ABO](./about-abo)** | Overview, key features, security model | Guests |
| **[Architecture Overview](./2-Architecture/architecture-overview)** | High-level diagram, concepts | Guests |

---

## 👤 For End Users

If you're using ABO to manage your project, start here:

| Page | Purpose | Target Audience |
|------|---------|-----------------|
| **[Installation](./1-Getting-Started/setup-linux)** | Prerequisites, install steps | End Users |
| **[Configuration](./5-Configuration/configuration-appsettings)** | appsettings, secrets, environments | End Users |
| **[Usage Guide](./usage-guide)** | Basic operations, common workflows | End Users |
| **[Troubleshooting](./8-Troubleshooting/Home)** | FAQ, common issues | End Users |

---

## 👨‍💻 For Developers

Want to extend or integrate ABO? Start here:

| Page | Purpose | Target Audience |
|------|---------|-----------------|
| **[Architecture](./2-Architecture/architecture-overview)** | Agent loop, connectors, runtime data | Developers |
| **[Authentication Architecture](./2-Architecture/abo-authentication-architecture)** | Auth system, CEO initialization | Developers |
| **[Agents](./3-Agents/agents-overview)** | ManagerAgent, SpecialistAgent | Developers |
| **[Tools](./4-Tools/tools-overview)** | IAboTool pattern, all tools | Developers |
| **[Services](./6-Services/services-background)** | Background services, integrations | Developers |
| **[Workflows](./7-Workflows/workflows-overview)** | BPMN workflow phases | Developers |
| **[Roles Reference](./3-Agents/roles-reference)** | Per-role tool lists | Developers |
| **[Directory Structure](./2-Architecture/architecture-directory-structure)** | Code organization | Developers |

---

## 📦 Project Resources

| Page | Purpose | Target Audience |
|------|---------|-----------------|
| **[Roadmap](./roadmap)** | Project milestones, progress | All |
| **[Changelog](./changelog)** | Version history | All |
| **[Contributing](./contributing)** | Dev setup, PR guidelines | Developers |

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