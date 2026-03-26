# Workflows – BPMN Workflow Phases

ABO uses a code-based workflow engine (`WorkflowEngine.cs`) to route issues through six distinct phases. These phases govern the lifecycle of an issue from creation to completion. Each phase requires a specific role (and thus a specific `SpecialistAgent` configuration) to handle the work.

---

## 1. Triage Flow

**Role**: Product Manager  
**Start State**: `requested` (step: `open`)  
**Description**: New requests start here. The Product Manager checks whether the request is valid and standardizes the title/body. The decision at triage is **binary** — either the issue is valid or it is not. **No release bucket is assigned at triage.**

**Transitions**:
- **Reject or Duplicate** → Goes to `invalid` (closes the issue, sets project = `requested`).
- **Triage OK** → Goes to `release-planning` (sets project = `planned`).

---

## 2. Release Planning Flow *(NEW)*

**Role**: Release Planner  
**Start State**: `planned` project (step: `release-planning`)  
**Description**: After triage, the Release Planner reviews all issues awaiting prioritization and assigns each one to the appropriate release bucket. The Release Planner checks the current `release-current` workload and decides whether the issue should be worked on now, in the next release, or deferred to the backlog.

**Transitions**:
- **Assign to current release** → Goes to `planned` step (sets project = `release-current`).
- **Assign to next release** → Goes to `planned` step (sets project = `release-next`).
- **Defer to backlog** → Goes to `planned` step (keeps project = `planned`).

> ⚠️ **Note**: After this step, all three paths land in the `planned` workflow step. The **project label** (`release-current`, `release-next`, or `planned`) determines whether the Architect will pick up the issue. Only `release-current` issues are surfaced to the Architect.

---

## 3. Plan Flow

**Role**: Software Architect  
**Start State**: `planned` (step: `planned`, project: `release-current` only)  
**Description**: The Architect claims the ticket, outlines a possible technical solution, and documents findings in the wiki and issue comments. Only issues with project = `release-current` are surfaced to the Architect. Issues with `release-next` or `planned` project are hidden from the queue until re-prioritized.

**Transitions**:
- **Needs more input/help?** → Goes to `waiting customer` (returns to Product Manager for clarification).
- **Solution planned successfully** → Goes to `work`.

---

## 4. Dev Flow

**Role**: Developer  
**Start State**: `work`  
**Description**: The Developer implements the issue by interpreting the architectural solution, making code changes, writing tests, and documenting the technical solution.

**Transitions**:
- **Needs more input/help?** → Goes to `waiting customer`.
- **Implementation completed** → Goes to `review`.

---

## 5. QA Flow

**Role**: QA Engineer  
**Start State**: `review`  
**Description**: The QA Engineer reviews and tests the created solution. Executes automated tools and code reviews.

> **Note**: The QA role does **not** have `write_file`, `delete_file`, or `mkdir` in its `AllowedTools` — code changes are not permitted during review.

**Transitions**:
- **Should the solution be rejected?** → Goes back to `planned` (returns to the Architect for re-planning).
- **Solution accepted** → Goes to `check`.

---

## 6. Release Flow

**Role**: Release Engineer  
**Start State**: `check`  
**Description**: The final validation and release phase. The Release Engineer merges the feature branch into master.

**Transitions**:
- **Released** → Goes to `done` (closes the issue).

---

## Special States

| State | Description |
|---|---|
| `waiting customer` | A generic holding state. Feedback returns the issue to either `planned` or `work` depending on the instruction. |
| `invalid` | Terminal state — issue is closed as invalid/duplicate. |
| `done` | Terminal state — issue is closed as successfully completed. |

Reaching `invalid` or `done` will automatically close the issue in the configured issue tracker.

---

## Release Completion Alert *(NEW)*

When all `release-current` issues transition to `done`, the system automatically sends a Mattermost DM to the CEO alerting that a release is ready to ship. This is implemented as a post-transition hook in `SpecialistAgent.HandleCompleteTaskAsync`.

---

## Issue Priority Queue

The `get_open_work` tool surfaces issues in the following priority order:

| Priority | Step | Description |
|---|---|---|
| 🔴 Highest | `open` | New requests awaiting triage |
| 🟠 High | `release-planning` | Triaged issues awaiting release assignment |
| 🟡 Medium-High | `review` | Issues in QA (closest to done) |
| 🟡 Medium | `check` | Issues awaiting release |
| 🟢 Medium-Low | `work` | Issues in active development |
| 🟢 Low | `planned` (release-current only) | Planned issues ready for Architect |

Issues in `planned` step with project `release-next` or `planned` (backlog) are **filtered out** from the active queue.

---

## Workflow Engine

The `WorkflowEngine` (`Abo.Core/Core/WorkflowEngine.cs`) resolves the current workflow step from the issue's state and labels, and determines:
- The required role for the current step (`GetStepInfo`)
- The next transitions available (`GetTransitions`)
- Whether a `keyword` is required (for decision gateways with multiple transitions)

---

*See also: [Roles Reference](roles-reference) | [ManagerAgent](agents-manager-agent) | [SpecialistAgent](agents-specialist-agent)*
