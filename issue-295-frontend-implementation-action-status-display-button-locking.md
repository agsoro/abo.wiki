# Issue #295: Frontend Implementation – Action Status Display & Button Locking

**Status:** Ready for Development  
**Type:** Feature – Frontend  
**Size:** M (Medium, ~2 days)  
**Parent:** Issue #290  
**Target File:** `Abo.Pm/wwwroot/dashboard/index.html`

---

## Objective

Implement real-time action status display and button locking on the dashboard to provide users with visual feedback when they trigger agent actions. Users should see:
- Immediate visual feedback that an action is in progress
- Display of which issue is being processed
- Animated spinner with elapsed time counter
- Button remains locked until the action completes or times out

---

## Current State Analysis

### Existing Implementation
- **Action Buttons:** Located in issue rows with `onclick="triggerAction(...)"` handler
- **Current triggerAction() Function:**
  - Only temporarily disables button and changes text to "⏳ Sending..." and "✅ Sent!" / "❌ Error"
  - Re-enables after 2 seconds hardcoded timeout
  - No correlation with session tracking
  - No tracking of in-flight actions
  - No status display beyond button text

- **Session Polling:** Executes every 10 seconds
  - Fetches `/api/sessions` endpoint
  - Returns list of active sessions
  - Currently not correlated with specific button actions

- **Limitations:**
  - Users can't see if agent is actually executing long-running tasks
  - No indication of which issue is being processed
  - Button re-enables too quickly (2s) vs. actual agent execution (could be 10-30s+)
  - Polling frequency is static, not optimized for action feedback

---

## Requirements & Acceptance Criteria

### FR-1: Action State Tracking ✅
- [ ] Create `actionInProgress` object to track in-flight actions per issueId
- [ ] Store structure: `{ issueId: { actionType, sessionId, startTime, statusElement, pollInterval } }`
- [ ] Clean up entries after action completes or timeout (>10 seconds inactivity)
- [ ] Support concurrent actions on different issues

### FR-2: Button Locking & Status Display ✅
- [ ] **Disable button immediately** on click with visual feedback
- [ ] Generate unique sessionId: `dashboard-action-${issueId}-${timestamp}`
- [ ] Create inline status display element with:
  - Animated spinner icon or hourglass emoji (⏳)
  - Message format: "⏳ Running – Issue #[id]: [title]"
  - Elapsed time counter (updates every 1 second)
  - Non-blocking overlay/toast positioning
- [ ] Re-enable button after timeout (5-10 seconds of inactivity) or manual cleanup

### FR-3: Enhanced Polling ✅
- [ ] Increase poll frequency from 10s → 2-5s **only while actions are in progress**
- [ ] Match polling results to actions via sessionId
- [ ] Detect session inactivity (>5 seconds without activity updates)
- [ ] Stop aggressive polling when no actions are active
- [ ] Clean up polling intervals on action completion

### FR-4: Timeout & Cleanup ✅
- [ ] Auto-timeout actions after 10 seconds of inactivity
- [ ] Clear status display on timeout
- [ ] Re-enable button for user to retry
- [ ] Prevent memory leaks: auto-clean actionInProgress map entries

### FR-5: Accessibility & UX ✅
- [ ] Add ARIA labels for screen readers
- [ ] Clear visual indication of disabled button state
- [ ] Ensure status display doesn't block other UI interactions
- [ ] Show informative messages to user

---

## Technical Implementation Plan

### Phase 1: State Management

**Add to top of script section (after variable declarations):**

