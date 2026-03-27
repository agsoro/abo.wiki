# Issue #352: Dashboard – Fix Stale Live Agent Sessions and Add Issue Links

**Date:** 2024  
**Status:** Architecture Planned  
**Type:** Improvement  
**Size:** S (Small)  
**Environment:** abo  

---

## Executive Summary

Two improvements to the ABO Dashboard:

1. **Fix stale sessions**: Sessions are currently tracked for 24 hours, but should be limited to ~30 minutes for "live" display purposes
2. **Add issue links**: Sessions linked to `SpecialistAgent` should display clickable links to the issue they're processing

---

## Goal 1: Fix Stale Live Agent Sessions

### Root Cause

In `SessionService.GetActiveSessions()`, the cutoff for active sessions is **24 hours**:

```csharp
var cutoff = DateTime.UtcNow.AddHours(-24);
```

This means sessions that terminated minutes ago are still returned by `/api/sessions`. The frontend filters to 5 minutes, but:
- The 24-hour backend cutoff is unnecessarily permissive
- It causes unnecessary processing of stale session data
- Sessions that terminated still consume memory until 24h expiration

### Solution

Reduce the cutoff to **30 minutes** (`AddMinutes(-30)`) in `SessionService.cs`. This aligns with:
- Frontend's 5-minute "live" filter
- Expected typical session duration
- More responsive memory management

### Code Change

**File:** `Abo.Core/Core/SessionService.cs`  
**Method:** `GetActiveSessions()`  
**Line:** ~111

**Before:**
```csharp
var cutoff = DateTime.UtcNow.AddHours(-24);
```

**After:**
```csharp
var cutoff = DateTime.UtcNow.AddMinutes(-30);
```

---

## Goal 2: Add Issue Links for SpecialistAgent Sessions

### Current Behavior

The `renderLiveAgentsSection()` function in `dashboard/index.html` displays:
- Session ID (monospace, in purple)
- Message count badge
- "active X ago" relative time

Example output:
```html
<div class="issue-row">
  <span class="issue-id" style="color:#a5b4fc; font-family:monospace;">dashboard-action-290-1705318245000</span>
  <div class="issue-info">
    <span class="issue-title">dashboard-action-290-1705318245000</span>
    <div class="issue-meta">
      <span class="step-badge">12 messages</span>
      <span class="env-tag">active 2m ago</span>
    </div>
  </div>
</div>
```

### Required Enhancement

When a session has `currentIssueId` and `currentIssueTitle` (populated via `SessionService`), display a clickable link:

**Enhanced output:**
```html
<div class="issue-row">
  <span class="issue-id" style="color:#a5b4fc; font-family:monospace;">dashboard-action-290-1705318245000</span>
  <div class="issue-info">
    <span class="issue-title">
      <a href="#" onclick="navigateToIssue('290')" class="issue-link" title="Improve dashboard feedback">
        #290: Improve dashboard feedback
      </a>
    </span>
    <div class="issue-meta">
      <span class="step-badge">12 messages</span>
      <span class="env-tag">active 2m ago</span>
    </div>
  </div>
</div>
```

### Code Change

**File:** `Abo.Pm/wwwroot/dashboard/index.html`  
**Function:** `renderLiveAgentsSection()`  
**Approximate Line:** 570-590

**Change:** Update the session rendering to include issue link when `currentIssueId` is available:

```javascript
function renderLiveAgentsSection() {
    const body = document.getElementById('body-live-agents');
    const countEl = document.getElementById('count-live-agents');
    const recentSessions = activeSessions.filter(s => (new Date() - new Date(s.lastActivity)) < 5 * 60 * 1000);
    if (countEl) countEl.textContent = recentSessions.length;
    if (recentSessions.length === 0) {
        body.innerHTML = '<div class="empty-state"><p>No active agent sessions.</p></div>';
        return;
    }
    
    body.innerHTML = recentSessions.map(s => {
        // NEW: Render issue link if session has current issue context
        const issueLinkHtml = s.currentIssueId 
            ? `<a href="#" onclick="navigateToIssue('${escapeHtml(s.currentIssueId)}')" class="issue-link" title="${escapeHtml(s.currentIssueTitle || '')}">#${escapeHtml(s.currentIssueId)}: ${escapeHtml(s.currentIssueTitle || 'Issue')}</a>`
            : '';
        
        return `<div class="issue-row">
          <span class="issue-id" style="color:#a5b4fc; font-family:monospace;">${escapeHtml(s.sessionId)}</span>
          <div class="issue-info">
            <span class="issue-title">${issueLinkHtml || escapeHtml(s.sessionId)}</span>
            <div class="issue-meta">
              <span class="step-badge">${s.messageCount} messages</span>
              <span class="env-tag">active ${formatRelativeTime(s.lastActivity)}</span>
            </div>
          </div>
        </div>`;
    }).join('');
}
```

### CSS Addition

Add to the `<style>` section:

```css
/* Issue link styling */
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

### Navigation Handler

Add a helper function to scroll to and highlight the issue in the project sections:

```javascript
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

## Implementation Checklist

| File | Change | Priority |
|------|--------|----------|
| `Abo.Core/Core/SessionService.cs` | Change cutoff from 24h to 30min | Required |
| `Abo.Pm/wwwroot/dashboard/index.html` | Add CSS for `.issue-link` | Required |
| `Abo.Pm/wwwroot/dashboard/index.html` | Update `renderLiveAgentsSection()` to show issue links | Required |
| `Abo.Pm/wwwroot/dashboard/index.html` | Add `navigateToIssue()` helper function | Required |

---

## Testing

### Manual Test

1. **Stale Sessions Fix:**
   - Open dashboard
   - Verify no sessions older than ~5 minutes appear in Live Agent Sessions
   - Previously stale sessions should no longer appear

2. **Issue Links:**
   - Click an action button (e.g., "Start Triage")
   - Watch the Live Agent Sessions section
   - Verify the session displays with a clickable link showing `#ISSUE_ID: Issue Title`
   - Click the link and verify it scrolls to the issue row

### Unit Tests

No new unit tests required:
- `SessionService.GetActiveSessions()` already returns sessions with `currentIssueId`/`currentIssueTitle`
- Existing tests validate the API contract

---

## Success Criteria

✅ Sessions older than 30 minutes are not returned by `/api/sessions`  
✅ Sessions show as "No active agent sessions" when truly inactive  
✅ Live Agent Sessions section displays issue links when `currentIssueId` is available  
✅ Issue links navigate to the correct issue row in the dashboard  
✅ No breaking changes to existing dashboard functionality  

---

## References

- [SessionService.cs](Abo.Core/Core/SessionService.cs)
- [Dashboard Frontend](Abo.Pm/wwwroot/dashboard/index.html)
- [Issue #347: Specialist Delegation Tracking](issue-347-dashboard-specialist-delegation-tracking-md) (prior art)
- [Issue #290: Dashboard Agent Feedback](issue-290-dashboard-agent-feedback-technical-architecture) (technical foundation)
