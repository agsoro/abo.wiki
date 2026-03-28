# ABO – Agsoro Bot Orchestrator Handbook

[![Project Status](https://img.shields.io/badge/Project%20Status-Active-brightgreen)](https://github.com/agsoro/abo)
[![Version](https://img.shields.io/badge/Version-1.0.0-blue)](https://github.com/agsoro/abo/releases)
[![License](https://img.shields.io/badge/License-MIT-yellow)](LICENSE)

> **Last updated:** January 2025

---

## Quick Links

[Quickstart Guide](1-Getting-Started/Home) | [Installation](1-Getting-Started/setup-linux) | [Architecture Overview](2-Architecture/architecture-overview) | [Roadmap](Roadmap)

---

## For End Users

If you're using ABO to manage your project, start here:

- [Installation Guide](1-Getting-Started/setup-linux)
- [Configuration](5-Configuration/configuration-appsettings)
- [Usage & Workflows](7-Workflows/workflows-overview)
- [Troubleshooting](8-Troubleshooting/Home)

---

## For Guests

Curious about what ABO does? Start here:

- [About ABO](about-abo)
- [Architecture Overview](2-Architecture/architecture-overview)
- [Security Model](2-Architecture/architecture-connectors#security)

---

## For Developers

Want to extend or integrate ABO? Start here:

- [Architecture Overview](2-Architecture/architecture-overview)
- [Agents System](3-Agents/agents-overview)
- [Tools Overview](4-Tools/tools-overview)
- [Services Overview](6-Services/services-background)
- [Workflows Overview](7-Workflows/workflows-overview)

---

## Project Resources

- [Changelog](changelog)
- [Roadmap](Roadmap)
- [Contributing](9-roadmap-roadmap-future#5-how-to-contribute)

---

## Appendix

### Repository Layout

| Directory | Purpose |
|---|---|
| `/Abo.Pm/` | Main backend: agents, API, services, tools |
| `/Abo.Core/` | Shared contracts, connectors, orchestrator |
| `/Abo.Tests/` | Unit and integration tests |
| `/Ideas/` | Experimental/parked features (Abo.Quiz, Abo.Workflow) |

### Related Pages

| Section | Pages |
|---------|-------|
| Getting Started | [Home](1-Getting-Started/Home), [Quickstart](1-Getting-Started/Home#quickstart), [Installation](1-Getting-Started/setup-linux) |
| Architecture | [Overview](2-Architecture/architecture-overview), [Agents](3-Agents/agents-overview), [Tools](4-Tools/tools-overview) |
| Configuration & Usage | [Configuration](5-Configuration/configuration-appsettings), [Workflows](7-Workflows/workflows-overview) |
| Support | [Troubleshooting](8-Troubleshooting/Home), [Roadmap](Roadmap), [Future Roadmap](9-roadmap-roadmap-future) |

---

*For repository-level entry points see the [README](https://github.com/agsoro/abo#readme). Non-documentation artifacts (`wiki_schemas.json`, `xpectolive-swagger.json`) remain in `/Abo.Pm/Docs/`.*