```javascript
// ── Action Status Tracking ────────────────────────────────────────────
let actionInProgress = {};  // { issueId: { actionType, sessionId, startTime, statusElement, pollInterval } }

/**
 * Initialize or retrieve action tracking entry for an issue
 * @param {string} issueId - Issue ID
 * @returns {Object} Action tracking object
 */
function getOrCreateActionEntry(issueId) {
    if (!actionInProgress[issueId]) {
        actionInProgress[issueId] = {
            actionType: null,
            sessionId: null,
            startTime: null,
            statusElement: null,
            pollInterval: null
        };
    }
    return actionInProgress[issueId];
}

/**
 * Clean up completed action entry
 * @param {string} issueId - Issue ID to clean up
 */
function cleanupActionEntry(issueId) {
    const action = actionInProgress[issueId];
    if (action) {
        if (action.pollInterval) {
            clearInterval(action.pollInterval);
        }
        if (action.statusElement && action.statusElement.parentNode) {
            action.statusElement.remove();
        }
        delete actionInProgress[issueId];
    }
}

/**
 * Check if any actions are currently in progress
 * @returns {boolean} True if any action is active
 */
function hasActiveActions() {
    return Object.keys(actionInProgress).length > 0;
}

/**
 * Get list of currently active issueIds
 * @returns {string[]} Array of issueIds with active actions
 */
function getActiveIssueIds() {
    return Object.keys(actionInProgress);
}
```

### Phase 2: Status Display Rendering

**Add new function to render action status:**

```javascript
// ── Status Display Rendering ──────────────────────────────────────────

/**
 * Create and render inline status display for an action
 * @param {string} issueId - Issue ID being processed
 * @param {string} issueTitle - Issue title for display
 * @returns {HTMLElement} Status display element
 */
function createStatusDisplay(issueId, issueTitle) {
    // Create container
    const statusDiv = document.createElement('div');
    statusDiv.className = 'action-status';
    statusDiv.setAttribute('aria-live', 'polite');
    statusDiv.setAttribute('aria-label', `Action in progress for issue ${issueId}`);
    
    // Create spinner (using hourglass emoji)
    const spinner = document.createElement('span');
    spinner.className = 'action-status-spinner';
    spinner.textContent = '⏳';
    
    // Create message text
    const message = document.createElement('span');
    message.className = 'action-status-message';
    message.textContent = `Running – Issue #${escapeHtml(issueId)}: ${escapeHtml(issueTitle)}`;
    
    // Create elapsed time counter
    const elapsed = document.createElement('span');
    elapsed.className = 'action-status-elapsed';
    elapsed.textContent = '(0s)';
    
    // Assemble
    statusDiv.appendChild(spinner);
    statusDiv.appendChild(message);
    statusDiv.appendChild(elapsed);
    
    // Insert into document (positioned as toast/overlay)
    document.body.appendChild(statusDiv);
    
    // Start elapsed time counter
    const action = actionInProgress[issueId];
    if (action) {
        const startTime = Date.now();
        const counterInterval = setInterval(() => {
            const elapsed_s = Math.floor((Date.now() - startTime) / 1000);
            elapsed.textContent = `(${elapsed_s}s)`;
            
            // Auto-cleanup after timeout (10 seconds of polling without updates)
            if (elapsed_s > 10) {
                clearInterval(counterInterval);
                cleanupActionEntry(issueId);
                
                // Re-enable the button
                const btn = document.querySelector(`button[onclick*="triggerAction('${escapeHtml(issueId)}"]`);
                if (btn) {
                    btn.disabled = false;
                    btn.textContent = btn.getAttribute('data-original-text') || 'Action';
                }
            }
        }, 1000);
        
        action.elapsedInterval = counterInterval;
    }
    
    return statusDiv;
}

/**
 * Update status display with session polling results
 * @param {string} issueId - Issue ID
 * @param {Object} session - Session data from /api/sessions
 */
function updateStatusDisplay(issueId, session) {
    const action = actionInProgress[issueId];
    if (!action || !action.statusElement) return;
    
    const elapsed = action.statusElement.querySelector('.action-status-elapsed');
    if (elapsed && action.startTime) {
        const elapsed_s = Math.floor((Date.now() - action.startTime) / 1000);
        elapsed.textContent = `(${elapsed_s}s)`;
    }
}
```

### Phase 3: Enhanced triggerAction() Function

**Replace existing triggerAction() with enhanced version:**

```javascript
// ── Enhanced Action Trigger ───────────────────────────────────────────

/**
 * Enhanced trigger action with status display and button locking
 * Called from dashboard issue row buttons
 * @param {string} issueId - Issue ID
 * @param {string} actionType - Type of action (triage, release, develop)
 */
