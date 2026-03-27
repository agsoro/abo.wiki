# Architecture Plan: Environment Dashboard (Issue #180)

## Overview

Add a new dedicated environment dashboard page at `/dashboard/` to the ABO web UI (`Abo.Pm/wwwroot/dashboard/index.html`) that consolidates all issue lifecycle phases in one place with live agent status.

---

## Affected Files

| File | Change Type | Description |
|------|-------------|-------------|
| `Abo.Pm/wwwroot/dashboard/index.html` | **CREATE NEW** | New dashboard page |
| `Abo.Pm/Program.cs` | **MODIFY** | Expose `project` field in `/api/issues` response |
| All existing `wwwroot/*/index.html` pages | **MODIFY** | Add `🗂️ Dashboard` nav link to header nav |

---

## Backend Change Required: Expose `project` in `/api/issues`

### Problem
The `/api/issues` endpoint **does not currently return** the `project` field of an `IssueRecord`. The dashboard groups issues by project value (`requested`, `release-current`, `release-next`, and in-dev steps), so this field is **essential**.

### Fix
In `Program.cs`, the `app.MapGet("/api/issues", ...)` handler must add `Project = issue.Project` to the anonymous object returned per issue.

**Current mapping (line ~106–124):**
```csharp
var mapped = issues.Select(issue => new
{
    Id = issue.Id,
    Title = issue.Title,
    TypeId = ...,
    CurrentStep = new { StepId = ..., StepName = ..., RequiredRole = ... },
    EnvironmentName = ...,
    Status = issue.State,
    ParentId = ...
}).ToList();
```

**Required mapping addition:**
```csharp
var mapped = issues.Select(issue => new
{
    Id = issue.Id,
    Title = issue.Title,
    TypeId = ...,
    Project = issue.Project,           // ← ADD THIS
    CurrentStep = new { StepId = ..., StepName = ..., RequiredRole = ... },
    EnvironmentName = ...,
    Status = issue.State,
    ParentId = ...
}).ToList();
```

---

## Frontend Design: `/dashboard/index.html`

### Design Reference
- Follow the exact same dark theme, CSS variables, header/nav pattern as `open-work/index.html` and `agents/index.html`
- Language: **English** (all new pages use `lang="en"`, unlike the older German pages)
- Auto-refresh: **10 seconds** (consistent with `/open-work/`)

### Section Mapping (using `project` and `currentStep.stepId` from `/api/issues`)

| Section | Filter Logic | Default State | Action Button |
|---------|-------------|---------------|---------------|
| **Requested** | `project == "requested"` OR `currentStep.stepId == "open"` | Expanded | "Start Triage" |
| **Planned (Current Release)** | `project == "release-current"` AND `stepId == "planned"` | Expanded | "Start Release Planning" |
| **Planned (Next Release)** | `project == "release-next"` AND `stepId == "planned"` | **Collapsed** | — |
| **In Development** | `stepId` in `["work", "review", "check"]` | Expanded | "Continue Development" |
| **Live Agent Status** | Active sessions from `/api/sessions` + polling `/api/issues/{id}/status` | Expanded | — |

### Data Sources (all existing, no new endpoints needed)

| Endpoint | Used for |
|----------|---------|
| `GET /api/issues` | Issue list with `project`, `currentStep.stepId`, `environmentName`, `title` |
| `GET /api/sessions` | Active agent sessions for "Live Agent Status" section |
| `GET /api/issues/{id}/status` | Per-issue live polling when agent session is active |

### Action Buttons: `/api/interact` POST

Each action button sends a natural-language command to `/api/interact`:

```js
async function triggerAction(issueId, issueTitle, actionType) {
    const commands = {
        triage: `Start triage on issue #${issueId}`,
        release: `Start release planning for issue #${issueId}`,
        develop: `Continue development on issue #${issueId}`
    };
    await fetch('/api/interact', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ message: commands[actionType], userName: 'Dashboard' })
    });
}
```

### Section UI Pattern: Collapsible Sections

Each lifecycle section is a collapsible card following this HTML pattern:

```html
<div class="section-card">
    <div class="section-header" onclick="toggleSection(this)">
        <span class="section-title">📋 Requested <span class="section-count badge">N</span></span>
        <span class="section-search-wrapper">
            <input type="text" class="section-filter" placeholder="Filter..." onclick="event.stopPropagation()">
        </span>
        <span class="collapse-icon">▼</span>
    </div>
    <div class="section-body">
        <!-- Issue rows here -->
    </div>
</div>
```

- Sections collapsed by default can have the `.section-body` hidden with `display: none` + `.collapsed` class on the header
- Filter input inside each section header (propagation stopped to prevent collapse toggle)

### Issue Row Pattern

Each issue row within a section:

```html
<div class="issue-row">
    <span class="issue-id">#123</span>
    <div class="issue-info">
        <span class="issue-title">Title of issue</span>
        <span class="issue-meta">
            <span class="env-tag">abo</span>
            <span class="step-badge work">🔨 Implementation</span>
        </span>
    </div>
    <button class="action-btn" onclick="triggerAction('123', 'Title', 'triage')">Start Triage</button>
