# Issue #290: Dashboard Agent Feedback – Technical Architecture

**Date:** 2024  
**Status:** Planned  
**Type:** Feature  
**Size:** M (Medium)

---

## Executive Summary

This feature enhances the dashboard UI to provide real-time user feedback when agents execute tasks from action buttons. The implementation will:

1. Display agent running status in real-time
2. Show the linked issue being processed by the running agent
3. Lock/disable action buttons during execution to prevent duplicate submissions

---

## Requirements Analysis

### Functional Requirements

#### FR-1: Real-Time Agent Status Display
- When a user presses an action button, immediately display visual feedback that the agent is executing
- Show a temporary status message or spinner indicating the action is in progress
- Update status when the agent completes or encounters an error

#### FR-2: Display Linked Issue Information  
- When an agent is running, display which issue (ID and title) is being processed
- Show the agent's session ID for tracing
- Display elapsed time or activity timestamp

#### FR-3: Button Lock During Execution
- Disable the action button while the agent is running
- Prevent multiple simultaneous executions of the same action
- Re-enable button when task completes or fails
- Provide visual indication that button is disabled

### Non-Functional Requirements

- **Responsiveness:** Status updates within 1-2 seconds
- **Accessibility:** Clear visual states for disabled buttons
- **Performance:** No impact on dashboard performance with polling interval of ~2-5 seconds

---

## Current System Architecture

### Existing Components

#### Dashboard (wwwroot/dashboard/index.html)
- **Action Buttons:** Located in issue rows, trigger `/api/interact` endpoint
- **Session Polling:** Fetches `/api/sessions` every 10 seconds
- **Live Agent Status Section:** Displays active sessions but not tied to specific issues

#### SessionService (Abo.Core/Core/SessionService.cs)
- Tracks active sessions with:
  - `SessionId` (unique identifier)
  - `MessageCount` (conversation history length)
  - `LastActivity` (DateTime of last message)
  - `LastRole` (role of last message: "user" or "assistant")

#### Orchestrator (Abo.Core/Core/Orchestrator.cs)
- Runs agent loops
- Maintains session history per sessionId
- Called via POST `/api/interact` from dashboard

#### API Endpoints
- `GET /api/sessions` – Returns list of active SessionInfo objects
- `POST /api/interact` – Executes agent action with optional sessionId
- `GET /api/issues` – Returns all issues with their current step

---

## Proposed Solution

### Architecture Overview

```
┌─────────────────────────────────────────────────────────────┐
│  Dashboard UI (wwwroot/dashboard/index.html)                │
│  ┌─────────────────────────────────────────────────────────┤
│  │ Action Button → triggerAction() → /api/interact         │
│  │                   ↓                                      │
│  │    Store pending action & issued → button.disabled=true │
│  │                   ↓                                      │
│  │    Poll /api/sessions (every 2s during action)         │
│  │                   ↓                                      │
│  │    Match session → Show status inline + linked issue    │
│  │                   ↓                                      │
│  │    Session inactive (5s timeout) → Clear status         │
│  │                                   → button.disabled=false│
│  └─────────────────────────────────────────────────────────┘
```

### Component Changes

#### 1. Frontend - Dashboard UI Enhancement

**New JavaScript State Management:**
```javascript
// Track in-progress actions per issue
let actionInProgress = {}; // { issueId: { actionType, sessionId, startTime, statusElement } }
```

**Enhanced triggerAction() Function:**
- Accept issueId parameter to track which issue is being processed
- Disable button immediately upon click
- Create status display element (spinner + text)
- Store action metadata in actionInProgress map
- Initiate aggressive polling (2-5 second intervals) for session data

**New renderActionStatus() Function:**
- Receive active sessions and matching issue ID
- Find session linked to specific action
- Display inline status with:
  - Animated spinner icon
  - Message: "⏳ Running – Issue #[id]: [title]"
  - Elapsed time counter
  - Optional: show agent/session ID for debugging