async function triggerAction(issueId, actionType) {
    const btn = event.currentTarget;
    
    // Prevent multiple simultaneous actions on same issue
    if (actionInProgress[issueId]) {
        console.warn(`Action already in progress for issue #${issueId}`);
        return;
    }
    
    // Find issue title from DOM
    const issueRow = btn.closest('.issue-row');
    const issueTitle = issueRow?.querySelector('.issue-title')?.textContent || `Issue #${issueId}`;
    
    // Store original button text
    btn.setAttribute('data-original-text', btn.textContent);
    
    // Initialize action tracking
    const action = getOrCreateActionEntry(issueId);
    action.actionType = actionType;
    action.startTime = Date.now();
    
    // Generate unique sessionId
    const timestamp = Date.now();
    action.sessionId = `dashboard-action-${issueId}-${timestamp}`;
    
    // Disable button immediately
    btn.disabled = true;
    btn.textContent = '⏳ Sending...';
    
    // Create and display status
    action.statusElement = createStatusDisplay(issueId, issueTitle);
    
    // Build command message
    const commands = {
        triage:  `Start triage on issue #${issueId}`,
        release: `Start release planning for issue #${issueId}`,
        develop: `Continue development on issue #${issueId}`
    };
    
    try {
        // Send request to backend with sessionId and issueId
        const response = await fetch('/api/interact', {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify({
                message: commands[actionType],
                sessionId: action.sessionId,  // NEW: pass sessionId to backend
                issueId: issueId,             // NEW: pass issueId to backend
                userName: 'Dashboard'
            })
        });
        
        if (!response.ok) {
            throw new Error('Request failed');
        }
        
        btn.textContent = '✅ Sent! Waiting...';
        
        // Start aggressive polling (2-5 second intervals) while action in progress
        // Polling will continue until inactivity timeout or manual cleanup
        // (see enhanced fetchData/polling logic below)
        
    } catch (err) {
        console.error('Error triggering action:', err);
        btn.textContent = '❌ Error';
        
        // Show error toast
        showToast(`Failed to start ${actionType} for issue #${issueId}`, 'error');
        
        // Clean up on error
        setTimeout(() => {
            cleanupActionEntry(issueId);
            btn.disabled = false;
            btn.textContent = btn.getAttribute('data-original-text') || 'Action';
        }, 2000);
    }
}
```

### Phase 4: Enhanced Polling Logic

**Modify fetchData() and add aggressive polling:**

```javascript
// ── Enhanced Data Fetching with Aggressive Polling ────────────────────

let normalPollingInterval = null;
let aggressivePollingInterval = null;

/**
 * Start aggressive polling (2-5 second intervals) when actions are in progress
 */
function startAggressivePolling() {
    if (aggressivePollingInterval) {
        return;  // Already running
    }
    
    aggressivePollingInterval = setInterval(async () => {
        if (!hasActiveActions()) {
            // No more active actions, stop aggressive polling
            if (aggressivePollingInterval) {
                clearInterval(aggressivePollingInterval);
                aggressivePollingInterval = null;
            }
            return;
        }
        
        // Poll sessions every 2-3 seconds while actions in progress
        try {
            const sessionsRes = await fetch('/api/sessions');
            if (!sessionsRes.ok) return;
            
            activeSessions = await sessionsRes.json();
            
            // Match sessions to actions by sessionId
            const activeIssueIds = getActiveIssueIds();
            activeIssueIds.forEach(issueId => {
                const action = actionInProgress[issueId];
                if (!action) return;
                
                // Find session matching this action's sessionId
                const session = activeSessions.find(s => s.sessionId === action.sessionId);
                
                if (session) {
                    // Session is still active, update elapsed time display
                    updateStatusDisplay(issueId, session);
                } else {
                    // Session not found - agent may have completed
                    // Wait for inactivity timeout to clean up
                }
            });
            
        } catch (err) {
            console.error('Error in aggressive polling:', err);
        }
    }, 2500);  // Poll every 2.5 seconds
}

