# Dashboard Agent Feedback

## Overview

The Dashboard Agent Feedback feature provides real-time visual feedback when you trigger agent actions from the ABO dashboard. When you click an action button (such as "Start Triage" or "Plan Solution"), the system immediately shows you that your request is being processed and tracks its progress until completion.

This feedback system addresses a common user experience challenge: knowing whether an action was successfully submitted and is currently being processed by an agent. Without this feedback, users might click the button multiple times (potentially causing duplicate actions) or remain uncertain about whether their request was received.

The feature automatically handles the coordination between the dashboard interface and the backend agent system, providing transparency throughout the action lifecycle. It includes button locking to prevent duplicate submissions, a floating status overlay showing real-time progress, and automatic cleanup when actions complete.

## How to Use

Using the Dashboard Agent Feedback feature is straightforward:

1. **Navigate to the dashboard** — Open the ABO dashboard in your web browser. You'll see a list of issues organized by project, with action buttons appropriate to each issue's current workflow step.

2. **Find an issue you want to act on** — Locate the issue you need to process. Issues are grouped by project (such as "Requested" or "Current Release"), and each issue row contains action buttons based on its current state.

3. **Click an action button** — Click one of the available action buttons such as "Start Triage", "Plan Solution", or "Continue Development". The button will immediately respond to your click.

4. **Observe the feedback** — Watch for the button's state change and the status overlay that appears. These visual indicators confirm your action is being processed.

5. **Wait for completion** — The system tracks your action independently and automatically cleans up the feedback when the agent completes its work, or after a 10-second timeout if no activity is detected.

After triggering an action, you can continue using the dashboard for other tasks. Multiple actions can be triggered simultaneously on different issues.

## What You'll See

### Button States

The action buttons on the dashboard progress through distinct visual states during an action's lifecycle:

| State | Appearance | Description |
|-------|------------|-------------|
| **Default** | Blue button with action label (e.g., "Start Triage") | Ready to receive a click |
| **Sending** | Disabled, grayed out, shows "⏳ Sending..." | Action has been triggered, waiting for server acknowledgment |
| **Waiting** | Disabled, shows "✅ Sent! Waiting..." | Server confirmed receipt, agent is processing |
| **Error** | Disabled, shows "❌ Error" briefly | Something went wrong; button re-enables after 2 seconds |
| **Complete** | Returns to default state | Action finished or timed out; button is available again |

The button becomes disabled within milliseconds of your click to prevent accidental double-clicks. This button locking mechanism ensures that each action is submitted exactly once, even if the backend takes time to respond. The disabled state includes a subtle pulsing animation to indicate the button is temporarily unavailable.

### Status Overlay

A floating overlay appears in the bottom-right corner of your screen shortly after you trigger an action. This overlay provides ongoing status information without disrupting your workflow.

**Position:** Fixed position in the bottom-right corner of the viewport. The overlay does not interfere with dashboard content or scrolling, and sits above other UI elements.

**Content:** The status overlay contains three key elements:
- **Animated spinner** — A spinning hourglass icon (⏳) indicates that work is actively happening on the backend
- **Running message** — Text displaying the issue being processed in the format: "Running – Issue #[id]: [title]"
- **Elapsed time counter** — A live counter showing how long the action has been running, formatted as "(Xs)" where X is the number of seconds elapsed

**Animation:** When the status overlay appears, it slides in from the right side with a smooth animation. This draws attention to the new status element without being jarring. The spinner icon continuously rotates while the action is in progress.

**Non-blocking design:** The overlay uses a semi-transparent background and modest sizing to ensure it doesn't obscure important dashboard content. You can interact with any part of the dashboard while the overlay is visible. The overlay has ARIA live region attributes for screen reader accessibility.

### Timing Behavior

The feedback system is designed for responsiveness while avoiding excessive server load:

| Event | Timing | Details |
|-------|--------|---------|
| Button disables | Immediate (<100ms) | Button becomes unresponsive the moment you click |
| Status appears | Within 200ms | Overlay slides into view shortly after button state change |
| Server confirmation | Within 2 seconds | Button text changes to "Sent! Waiting..." when server responds |
| Polling interval (active) | Every 2.5 seconds | While an action is active, the dashboard checks server status |
| Polling interval (normal) | Every 10 seconds | When no actions are in progress |
| Auto-cleanup timeout | 10 seconds | If no activity is detected for 10 seconds, the system assumes the action is complete and cleans up |

The aggressive polling frequency (2.5 seconds) during active actions ensures you receive timely updates without overwhelming the server. The dashboard automatically switches between aggressive polling (during active actions) and normal polling (when idle) to optimize resource usage.

## Session Tracking

Behind the scenes, the system tracks each action using a unique session identifier. When you click an action button, the dashboard:

1. **Generates a session ID** — Creates a unique identifier in the format `dashboard-action-{issueId}-{timestamp}` (e.g., `dashboard-action-290-1705318245000`)

2. **Sends context to the backend** — The API request includes the session ID, issue ID, and issue title, allowing the backend to track which issue the agent is working on

3. **Polls for status updates** — The frontend polls the `/api/sessions` endpoint every 2.5 seconds, matching sessions by their unique session ID

4. **Links to live agent section** — Active sessions appear in the "🤖 Live Agent Sessions" section at the bottom of the dashboard, with a clickable link to the issue being processed

This session tracking enables the dashboard to correlate button clicks with backend agent work, and provides the infrastructure for features like the live agent sessions overview.