**Enhanced Session Polling During Action:**
- When action in progress, increase poll frequency from 10s → 2s
- Match sessions by sessionId or userName
- Detect session inactivity (>5s without updates)
- Clear status and re-enable button after timeout

**Button Lock Pattern:**
```html
<!-- Before action -->
<button class="action-btn" onclick="triggerAction(...)">Start Triage</button>

<!-- During action -->
<button class="action-btn disabled" disabled onclick="">
  <span class="action-status">⏳ Running...</span>
  Issue #123: Feature request
</button>

<!-- After action -->
<button class="action-btn" onclick="triggerAction(...)">Start Triage</button>
```

#### 2. Backend - API Enhancement (Program.cs)

**Enhance `/api/interact` to accept and tag sessions:**
```csharp
// Accept optional issueId to correlate session with action
POST /api/interact {
  message: "...",
  sessionId: "dashboard-action-123", // NEW: unique ID linking session to button action
  issueId: "290",                     // NEW: issue being acted upon
  userName: "Dashboard-User"
}
```

**SessionService Enhancement:**
- Add optional `CurrentIssueId` to SessionInfo
- Return current issue being processed if available
- Update `/api/sessions` response to include issue context

**New SessionInfo Structure:**
```csharp
public class SessionInfo
{
    public string SessionId { get; set; }
    public int MessageCount { get; set; }
    public DateTime LastActivity { get; set; }
    public string LastRole { get; set; }
    public string? CurrentIssueId { get; set; }  // NEW
    public string? CurrentIssueTitle { get; set; } // NEW
}
```

#### 3. State Flow

**On Button Click:**
1. User clicks action button (e.g., "Start Triage")
2. Frontend captures issueId, stores in actionInProgress map
3. Generate unique sessionId: `dashboard-action-${issueId}-${timestamp}`
4. Disable button visually
5. Create status display element (injected into DOM)
6. POST /api/interact with sessionId + issueId
7. Begin polling /api/sessions every 2 seconds

**During Execution:**
1. SessionService tracks active session
2. Orchestrator runs agent loop
3. Session messages accumulate
4. Dashboard polls and finds matching session
5. Update status display with elapsed time
6. User sees: "⏳ Running – Processing Issue #290: Feature request"

**On Completion:**
1. Agent finishes, returns response
2. Session continues but becomes inactive after 5 seconds
3. Dashboard detects inactivity timeout
4. Clear status display
5. Re-enable button
6. Show success toast if needed

---

## Implementation Roadmap

### Phase 1: Frontend Enhancement (Sub-issue)
- [ ] Add `actionInProgress` state management to dashboard.html
- [ ] Enhance `triggerAction()` to accept issueId and lock button
- [ ] Create `renderActionStatus()` to display inline feedback
- [ ] Implement aggressive polling during action execution
- [ ] Add CSS styling for action status display (spinner, colors)
- [ ] Test with mock session data

### Phase 2: Backend API Enhancement (Sub-issue)
- [ ] Modify `/api/interact` endpoint to accept issueId parameter
- [ ] Update SessionService to track CurrentIssueId
- [ ] Enhance `/api/sessions` response with issue context
- [ ] Update SessionInfo class with new fields
- [ ] Ensure backward compatibility with existing clients

### Phase 3: Integration & Testing (Sub-issue)
- [ ] End-to-end testing: button click → agent execution → feedback display
- [ ] Verify button re-enabling after timeout
- [ ] Test multiple simultaneous actions (if supported)
- [ ] Performance testing: polling overhead
- [ ] Browser compatibility testing

### Phase 4: Polish & Deployment (Sub-issue)
- [ ] Update dashboard CSS for status indicators
- [ ] Add accessibility attributes (ARIA labels)
- [ ] Document API changes
- [ ] User acceptance testing

---

## Data Flow Diagram