/**
 * Enhanced fetchData with support for aggressive polling
 */
async function fetchData() {
    try {
        const [issuesRes, sessionsRes] = await Promise.all([
            fetch('/api/issues'),
            fetch('/api/sessions')
        ]);
        
        allIssues = await issuesRes.json();
        activeSessions = await sessionsRes.json();
        
        renderAllSections();
        updateSummaryCards();
        updateLiveIndicator();
        document.getElementById('last-updated').textContent =
            `Last updated: ${new Date().toLocaleTimeString('en-US')}`;
        
        // Start aggressive polling if there are active actions
        if (hasActiveActions()) {
            startAggressivePolling();
        }
        
    } catch (err) {
        document.getElementById('status-dot').className = '';
        document.getElementById('status-text').textContent = 'Error';
        console.error('Error loading dashboard data:', err);
    }
}

// Keep existing 10-second polling interval for general data refresh
// It will run in parallel with aggressive polling
// Replace existing: setInterval(fetchData, 10000);
fetchData();
normalPollingInterval = setInterval(fetchData, 10000);

// On page unload, clean up all intervals and actions
window.addEventListener('beforeunload', () => {
    if (normalPollingInterval) clearInterval(normalPollingInterval);
    if (aggressivePollingInterval) clearInterval(aggressivePollingInterval);
    getActiveIssueIds().forEach(issueId => {
        cleanupActionEntry(issueId);
    });
});
```

### Phase 5: CSS Styling for Status Display

**Add to `<style>` section in `<head>`:**

```css
/* Action Status Display ────────────────────────────────────────────── */
.action-status {
    position: fixed;
    top: 2rem;
    right: 2rem;
    background-color: var(--surface-color);
    border: 1px solid var(--primary-color);
    border-left: 3px solid var(--primary-color);
    border-radius: 0.5rem;
    padding: 1rem 1.25rem;
    font-size: 0.875rem;
    z-index: 250;
    box-shadow: 0 4px 12px rgba(59, 130, 246, 0.3);
    animation: statusSlideIn 0.3s ease-out;
    display: flex;
    align-items: center;
    gap: 0.75rem;
    white-space: nowrap;
    max-width: 400px;
}

@keyframes statusSlideIn {
    from {
        transform: translateX(20px);
        opacity: 0;
    }
    to {
        transform: translateX(0);
        opacity: 1;
    }
}

.action-status-spinner {
    display: inline-block;
    font-size: 1.25rem;
    animation: spin 2s linear infinite;
    flex-shrink: 0;
}

@keyframes spin {
    0% { transform: rotate(0deg); }
    100% { transform: rotate(360deg); }
}

.action-status-message {
    flex: 1;
    min-width: 200px;
    overflow: hidden;
    text-overflow: ellipsis;
    color: var(--text-color);
}

.action-status-elapsed {
    color: var(--text-muted);
    font-size: 0.75rem;
    flex-shrink: 0;
}

/* Button Disabled State Enhancement ────────────────────────────────── */
.action-btn:disabled {
    opacity: 0.5;
    cursor: not-allowed;
    background-color: var(--primary-color);
    animation: pulse 1.5s ease-in-out infinite;
}

@keyframes pulse {
    0%, 100% {
        opacity: 0.5;
    }
    50% {
        opacity: 0.7;
    }
}

