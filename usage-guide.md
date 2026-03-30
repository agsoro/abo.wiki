# Usage Guide

A practical guide for end users to perform common operations and workflows in **ABO (Agsoro Bot Orchestrator)**.

---

## Table of Contents

- [Getting Started with ABO](#getting-started-with-abo)
- [Common Operations](#common-operations)
- [Workflow Walkthroughs](#workflow-walkthroughs)
- [FAQ](#faq)
- [Related Resources](#related-resources)

## Getting Started with ABO

### First-Time Setup Overview

If you haven't set up ABO yet, follow the [Quickstart Guide](./1-Getting-Started/quickstart) for a step-by-step installation process. The setup typically takes about 10 minutes.

### Basic Concepts

Understanding these core concepts will help you use ABO effectively:

| Concept | Description |
|---------|-------------|
| **Issue** | A task, bug, or feature request tracked in the system |
| **Agent** | An AI worker that processes issues (ManagerAgent or SpecialistAgent) |
| **Session** | A single execution context where agents process work |
| **Workflow Phase** | The current state of an issue (Open → Planned → In Progress → QA → Done) |
| **Role** | The assigned function for a SpecialistAgent (e.g., Architect, Developer, QA) |

### How the System Works

```
User creates issue → ManagerAgent assigns → SpecialistAgent works → Status updates → Completion
```

1. You create or update an issue
2. The ManagerAgent receives the request and creates a work session
3. A SpecialistAgent is assigned based on the required role
4. The agent processes the issue using available tools
5. Status updates are posted automatically
6. Upon completion, the issue moves to the Done phase

---

## Common Operations

### Creating Issues

#### Via Web UI

1. Navigate to the ABO dashboard at `http://localhost:5000`
2. Click the **New Issue** button
3. Fill in the required fields:
   - **Title** — Brief, descriptive name
   - **Description** — Detailed explanation of the issue
   - **Type** — Bug, Feature, Task, or Question
   - **Priority** — Low, Medium, High, Critical
4. Click **Create** to submit

> 📸 *Screenshot: New Issue form in Web UI*

#### Via Mattermost

Send a direct message to the ABO bot:

```
@abo create issue: "Fix login bug" type=bug priority=high
```

Or use slash commands in any channel:

```
/abo create "Implement user dashboard" type=feature
```

### Updating Issues

#### Changing Status

**Via Web UI:**
1. Open the issue detail page
2. Click the **Status** dropdown
3. Select the new status
4. Changes save automatically

**Via Mattermost:**
```
@abo update #123 status=in_progress
```

#### Adding Comments

**Via Web UI:**
1. Open the issue
2. Scroll to the **Comments** section
3. Type your comment and click **Post**

**Via Mattermost:**
```
@abo comment #123 "Added reproduction steps"
```

#### Assigning to Agent

```
@abo assign #123 role=developer
```

### Viewing Status

#### Dashboard Overview

Access the main dashboard at `http://localhost:5000` to see:

| Section | Shows |
|---------|-------|
| **Active Sessions** | Currently running agent sessions |
| **Open Issues** | Issues awaiting processing |
| **Recent Activity** | Latest status changes and updates |
| **Agent Status** | Health of ManagerAgent and SpecialistAgent |

> 📸 *Screenshot: ABO Dashboard overview*

#### Issue List Views

Filter issues by:
- **Status** — Open, Planned, In Progress, QA, Done
- **Type** — Bug, Feature, Task, Question
- **Priority** — Low, Medium, High, Critical
- **Assignee** — Specific agent or unassigned

### Searching

#### Basic Search

Use the search bar at the top of the Web UI:

```
keyword
```

#### Advanced Filters

Combine search terms with filters:

```
type:bug priority:high status:open
```

#### Mattermost Search

```
@abo search "login" type=bug
```

---

## Workflow Walkthroughs

### Typical User Workflow: Bug Fix

#### Step 1: Create the Issue

```
@abo create issue: "Login button not responding on mobile" type=bug priority=high
```

#### Step 2: Verify Assignment

The ManagerAgent will:
- Create a session for the issue
- Assign a SpecialistAgent with the appropriate role
- Post initial status to the issue

#### Step 3: Monitor Progress

Check status updates:
```
@abo status #123
```

#### Step 4: Review and Approve

When the agent completes work:
1. Review the changes in the issue comments
2. If satisfactory, move to QA: `@abo update #123 status=qa`
3. If changes needed, comment with feedback

#### Step 5: Complete

```
@abo update #123 status=done
```

### Best Practices

#### Writing Effective Issues

| Do ✅ | Don't ❌ |
|-------|---------|
| Use clear, descriptive titles | "Fix stuff" or "Update things" |
| Include reproduction steps for bugs | Assume the agent knows the environment |
| Specify expected vs. actual behavior | Leave ambiguity in requirements |
| Add relevant labels and priority | Leave everything as default |
| Link related issues | Create duplicate issues |

#### Communication Tips

- **Be specific** — "The button turns blue instead of green" is better than "It's wrong"
- **Provide context** — Include relevant URLs, file paths, or command outputs
- **Ask clarifying questions** — If the agent's approach seems off, ask before they complete
- **Acknowledge progress** — Comment when you see good work

### Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `N` | Create new issue |
| `S` | Open search |
| `/` | Focus search bar |
| `Esc` | Close dialogs/modals |
| `?` | Show keyboard shortcuts help |

> 📸 *Screenshot: Keyboard shortcuts overlay*

---

## FAQ

### General Questions

#### Q: How long does it take for an agent to start working on my issue?

A: Typically, the ManagerAgent responds within seconds. The SpecialistAgent starts processing within 1-2 minutes. Complex issues may take longer depending on the work required.

#### Q: Can I cancel an issue while an agent is working on it?

A: Yes. Use `@abo cancel #123` in Mattermost or click **Cancel** in the Web UI. Note that any work already completed will remain.

#### Q: What happens if an agent gets stuck?

A: ABO has built-in loop limits to prevent infinite processing. If an agent exceeds its limit, the session ends and you'll receive a notification with the last known status.

#### Q: Can I assign issues to specific agents?

A: Not directly. The ManagerAgent assigns work based on role requirements and agent availability. However, you can specify the required role when creating the issue.

### Troubleshooting

#### Common Issues and Solutions

| Issue | Solution |
|-------|----------|
| **Agent not responding** | Check the [Troubleshooting guide](./8-Troubleshooting/Home) for health check steps |
| **Issue not being processed** | Verify the issue has all required fields; check for validation errors |
| **Wrong agent assigned** | Review the role assignment; ensure issue type matches required role |
| **Status not updating** | Refresh the page; check if the session is still active in the dashboard |
| **Mattermost commands not working** | Ensure the ABO bot is properly configured and added to your channels |

#### Getting Help

1. **Check the Troubleshooting page** — [Common Issues](./8-Troubleshooting/Home)
2. **Review configuration** — See [Configuration Guide](./5-Configuration/configuration-appsettings)
3. **Ask in Mattermost** — `@abo help` for available commands
4. **Open an issue** — On [GitHub](https://github.com/agsoro/abo/issues) with details

### Tips and Tricks

#### Faster Issue Creation

Use templates for common issue types:

```bash
# Bug template
@abo create issue: "[BUG] Title" type=bug template=bug_report

# Feature template  
@abo create issue: "[FEATURE] Title" type=feature template=feature_request
```

#### Bulk Operations

Process multiple issues at once:

```
@abo update #123 #124 #125 status=open
```

#### Workflow Automation

Set up automated responses based on keywords:

```
@abo config add-trigger "deploy" action=notify-agents role=devops
```

#### Session Monitoring

Watch active sessions in real-time:

```
@abo sessions active
```

---

## Related Resources

| Resource | Purpose |
|----------|---------|
| [Quickstart](./1-Getting-Started/quickstart) | First-time setup guide |
| [Configuration](./5-Configuration/configuration-appsettings) | Advanced configuration options |
| [Troubleshooting](./8-Troubleshooting/Home) | Common issues and solutions |
| [Architecture](./2-Architecture/architecture-overview) | Technical overview of the system |

---

*For technical reference and API documentation, see the [Web API](./2-Architecture/architecture-web-api) page.*

---

*See also: [Quickstart](./1-Getting-Started/quickstart) | [Troubleshooting](./8-Troubleshooting/Home)*

---

| Property | Value |
|---|---|
| Last Updated | 2025-01-27 |
| Audience | End Users |
| Maintained By | Documentation Team |