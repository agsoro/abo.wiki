# Workflows – Overview

ABO uses a code-based workflow engine (`WorkflowEngine.cs`) to route issues through distinct phases. Each phase requires a specific role.

---

## Table of Contents

- [Workflow Phases](#workflow-phases)
- [Triage Flow](#triage-flow)
- [Release Planning Flow](#release-planning-flow)
- [Plan Flow](#plan-flow)
- [Dev Flow](#dev-flow)
- [QA Flow](#qa-flow)
- [Release Flow](#release-flow)
- [Special States](#special-states)
- [Issue Priority Queue](#issue-priority-queue)
- [Release Completion Alert](#release-completion-alert)

## Workflow Phases

| # | Phase | Role | Start State | Description |
|---|-------|------|-------------|-------------|
| 1 | **Triage** | Product Manager | `open` | Validates and standardizes new requests |
| 2 | **Release Planning** | Release Planner | `planned` | Assigns issues to release buckets |
| 3 | **Plan** | Software Architect | `planned` | Outlines technical solution |
| 4 | **Dev** | Developer | `work` | Implements the solution |
| 5 | **QA** | QA Engineer | `review` | Reviews and tests the solution |
| 6 | **Release** | Release Engineer | `check` | Merges and releases the code |

---

## Triage Flow

**Role**: Product Manager  
**Start State**: `requested` (step: `open`)  
**Description**: New requests start here. The Product Manager makes a **binary decision only**: valid or invalid. No release bucket is assigned at triage.

**Transitions**:
- **Reject or Duplicate** → Goes to `invalid` (closes the issue).
- **Triage OK** → Goes to `release-planning`.

---

## Release Planning Flow

**Role**: Release Planner  
**Start State**: `planned` (step: `release-planning`)  
**Description**: Assigns issues to the appropriate release bucket based on current workload.

**Transitions**:
- **Assign to current release** → Sets project = `release-current`.
- **Assign to next release** → Sets project = `release-next`.
- **Defer to backlog** → Keeps project = `planned`.

> ⚠️ **Note**: After this step, all paths land in the `planned` step. The **project label** determines whether the Architect will pick up the issue. Only `release-current` issues are surfaced.

---

## Plan Flow

**Role**: Software Architect  
**Start State**: `planned` (step: `planned`, project: `release-current`)  
**Description**: Claims the ticket, outlines a technical solution, and documents findings.

**Transitions**:
- **Needs more input?** → Goes to `waiting customer`.
- **Solution planned** → Goes to `work`.

---

## Dev Flow

**Role**: Developer  
**Start State**: `work`  
**Description**: Implements the solution according to architectural plans.

**Transitions**:
- **Needs more input?** → Goes to `waiting customer`.
- **Implementation completed** → Goes to `review`.

---

## QA Flow

**Role**: QA Engineer  
**Start State**: `review`  
**Description**: Reviews and tests the solution. Executes automated tools and code reviews.

> **Note**: QA does **not** have `write_file`, `delete_file`, or `mkdir` in its `AllowedTools`.

**Transitions**:
- **Should be rejected?** → Goes back to `planned`.
- **Solution accepted** → Goes to `check`.

---

## Release Flow

**Role**: Release Engineer  
**Start State**: `check`  
**Description**: Final validation and release. Merges the feature branch into main.

**Transitions**:
- **Released** → Goes to `done` (closes the issue).

---

## Special States

| State | Description |
|---|---|
| `waiting customer` | Generic holding state. Feedback returns to `planned` or `work`. |
| `invalid` | Terminal state — issue is closed as invalid/duplicate. |
| `done` | Terminal state — issue is successfully completed. |

---

## Issue Priority Queue

| Priority | Step | Description |
|---|---|---|
| 🔴 Highest | `open` | New requests awaiting triage |
| 🟠 High | `release-planning` | Triaged issues awaiting release assignment |
| 🟡 Medium-High | `review` | Issues in QA (closest to done) |
| 🟡 Medium | `check` | Issues awaiting release |
| 🟢 Medium-Low | `work` | Issues in active development |
| 🟢 Low | `planned` | Planned issues (release-current only) |

---

## Release Completion Alert

When all `release-current` issues transition to `done`, the system automatically sends a Mattermost DM to the CEO alerting that a release is ready to ship.

---

*See also: [Roles Reference](../3-Agents/roles-reference) | [ManagerAgent](../3-Agents/agents-manager-agent) | [SpecialistAgent](../3-Agents/agents-specialist-agent)*

---

| Property | Value |
|---|---|
| Last Updated | 2025-01-27 |
| Audience | Developers |
| Maintained By | Architecture Team |