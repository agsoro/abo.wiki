# Workflows – BPMN Workflow Phases

ABO uses a code-based workflow engine (`WorkflowEngine.cs`) to route issues through five distinct phases. These phases govern the lifecycle of an issue from creation to completion. Each phase requires a specific role (and thus a specific `SpecialistAgent` configuration) to handle the work.

---

## 1. Triage Flow

**Role**: Product Manager  
**Start State**: `requested`  
**Description**: New requests start here. The Product Manager checks whether the request is valid and prioritizes it.

**Transitions**:
- **Reject or Duplicate?** → Goes to `invalid` (closes the issue, removes `release` labels).
- **Must-have?** → Goes to `planned` (applies `release: release-current`).
- **Should-have?** → Goes to `planned` (applies `release: release-next`).
- **Other / Default** → Goes to `planned` (applies `release: planned`).

---

## 2. Plan Flow

**Role**: Software Architect  
**Start State**: `planned`  
**Description**: The Architect claims the ticket, outlines a possible technical solution, and documents findings in the wiki and issue comments.

**Transitions**:
- **Needs more input/help?** → Goes to `waiting customer` (returns to Product Manager for clarification).
- **Solution planned successfully** → Goes to `work`.

---

## 3. Dev Flow

**Role**: Developer  
**Start State**: `work`  
**Description**: The Developer implements the issue by interpreting the architectural solution, making code changes, writing tests, and documenting the technical solution.

**Transitions**:
- **Needs more input/help?** → Goes to `waiting customer`.
- **Implementation completed** → Goes to `review`.

---

## 4. QA Flow

**Role**: QA Engineer  
**Start State**: `review`  
**Description**: The QA Engineer reviews and tests the created solution. Executes automated tools and code reviews.

> **Note**: The QA role does **not** have `write_file`, `delete_file`, or `mkdir` in its `AllowedTools` — code changes are not permitted during review.

**Transitions**:
- **Should the solution be rejected?** → Goes back to `work` (returns to the developer).
- **Solution accepted** → Goes to `check`.

---

## 5. Release Flow

**Role**: Product Manager  
**Start State**: `check`  
**Description**: The final validation phase. The Product Manager adds necessary final documentation to the wiki and ensures the ticket corresponds to release expectations.

**Transitions**:
- **Documentation and release steps finished** → Goes to `done` (closes the issue).

---

## Special States

| State | Description |
|---|---|
| `waiting customer` | A generic holding state. Feedback returns the issue to either `planned` or `work` depending on the instruction. |
| `invalid` | Terminal state — issue is closed as invalid/duplicate. |
| `done` | Terminal state — issue is closed as successfully completed. |

Reaching `invalid` or `done` will automatically close the issue in the configured issue tracker.

---

## Workflow Engine

The `WorkflowEngine` (`Abo.Core/Core/WorkflowEngine.cs`) resolves the current workflow step from the issue's state and labels, and determines:
- The required role for the current step (`GetStepInfo`)
- The next transitions available (`ResolveStepIdFallback`)
- Whether a `keyword` is required (for decision gateways with multiple transitions)

---

*See also: [Roles Reference](../Agents/overview.md#roles) | [ManagerAgent](../Agents/manager-agent.md) | [SpecialistAgent](../Agents/specialist-agent.md)*