/* Accessibility: Focus styles for disabled buttons ─────────────────── */
.action-btn:disabled:focus {
    outline: 2px solid var(--primary-color);
    outline-offset: 2px;
}
```

---

## Implementation Checklist

### Setup & Initialization ✅
- [ ] Add `actionInProgress` state object at top of script
- [ ] Create helper functions: `getOrCreateActionEntry()`, `cleanupActionEntry()`, `hasActiveActions()`, `getActiveIssueIds()`

### Status Display ✅
- [ ] Implement `createStatusDisplay()` function with DOM creation and elapsed time counter
- [ ] Implement `updateStatusDisplay()` function for polling integration
- [ ] Add ARIA attributes for accessibility

### Enhanced triggerAction() ✅
- [ ] Replace existing function with enhanced version
- [ ] Add issueId and sessionId parameters to POST request
- [ ] Generate unique sessionId format: `dashboard-action-${issueId}-${timestamp}`
- [ ] Implement immediate button disable with visual feedback
- [ ] Add error handling and user-facing messages

### Enhanced Polling ✅
- [ ] Implement `startAggressivePolling()` function
- [ ] Modify `fetchData()` to trigger aggressive polling when actions active
- [ ] Add session matching logic by sessionId
- [ ] Implement cleanup when no actions remain
- [ ] Add page unload cleanup

### Styling ✅
- [ ] Add CSS for `.action-status` container
- [ ] Add spinner animation (`@keyframes spin`)
- [ ] Add status slide-in animation (`@keyframes statusSlideIn`)
- [ ] Enhance button disabled state with pulse animation
- [ ] Ensure responsive design (max-width, overflow handling)
- [ ] Add accessibility focus styles

### Testing ✅
- [ ] [ ] Manual click action button → verify button disables, status displays with spinner
- [ ] [ ] Verify status message format: "⏳ Running – Issue #[id]: [title]"
- [ ] [ ] Verify elapsed time counter increments every 1 second
- [ ] [ ] Verify status display is non-blocking overlay
- [ ] [ ] Wait 5-10 seconds → verify button re-enables, status clears
- [ ] [ ] Trigger multiple actions on different issues concurrently
- [ ] [ ] Verify polling frequency increases from 10s to 2-3s while action in progress
- [ ] [ ] Verify polling stops when action completes (check browser network tab)
- [ ] [ ] Test network failure: button should show error and re-enable
- [ ] [ ] Test browser refresh while action in progress → verify cleanup
- [ ] [ ] Browser console: verify no JavaScript errors
- [ ] [ ] Browser DevTools: verify no memory leaks (actionInProgress map cleans up)
- [ ] [ ] Test accessibility: Tab navigation, screen reader support

---

## Integration Points

### Backend API (`/api/interact`) – Issue #296
- Expects optional `sessionId` and `issueId` parameters in POST request
- Should return success (200 OK) to confirm action started
- Backend will handle session creation and tagging

### Session Service (`/api/sessions`) – Issue #296
- Should return `currentIssueId` and `currentIssueTitle` in response (if available)
- Response format:
  ```json
  {
    "sessionId": "dashboard-action-290-1234567",
    "messageCount": 5,
    "lastActivity": "2024-01-15T10:30:45Z",
    "currentIssueId": "290",
    "currentIssueTitle": "improve dashboard feedback"
  }
  ```

### Browser Compatibility
- Modern browsers (Chrome, Firefox, Safari, Edge)
- ES6+ JavaScript support
- CSS Grid and Flexbox support
- No external dependencies required

---

## Performance Targets

| Metric | Target | Notes |
|--------|--------|-------|
| Button disable time | <50ms | Immediate visual feedback |
| Status display render | <200ms | Creation of DOM elements |
| Polling frequency during action | 2-5s | Increased from normal 10s |
| Total UI response | <100ms | Overall button click latency |
| Memory overhead | <1MB | Per active action entry |
| Browser scroll/interaction lag | None | Non-blocking overlay |

---

## Error Handling

### Network Failure
- Catch error in try/catch block
- Show error toast: "Failed to start [action] for issue #[id]"
- Set button text to "❌ Error"
- Re-enable button after 2 seconds
- Clean up action entry

### Session Not Found
- If polling doesn't find matching sessionId after 5 seconds
- Status display continues running (elapsed time updates)
- Auto-cleanup after 10-second inactivity timeout
- Button re-enables for retry

### Multiple Actions on Same Issue
- Prevent via check: `if (actionInProgress[issueId])`
- Log warning to console
- Return early without triggering new action

---

## Future Enhancements

1. **Toast Notification System**: Replace fixed-position overlay with toast queue
2. **Cancellation**: Add "Cancel Action" button to status display
3. **Progress Indicators**: Show agent's sub-step progress (e.g., "3/5 checks completed")
4. **Live Output Streaming**: Stream agent thinking/output to status display
5. **Sound Notification**: Beep on action completion
6. **Persistent Status Log**: Keep history of recent actions in separate panel

---

## Related Documents

- **Parent Issue:** #290 – Dashboard Agent Feedback Architecture
- **Backend Issue:** #296 – Backend API Enhancement for Issue Tracking
- **Testing Issue:** #297 – Integration & E2E Testing
- **Documentation Issue:** #298 – API & User Guide Documentation
- **Wiki:** `issue-290-dashboard-agent-feedback-technical-architecture.md`

---

## Sign-Off

**Specification Version:** 1.0  
**Created by:** Software Architect  
**Date:** 2024  
**Status:** Ready for Developer Implementation

### Next Steps
1. Developer reviews this specification
2. Developer implements changes according to checklist
3. Developer creates local test scenarios (manual testing)
4. Developer submits PR with comprehensive testing results
5. Testing team executes Issue #297 (E2E validation)

---

## Code Reference

### Key Functions to Implement
- `getOrCreateActionEntry(issueId)` – Initialize action tracking
- `cleanupActionEntry(issueId)` – Clean up completed action
- `hasActiveActions()` – Check if any action active
- `getActiveIssueIds()` – Get list of active issueIds
- `createStatusDisplay(issueId, issueTitle)` – Render status UI
- `updateStatusDisplay(issueId, session)` – Update during polling
- `triggerAction(issueId, actionType)` – Enhanced button handler
- `startAggressivePolling()` – Increase polling frequency
- `fetchData()` – Modified with aggressive polling trigger

### Key Variables
- `actionInProgress = {}` – Central state object
- `aggressivePollingInterval` – Handle for aggressive polling interval
- `normalPollingInterval` – Handle for normal 10s polling interval

---

## File Modifications

**Files to Modify:**
- `Abo.Pm/wwwroot/dashboard/index.html` (frontend – this issue)

**Files to be Modified by Backend:**
- `Abo.Core/Core/SessionService.cs` (Issue #296)
- `Abo.Pm/Program.cs` – `/api/interact` endpoint (Issue #296)

---

## Acceptance Criteria Checklist

✅ **Functional Requirements**
- [ ] Button disables immediately on click
- [ ] Status displays within 200ms
- [ ] Spinner animation runs smoothly
- [ ] Elapsed time counter updates every 1 second
- [ ] Status message format correct: "⏳ Running – Issue #[id]: [title]"
- [ ] Button re-enables after 10s inactivity timeout
- [ ] Status display is non-blocking overlay
- [ ] Multiple concurrent actions work independently

✅ **Performance Requirements**
- [ ] UI response <100ms for button click
- [ ] Polling increases to 2-5s during action (vs 10s normal)
- [ ] Polling stops when action completes (no zombie polls)
- [ ] No noticeable lag in dashboard rendering
- [ ] Memory clean-up working (no leaks in DevTools)

✅ **Quality Requirements**
- [ ] No JavaScript errors in console
- [ ] Responsive design (works at 320px to 2560px width)
- [ ] Accessible to keyboard and screen readers
- [ ] Browser compatibility: Chrome, Firefox, Safari, Edge
- [ ] Works with slow network (3G simulation)
- [ ] Graceful degradation on errors

---

## Developer Notes

### Before Starting
1. Review the parent architecture document: `issue-290-dashboard-agent-feedback-technical-architecture.md`
2. Understand current dashboard implementation and existing `triggerAction()` function
3. Review backend API contract expectations (Issue #296)

### During Implementation
1. Test frequently with browser DevTools (Network tab, Console, Memory)
2. Use keyboard shortcuts (F12) to monitor polling frequency
3. Verify actionInProgress cleanup between test runs
4. Document any deviations from spec with comments

### After Completion
1. Run manual testing checklist above
2. Take screenshots of status display for PR documentation
3. Record a short video showing button click → status display → timeout → button re-enable
4. Submit PR with links to testing evidence
5. Coordinate with Issue #296 (backend) for integration testing

---

**END OF SPECIFICATION**
