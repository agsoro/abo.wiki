# Tools – PMO / Process Management Tools

PMO tools are connector tools available to `SpecialistAgent` for issue management tasks. They allow Product Managers, Architects, and other roles to interact with the configured issue tracker (e.g., GitHub).

> **Note**: Which tools are actually available depends on the role's `AllowedTools` list defined in `Abo.Core/Core/AvailableRoles.cs`. See [Roles Reference](../3-Agents/roles-reference).

---

## Table of Contents

- [update_issue](#update_issue)
- [create_sub_issue](#create_sub_issue)
- [Comparison with Global Issue Tools (ManagerAgent)](#comparison-with-global-issue-tools-manageragent)

## `update_issue`

- **Class**: `UpdateIssueTool`
- **Location**: `Abo.Pm/Tools/Connector/UpdateIssueTool.cs`
- **Description**: Updates the title and/or body of an existing issue. Use this to standardize issue titles to the format: `type: component: reason` (5–15 words).
- **Parameters**:

| Parameter | Type | Required | Description |
|---|---|---|---|
| `issueId` | string | ✅ Yes | The ID or number of the issue to update. |
| `title` | string | ❌ Optional | The new title for the issue. Should follow the format: `type: component: reason` (5–15 words). |
| `body` | string | ❌ Optional | The new body/description. Should be rephrased to a clear, technical perspective. |

**Roles with access**: `Role_Productmanager`, `Role_Releaseplanner`

---

## `create_sub_issue`

- **Class**: `CreateSubIssueTool`
- **Location**: `Abo.Pm/Tools/Connector/CreateSubIssueTool.cs`
- **Description**: Creates a new sub-issue linked to a parent issue. The sub-issue automatically inherits the parent's project and environment label.
- **Parameters**:

| Parameter | Type | Required | Description |
|---|---|---|---|
| `parentIssueId` | string | ✅ Yes | The numeric ID of the parent issue this sub-issue belongs to. |
| `title` | string | ✅ Yes | The title of the sub-issue. |
| `body` | string | ✅ Yes | The detailed body description. |
| `type` | string | ✅ Yes | The type of the sub-issue: `bug`, `feature`, `improvement`, `task`, `chore`. |
| `size` | string | ❌ Optional | Relative size estimate: `S`, `M`, `L`. |

**Roles with access**: `Role_Architect`

---

## Comparison with Global Issue Tools (ManagerAgent)

| Tool | Available To | Purpose |
|---|---|---|
| `list_issues` (global) | `ManagerAgent` | Lists all active issues across environments |
| `get_open_work` (global) | `ManagerAgent` | Returns prioritized open work items |
| `start_issue` (global) | `ManagerAgent` | Starts a new issue instance in the workflow |
| `update_issue` (connector) | `SpecialistAgent` (`Role_Productmanager`) | Updates issue title/body |
| `create_sub_issue` (connector) | `SpecialistAgent` (`Role_Architect`) | Creates a sub-issue with parent link |

---

*See also: [Tools Overview](./tools-overview) | [Connector Tools](./tools-connector) | [Roles Reference](../3-Agents/roles-reference) | [Agents Overview](../3-Agents/agents-overview)*

---

| Property | Value |
|---|---|
| Last Updated | 2025-01-27 |
| Audience | Developers |
| Maintained By | Architecture Team |