```
User Action
    ↓
[Click "Start Triage"] → issueId: "290"
    ↓
Store in actionInProgress["290"]
    ↓
triggerAction() → disable button + show spinner
    ↓
POST /api/interact {
  message: "Start triage on issue #290",
  sessionId: "dashboard-action-290-1234567",
  issueId: "290"
}
    ↓
SessionService tracks session
Orchestrator runs agent loop
    ↓
(Polling: GET /api/sessions every 2s)
    ↓
Response: [{
  sessionId: "dashboard-action-290-1234567",
  messageCount: 5,
  lastActivity: "2024-01-15T10:30:45Z",
  currentIssueId: "290",
  currentIssueTitle: "improve dashboard feedback"
}]
    ↓
Dashboard finds matching session
renderActionStatus() updates DOM with:
"⏳ Running – Issue #290: improve dashboard feedback (3s)"
    ↓
Agent completes → Session messageCount stable
No new activity for 5 seconds → Timeout detected
    ↓
Clear status → Re-enable button → Show success toast
```

---

## Risk Analysis

### Technical Risks

| Risk | Impact | Mitigation |
|------|--------|-----------|
| Polling overhead (many active sessions) | Medium | Implement exponential backoff; only poll when action in progress |
| Session/Issue mismatch in UI | Low | Correlate via unique sessionId; add logging |
| Race condition: button re-enabling | Low | Use timestamp-based timeout; atomic state updates |
| Memory leak (actionInProgress map grows) | Low | Auto-clean entries after 1 minute |

### User Experience Risks

| Risk | Impact | Mitigation |
|------|--------|-----------|
| Status display blocks other UI | Low | Position as overlay/toast; non-blocking |
| Unclear when status expires | Low | Add "(times out in 30s)" hint |
| Users spam button thinking it failed | Medium | Clear disabled state; show "Sending..." feedback |

---

## Testing Strategy

### Unit Tests (Backend)
- [ ] SessionService tracks CurrentIssueId correctly
- [ ] `/api/sessions` response includes issue context
- [ ] Backward compatibility: old clients still work

### Integration Tests (Backend)
- [ ] POST /api/interact with issueId creates properly tagged session
- [ ] Multiple issues with different sessionIds tracked independently
- [ ] Session cleanup works after inactivity

### UI Tests (Frontend)
- [ ] Button disabled immediately on click
- [ ] Status display appears within 1 second
- [ ] Status clears after 5s inactivity
- [ ] Button re-enables and can be clicked again
- [ ] Polling stops after action completes (no zombie polls)

### E2E Tests
- [ ] End-to-end: click button → see status → completion → button re-enabled
- [ ] Multiple users/sessions don't interfere with each other
- [ ] Performance: dashboard remains responsive with multiple active sessions

---

## Success Criteria

✅ **Functional:**
- Users see real-time feedback when clicking action buttons
- Status clearly shows which issue is being processed
- Buttons are disabled during execution (prevents duplicates)
- Status clears within 5-10 seconds of completion

✅ **Performance:**
- Dashboard response time: <100ms for button click
- Polling adds <5% CPU/network overhead
- No visible lag in dashboard rendering

✅ **Reliability:**
- Buttons always re-enable (no stuck disabled state)
- No race conditions in concurrent scenarios
- Graceful degradation if session tracking fails

---

## Future Enhancements

- **Progress Indicators:** Show agent's sub-step progress (e.g., "3/5 checks completed")
- **Live Agent Output:** Stream agent thinking/output to dashboard
- **Undo/Cancel:** Allow user to cancel long-running actions
- **Retry Logic:** Automatic retry on failure with exponential backoff
- **Webhook Notifications:** Notify user when action completes (Mattermost, email)

---

## References

- Issue #290: Dashboard improve user feedback for running agent actions
- Current Dashboard: `Abo.Pm/wwwroot/dashboard/index.html`
- SessionService: `Abo.Core/Core/SessionService.cs`
- API Endpoint: `Abo.Pm/Program.cs` (lines 146-175, 364-386)

---

## Sign-Off

**Planned by:** Software Architect  
**Status:** Ready for Development  
**Next Step:** Create sub-issues for frontend and backend implementation