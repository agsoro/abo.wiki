# Tools – Global Tools

Global tools are C# services registered in `Program.cs` and are available to the `ManagerAgent` (subject to its tool list). They are located in `Abo.Pm/Tools/`.

---

## `get_system_time`
- **Class**: `GetSystemTimeTool`
- **Description**: Returns the current UTC system time.
- **Parameters**: none

---

## `start_issue`
- **Class**: `StartIssueTool`
- **Description**: Starts a new issue instance based on a workflow definition. Creates the necessary records and registers the issue as active.
- **Parameters**: `issueId`, `title`, `typeId`, `info`, `initialStepId`, `environmentName`, `parentId` (optional)

---

## `list_issues`
- **Class**: `ListActiveIssuesTool`
- **Description**: Lists all active issues with hierarchy, type, current workflow step, and status information.
- **Parameters**: none

---

## `get_open_work`
- **Class**: `GetOpenWorkTool`
- **Description**: Analyzes all active issues and extracts structured, actionable tasks. Shows expected role and state based on the workflow. Returns issues sorted by priority: `open` > `review` > `check` > `work` > `planned`.
- **Parameters**: none

---

## `get_environments`
- **Class**: `GetEnvironmentsTool`
- **Description**: Lists all configured environments available for issues (e.g., local directories with name, type, and path).
- **Parameters**: none

---

## `delegate_task`
- **Implemented in**: `ManagerAgent.HandleDelegateTaskAsync` (not a standalone class)
- **Description**: Delegates a specific issue's current workflow step to a `SpecialistAgent`. Executes the specialist synchronously and returns `[TERMINATE_MANAGER_LOOP]` to end the manager loop.
- **Parameters**: `issueId` (string)

---

*See also: [Tools Overview](overview.md) | [Connector Tools](connector-tools.md) | [ManagerAgent](../Agents/manager-agent.md)*