## Multiple Actions

The Dashboard Agent Feedback system can handle multiple concurrent actions on different issues. Each action operates independently with its own:

- **Button state** — Each clicked button disables separately
- **Status overlay** — Each action displays its own status indicator (multiple overlays can appear simultaneously)
- **Session tracking** — Each action has a unique session identifier
- **Timeout tracking** — Each action has its own inactivity timer
- **Elapsed counter** — Each action tracks its own elapsed time independently

This means you can trigger triage on one issue, start release planning on another, and continue development on a third—all simultaneously. The system tracks each action's progress independently and cleans up each one when it completes or times out.

For example, if you click "Start Triage" on Issue #205 and "Plan Solution" on Issue #210 at nearly the same time, you'll see:
- Both buttons disabled with their respective state text
- Two status overlays showing progress for each issue
- Independent elapsed time counters for each action (e.g., "(3s)" and "(5s)")
- Individual cleanup when each action completes or times out

The system can handle this without interference because each action maintains its own state in the `actionInProgress` tracking object.

## Visual Examples

The following placeholders indicate where screenshots would appear in the documentation:

- **[Screenshot: Default button state]** — Shows an issue row with blue action buttons in their default enabled state, ready for user interaction.

- **[Screenshot: Button during action]** — Shows a button that has been clicked and is now disabled, displaying "⏳ Sending..." with the grayed-out styling and pulse animation.

- **[Screenshot: Status overlay]** — Shows the floating status overlay in the bottom-right corner, displaying the spinner, running message with issue details, and elapsed time counter.

- **[Screenshot: After completion]** — Shows the dashboard after an action completes, with the button returned to its default state and the status overlay cleared.

## Live Agent Sessions

The dashboard includes a "🤖 Live Agent Sessions" section at the bottom that displays all active agent sessions. When you trigger an action, it creates a session that appears in this section. Sessions linked to your dashboard actions show:

- **Session ID** — The unique identifier for the session (e.g., `dashboard-action-290-1705318245000`)
- **Issue link** — A clickable badge showing the issue number being processed, which navigates directly to that issue in the dashboard
- **Message count** — The number of messages exchanged in the session
- **Activity time** — How recently the agent was active (e.g., "5s ago", "2m ago")

You can expand or collapse this section using the arrow toggle. Clicking an issue link in this section will scroll the dashboard to that issue and briefly highlight it.

## Troubleshooting

### Button Stays Disabled

**Symptom:** After clicking an action button, it remains disabled and doesn't re-enable.

**Possible causes:**
- The backend is processing a complex task that takes longer than 10 seconds
- A network issue prevented the completion signal from reaching the dashboard
- The session timed out but cleanup didn't trigger properly

**Solution:** The system includes a 10-second auto-recovery timeout. If no activity is detected for 10 seconds, the button will automatically re-enable and the status overlay will clear. Simply wait for this timeout, or refresh the page to immediately reset all button states.

### Action Fails

**Symptom:** The button shows "❌ Error" text briefly and the action doesn't complete.

**Possible causes:**
- Network connectivity issues
- Server temporarily unavailable
- Invalid request format

**Solution:** If an action fails due to a network error or server issue, the system will display an error message via toast notification and re-enable the button after 2 seconds. You can then try the action again. If failures persist, check the system status or contact support.

### Status Overlay Doesn't Appear

**Symptom:** The button changes state but no status overlay is visible.

**Possible causes:**
- Popup blocker is preventing the overlay from appearing
- JavaScript errors in the dashboard
- Browser compatibility issue

**Solution:** The status overlay should appear within 200ms of your click. If it doesn't appear:
1. Check if a popup blocker is active in your browser and allow the dashboard domain
2. Ensure JavaScript is enabled in your browser settings
3. Try refreshing the page and clicking again
4. Check the browser console for any JavaScript errors

### Multiple Clicks Not Working

**Symptom:** You clicked the button multiple times but only one action was triggered.

**Solution:** This is expected behavior. The button locking mechanism prevents duplicate submissions. Each button will only accept one click at a time, protecting against accidental double-clicks. Wait for the action to complete (button re-enables) or timeout before clicking again.

### Action Triggered but No Visible Agent Work

**Symptom:** The button completes and shows success, but you don't see any agent activity in the Live Agent Sessions section.

**Solution:** 
1. Expand the "🤖 Live Agent Sessions" section to check for active sessions
2. Wait a few moments as there may be a slight delay before sessions appear
3. Check if the session's elapsed time is still updating
4. If issues persist, the action may have completed very quickly or encountered a silent error

## Related Documentation

- [Dashboard Agent Feedback Technical Architecture](issue-290-dashboard-agent-feedback-technical-architecture.md) — Technical details on the system design, component interactions, and data flow
- [Frontend Implementation: Action Status Display & Button Locking](issue-295-frontend-implementation-action-status-display-button-locking.md) — Frontend code specification and implementation details
- [Backend API Enhancement: Issue Tracking in Sessions](issue-296-backend-api-enhancement-issue-tracking-in-sessions-technical-specification.md) — Backend API endpoint specifications and session tracking details
- [Dashboard Specialist Delegation Tracking](issue-347-dashboard-specialist-delegation-tracking-md.md) — Related dashboard features for tracking agent delegations

---

**Last Updated:** 2024  
**Feature Version:** 1.0  
**Related Issues:** #290, #295, #296, #297
