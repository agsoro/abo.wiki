# Dashboard Agent Feedback

## Overview

The Dashboard Agent Feedback feature provides real-time visual feedback when you trigger agent actions from the ABO dashboard. When you click an action button (such as "Start Triage" or "Release Planning"), the system immediately shows you that your request is being processed and tracks its progress until completion.

This feedback system addresses a common user experience challenge: knowing whether an action was successfully submitted and is currently being processed by an agent. Without this feedback, users might click the button multiple times (potentially causing duplicate actions) or remain uncertain about whether their request was received.

The feature automatically handles the coordination between the dashboard interface and the backend agent system, providing transparency throughout the action lifecycle.

## How to Use

Using the Dashboard Agent Feedback feature is straightforward:

1. **Navigate to the dashboard** — Open the ABO dashboard in your web browser. You'll see a list of issues organized by status (Open Work, In Progress, etc.).

2. **Find an issue you want to act on** — Locate the issue you need to process. Each issue row contains action buttons appropriate to its current state.

3. **Click an action button** — Click one of the available action buttons such as "Start Triage", "Release Planning", or "Develop". The button will immediately respond to your click.

4. **Observe the feedback** — Watch for the button's state change and the status overlay that appears. These visual indicators confirm your action is being processed.

After triggering an action, you can continue using the dashboard for other tasks. The system tracks your action independently and will automatically clean up the feedback when complete or after a timeout period.

## What You'll See

### Button States

The action buttons on the dashboard progress through distinct visual states during an action's lifecycle:

| State | Appearance | Description |
|-------|------------|-------------|
| **Default** | Blue button with action label (e.g., "Start Triage") | Ready to receive a click |
| **Sending** | Disabled, grayed out, shows "⏳ Sending..." | Action has been triggered, waiting for server acknowledgment |
| **Waiting** | Disabled, shows "✅ Sent! Waiting..." | Server confirmed receipt, agent is processing |
| **Complete** | Returns to default state | Action finished, button is available again |

The button becomes disabled within milliseconds of your click to prevent accidental double-clicks. This button locking mechanism ensures that each action is submitted exactly once, even if the backend takes time to respond.

### Status Overlay

A floating overlay appears in the bottom-right corner of your screen shortly after you trigger an action. This overlay provides ongoing status information without disrupting your workflow.

**Position:** Fixed position in the bottom-right corner of the viewport. The overlay does not interfere with dashboard content or scrolling.

**Content:** The status overlay contains three key elements:
- **Animated spinner** — A spinning hourglass icon (⏳) indicates that work is actively happening
- **Running message** — Text displaying the issue being processed in the format: "Running – Issue #[id]: [title]"
- **Elapsed time counter** — A live counter showing how long the action has been running, formatted as "(Xs)" where X is the number of seconds elapsed

**Animation:** When the status overlay appears, it slides in from the right side with a smooth animation. This draws attention to the new status element without being jarring. The spinner icon continuously rotates while the action is in progress.

**Non-blocking design:** The overlay uses a semi-transparent background and modest sizing to ensure it doesn't obscure important dashboard content. You can interact with any part of the dashboard while the overlay is visible.

### Timing Behavior

The feedback system is designed for responsiveness while avoiding excessive server load:

| Event | Timing | Details |
|-------|--------|---------|
| Button disables | Immediate (<100ms) | Button becomes unresponsive the moment you click |
| Status appears | Within 200ms | Overlay slides into view shortly after button state change |
| Polling interval | Every 2.5 seconds | While an action is active, the dashboard checks server status at this frequency |
| Auto-cleanup timeout | 10 seconds | If no activity is detected for 10 seconds, the system assumes the action is complete and cleans up |

The aggressive polling frequency (2.5 seconds) during active actions ensures you receive timely updates without overwhelming the server. Once all actions complete, the system returns to normal polling behavior.

## Multiple Actions

The Dashboard Agent Feedback system can handle multiple concurrent actions on different issues. Each action operates independently with its own:

- **Button state** — Each clicked button disables separately
- **Status overlay** — Each action can display its own status indicator
- **Session tracking** — Each action has a unique session identifier
- **Timeout tracking** — Each action has its own inactivity timer

This means you can trigger triage on one issue, start release planning on another, and continue development on a third—all simultaneously. The system tracks each action's progress independently and cleans up each one when it completes or times out.

For example, if you click "Start Triage" on Issue #205 and "Release Planning" on Issue #210 at nearly the same time, you'll see:
- Both buttons disabled with their respective states
- Two status overlays showing progress for each issue
- Independent elapsed time counters for each action
- Individual cleanup when each action completes

## Visual Examples

The following placeholders indicate where screenshots would appear in the documentation:

- **[Screenshot: Default button state]** — Shows an issue row with blue action buttons in their default enabled state, ready for user interaction.

- **[Screenshot: Button during action]** — Shows a button that has been clicked and is now disabled, displaying "⏳ Sending..." with the grayed-out styling.

- **[Screenshot: Status overlay]** — Shows the floating status overlay in the bottom-right corner, displaying the spinner, running message with issue details, and elapsed time counter.

- **[Screenshot: After completion]** — Shows the dashboard after an action completes, with the button returned to its default state and the status overlay cleared.

## Troubleshooting

### Button Stays Disabled

**Symptom:** After clicking an action button, it remains disabled and doesn't re-enable.

**Solution:** The system includes a 10-second auto-recovery timeout. If no activity is detected for 10 seconds, the button will automatically re-enable and the status overlay will clear. Simply wait for this timeout, or refresh the page to immediately reset all button states.

### Action Fails

**Symptom:** The button shows "❌ Error" text and the action doesn't complete.

**Solution:** If an action fails due to a network error or server issue, the system will display an error message and re-enable the button after 2 seconds. You can then try the action again. If failures persist, check the system status or contact support.

### Status Overlay Doesn't Appear

**Symptom:** The button changes state but no status overlay is visible.

**Solution:** The status overlay should appear within 200ms of your click. If it doesn't appear:
1. Check if a popup blocker is active in your browser
2. Ensure JavaScript is enabled
3. Try refreshing the page and clicking again

### Multiple Clicks Not Working

**Symptom:** You clicked the button multiple times but only one action was triggered.

**Solution:** This is expected behavior. The button locking mechanism prevents duplicate submissions. Each button will only accept one click at a time, protecting against accidental double-clicks.

## Related Documentation

- [Dashboard Agent Feedback Technical Architecture](issue-290-dashboard-agent-feedback-technical-architecture.md) — Technical details on the system design
- [Frontend Implementation: Action Status Display & Button Locking](issue-295-frontend-implementation-action-status-display-button-locking.md) — Frontend code specification
- [Backend API Enhancement: Issue Tracking in Sessions](issue-296-backend-api-enhancement-issue-tracking-in-sessions-technical-specification.md) — Backend API details
- [Dashboard Specialist Delegation Tracking](issue-347-dashboard-specialist-delegation-tracking-md.md) — Related dashboard features

---

**Last Updated:** 2024  
**Feature Version:** 1.0  
**Related Issues:** #290, #295, #296, #297
