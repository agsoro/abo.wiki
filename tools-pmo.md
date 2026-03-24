# Tools – PMO / Process Management Tools

PMO tools are connector tools available to `SpecialistAgent` for issue management tasks. They allow Product Managers, Architects, and other roles to interact with the configured issue tracker (e.g., GitHub) beyond the basic read/comment operations.

> **Note**: Which tools are actually available depends on the role's `AllowedTools` list defined in `Abo.Core/Core/AvailableRoles.cs`. See [Roles Reference](roles-reference) for the full per-role tool list.

---

## `update_issue`

- **Class**: `UpdateIssueTool`
- **Location**: `Abo.Pm/Tools/Connector/UpdateIssueTool.cs`
- **Description**: Updates the title and/or body of an existing issue in the configured issue tracker. Use this to standardize issue titles to the format: `type: component: reason` (5–15 words, where `type` = `feature` / `bug` / `improvement`) and rephrase the body to a concise, technical description.
- **Parameters**:

| Parameter | Type | Required | Description |
|---|---|---|---|
| `issueId` | string | ✅ Yes | The ID or number of the issue to update. |
| `title` | string | ❌ Optional | The new title for the issue. Should follow the format: `type: component: reason` (5–15 words). |
| `body` | string | ❌ Optional | The new body/description. Should be rephrased to a clear, technical perspective containing only necessary information. |

**Roles with access**: `Role_Productmanager`

---

## `create_sub_issue`

- **Class**: `CreateSubIssueTool`
- **Location**: `Abo.Pm/Tools/Connector/CreateSubIssueTool.cs`
- **Description**: Creates a new sub-issue linked to a parent issue. The sub-issue automatically inherits the parent's project and environment label. A `parent: <id>` label is added for tracking, and GitHub's native sub-issue link is established where available (with graceful degradation if the API is unavailable).
- **Parameters**:

| Parameter | Type | Required | Description |
|---|---|---|---|
| `parentIssueId` | string | ✅ Yes | The numeric ID of the parent issue this sub-issue belongs to. |
| `title` | string | ✅ Yes | The title of the sub-issue. |
| `body` | string | ✅ Yes | The detailed body description. Use markdown as appropriate. |
| `type` | string | ✅ Yes | The type of the sub-issue, e.g. `bug`, `feature`, `task`. |
| `size` | string | ❌ Optional | Relative size estimate, e.g. `S`, `M`, `L`. |

**Behavior:**
1. Fetches the parent issue to inherit its project and `env: <name>` label.
2. Creates the sub-issue at the `open` (triage) workflow step.
3. Adds a `parent: <parentIssueId>` label for label-based tracking.
4. Establishes the GitHub native sub-issue link via the GraphQL `addSubIssue` mutation (if available). If this step fails, label-based tracking remains active.

**Roles with access**: `Role_Architect`

---

## Comparison with Global Issue Tools (ManagerAgent)

| Tool | Available To | Purpose |
|---|---|---|
| `list_issues` (global) | `ManagerAgent` | Lists all active issues across environments |
| `get_open_work` (global) | `ManagerAgent` | Returns prioritized open work items |
| `start_issue` (global) | `ManagerAgent` | Starts a new issue instance in the workflow |
| `list_issues` (connector) | `SpecialistAgent` | Lists open issues from the issue tracker |
| `get_issue` (connector) | `SpecialistAgent` | Retrieves a specific issue by ID |
| `create_issue` (connector) | `SpecialistAgent` | Creates a new issue |
| `add_issue_comment` (connector) | `SpecialistAgent` | Adds a comment to an issue |
| `update_issue` (connector) | `SpecialistAgent` (`Role_Productmanager`) | Updates issue title/body |
| `create_sub_issue` (connector) | `SpecialistAgent` (`Role_Architect`) | Creates a sub-issue with parent link |

---

*See also: [Tools Overview](tools-overview) | [Connector Tools](tools-connector) | [Roles Reference](roles-reference) | [Agents Overview](agents-overview)*