</div>
```

### Live Agent Status Section

- Polls `/api/sessions` every 10 seconds (same as main data fetch)
- For each active session: display `sessionId`, last activity, message count
- If `sessionId` matches an issue ID (format `issue-{id}` or similar), also show inline issue status
- Active session indicator: pulsing green dot (reuse `.live` class from existing pages)

**Enhanced with Issue Links (Issue #352):**
Sessions now display clickable issue links when `currentIssueId` and `currentIssueTitle` are available:
```html
<a href="#" onclick="navigateToIssue('290')" class="issue-link" title="Improve dashboard feedback">
    #290: Improve dashboard feedback
</a>
```

### Live Indicator Dot

Reuse the exact pattern from existing pages:
- `#status-dot` element with `.live` class when any agent session is active
- Pulsing green animation via `@keyframes pulse`
- Show "Live" text when any session is active within 5 minutes

---

## Session Timeout Behavior (Issue #352)

### Session Activity Window

The Live Agent Sessions section uses a **30-minute backend cutoff** (reduced from 24 hours in Issue #352). This ensures:
- Sessions older than 30 minutes are not returned by `/api/sessions`
- The dashboard's frontend filter (5 minutes) aligns with expected session duration
- More responsive memory management

| Setting | Value | Purpose |
|---------|-------|---------|
| Backend cutoff | 30 minutes | `/api/sessions` only returns sessions from the last 30 minutes |
| Frontend filter | 5 minutes | Dashboard displays only sessions active within 5 minutes |
| Session timeout | 10 seconds | Actions timeout if no activity detected for 10 seconds |

### Issue Links in Live Agent Sessions

When a session has `currentIssueId` and `currentIssueTitle` (populated via `SessionService.SetCurrentIssue()`), the Live Agent Sessions section displays:
- A clickable badge showing `#ISSUE_ID: Issue Title`
- Clicking the link scrolls to the issue row in the dashboard

This enables direct navigation from active agent sessions to the issues they're processing, improving traceability during delegation workflows.

---

## CSS Variables (reuse from existing theme)

```css
:root {
    --bg-color: #0f172a;
    --surface-color: #1e293b;
    --text-color: #f8fafc;
    --text-muted: #94a3b8;
    --primary-color: #3b82f6;
    --primary-hover: #2563eb;
    --border-color: #334155;
    --green: #16a34a;
    --green-bg: rgba(22, 163, 74, 0.15);
    --green-text: #4ade80;
    --yellow: #ca8a04;
    --yellow-bg: rgba(202, 138, 4, 0.15);
    --yellow-text: #fbbf24;
    --blue-bg: rgba(59, 130, 246, 0.15);
    --blue-text: #60a5fa;
    --tag-radius: 0.25rem;
}
```

Additional CSS needed for section cards:

```css
.section-card {
    background-color: var(--surface-color);
    border: 1px solid var(--border-color);
    border-radius: 0.5rem;
    margin-bottom: 0.75rem;
    overflow: hidden;
}

.section-header {
    display: flex;
    align-items: center;
    gap: 0.75rem;
    padding: 1rem 1.5rem;
    cursor: pointer;
    user-select: none;
    transition: background-color 0.15s;
}

.section-header:hover {
    background-color: rgba(255,255,255,0.03);
}

.section-title {
    font-weight: 600;
    font-size: 1rem;
    flex: 1;
}

.section-count {
    font-size: 0.75rem;
    padding: 0.15rem 0.5rem;
    border-radius: 9999px;
    background-color: rgba(59,130,246,0.15);
    color: #60a5fa;
    border: 1px solid rgba(59,130,246,0.3);
    margin-left: 0.5rem;
}

.collapse-icon {
    color: var(--text-muted);
    font-size: 0.75rem;
    transition: transform 0.2s;
}

.section-header.collapsed .collapse-icon {
    transform: rotate(-90deg);
}

.section-body {
    border-top: 1px solid var(--border-color);
    padding: 0;
}

.issue-row {
    display: flex;
    align-items: center;
    gap: 1rem;
    padding: 0.75rem 1.5rem;
    border-bottom: 1px solid var(--border-color);
    transition: background-color 0.15s;
}

.issue-row:last-child { border-bottom: none; }

.issue-row:hover { background-color: rgba(255,255,255,0.02); }

.action-btn {
    padding: 0.3rem 0.75rem;
    border-radius: var(--tag-radius);
    border: 1px solid var(--primary-color);
    background-color: rgba(59,130,246,0.1);
    color: #60a5fa;
    font-size: 0.8rem;
    cursor: pointer;
    white-space: nowrap;
    transition: all 0.2s;
}

.action-btn:hover {
    background-color: rgba(59,130,246,0.25);
    color: var(--text-color);
}

.action-btn:disabled {
    opacity: 0.5;
    cursor: not-allowed;
}

.section-filter {
    background-color: var(--bg-color);
    border: 1px solid var(--border-color);
    color: var(--text-color);
    padding: 0.25rem 0.6rem;
    border-radius: var(--tag-radius);
    font-size: 0.8rem;
    width: 180px;
}
```

### Issue Link Styling

```css
/* Issue link styling in Live Agent Sessions */
.issue-link {
    color: var(--blue-text);
    text-decoration: none;
    transition: color 0.2s;
}
.issue-link:hover {
    color: var(--text-color);
    text-decoration: underline;
}
```

---

## JavaScript Architecture

### Main Data Flow

```js
let allIssues = [];
let activeSessions = [];

async function fetchData() {
    const [issuesRes, sessionsRes] = await Promise.all([
        fetch('/api/issues'),
        fetch('/api/sessions')
    ]);
    allIssues = await issuesRes.json();
    activeSessions = await sessionsRes.json();
    renderAllSections();
    updateLiveIndicator();
}

// Auto-refresh every 10s
fetchData();
setInterval(fetchData, 10000);
```

### Section Filtering Logic

```js
function getIssuesForSection(sectionId) {
    switch (sectionId) {
        case 'requested':
            return allIssues.filter(i =>
                i.project === 'requested' ||
                i.currentStep?.stepId === 'open'
            );
        case 'release-current':
            return allIssues.filter(i =>
                i.project === 'release-current' &&
                i.currentStep?.stepId === 'planned'
            );
        case 'release-next':
            return allIssues.filter(i =>
                i.project === 'release-next' &&
                i.currentStep?.stepId === 'planned'
            );
        case 'in-dev':
            return allIssues.filter(i =>
                ['work', 'review', 'check'].includes(i.currentStep?.stepId)
            );
    }
}
```

### Collapsible Section Toggle

```js
function toggleSection(header) {
    header.classList.toggle('collapsed');
    const body = header.nextElementSibling;
    body.style.display = header.classList.contains('collapsed') ? 'none' : '';
}
```

### Live Indicator Logic

```js
function updateLiveIndicator() {
    const recentSessions = activeSessions.filter(s => {
        return (new Date() - new Date(s.lastActivity)) < 5 * 60 * 1000;
    });
    const dot = document.getElementById('status-dot');
    const text = document.getElementById('status-text');
    if (recentSessions.length > 0) {
        dot.className = 'live';
        text.textContent = `Live (${recentSessions.length} agent${recentSessions.length > 1 ? 's' : ''})`;
    } else {
        dot.className = '';
        text.textContent = 'No active agents';
    }
}
```

### Issue Navigation Helper

```js
function navigateToIssue(issueId) {
    event.preventDefault();
    // Find the issue row by ID and scroll to it
    const allRows = document.querySelectorAll('.issue-row');
    for (const row of allRows) {
        const idSpan = row.querySelector('.issue-id');
        if (idSpan && idSpan.textContent.includes(issueId)) {
            row.scrollIntoView({ behavior: 'smooth', block: 'center' });
            row.style.backgroundColor = 'rgba(59, 130, 246, 0.15)';
            setTimeout(() => { row.style.backgroundColor = ''; }, 2000);
            break;
        }
    }
}
```

---

## Summary Card (optional, above sections)

Display 4 top-level counts:

| Card Label | Count Logic |
|------------|-------------|
| Requested | issues with `project == "requested"` |
| Current Release | issues with `project == "release-current"` |
| In Development | issues with `stepId` in `["work","review","check"]` |
| Active Agents | sessions active within last 5 minutes |

---

## Navigation Update

The new `/dashboard/` page must be added to the navigation in **all** existing pages:

| File | Add nav item |
|------|-------------|
| `wwwroot/index.html` | `<a href="/dashboard/">🗂️ Dashboard</a>` |
| `wwwroot/agents/index.html` | same |
| `wwwroot/open-work/index.html` | same |
| `wwwroot/llm-traffic/index.html` | same |
| `wwwroot/llm-stats/index.html` | same |

---

## Non-Goals (per original spec)
- No new backend endpoints for MVP (only expose `project` field in existing `/api/issues`)
- No modification of existing pages' functionality — only add nav link
- No authentication

---

## Related Documentation

- [Dashboard Agent Feedback Feature](issue-290-complete-feature-summary-dashboard-agent-feedback) — Real-time action feedback system
- [Dashboard Agent Feedback Technical Architecture](issue-290-dashboard-agent-feedback-technical-architecture) — Technical implementation details
- [Specialist Delegation Tracking](issue-347-dashboard-specialist-delegation-tracking-md) — Fix for session tracking during delegation
- [Stale Sessions Fix & Issue Links](issue-352-fix-stale-live-sessions-add-issue-links) — Session timeout and navigation improvements

*See also: [Web API](architecture-web-api) | [Architecture Overview](architecture-overview)*
