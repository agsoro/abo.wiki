# Issue #347: Bug – Dashboard Fails to Display Specialist Delegation Status

**Date:** 2024  
**Status:** Architecture Planned  
**Type:** Bug  
**Size:** S (Small)

---

## Executive Summary

When a ManagerAgent delegates a task to a SpecialistAgent, the dashboard fails to display that the specialist is running. The action should be linked to both the ManagerAgent session and the delegated specialist session for real-time visibility and auditability.

---

## Root Cause Analysis

### Current Flow (Buggy)

1. **Dashboard Button Click** → `triggerAction()` → POST `/api/interact` with:
   - `sessionId: "dashboard-action-{issueId}-{timestamp}"`
   - `issueId: "123"`
   - `issueTitle: "Fix login bug"`

2. **`/api/interact` Endpoint** → `SessionService.SetCurrentIssue(sessionId, issueId, issueTitle)` ✅
   - ManagerAgent session is properly linked to the issue

3. **`Orchestrator.RunAgentLoopAsync(ManagerAgent, ...)`** → runs ManagerAgent
   - ManagerAgent calls `delegate_task`

4. **`ManagerAgent.HandleDelegateTaskAsync`** → creates sub-session:
   ```csharp
   var subSessionId = $"sub-{Guid.NewGuid():N}";
   var result = await _orchestrator.RunAgentLoopAsync(specialist, initialMessage, subSessionId, "ManagerAgent", issueId: issueId);
   ```

5. **`Orchestrator.RunAgentLoopAsync(SpecialistAgent, subSessionId, ...)`** → runs SpecialistAgent
   - ❌ **No `SessionService.SetCurrentIssue` is called for `subSessionId`**
   - The specialist's session is never linked to the issue in `SessionService`

6. **Dashboard Polls** `/api/sessions`
   - Returns ManagerAgent session with `currentIssueId: "123"` ✅
   - But ManagerAgent has already terminated (returned `[TERMINATE_MANAGER_LOOP]`)
   - SpecialistAgent session has no `currentIssueId` ❌
   - Dashboard doesn't find any active specialist session ❌

### Why Dashboard Shows Nothing

The dashboard's `renderLiveAgentsSection()` filters for sessions active within the last 5 minutes. The ManagerAgent session is either:
- Already inactive (terminated after delegation)
- Still active but waiting for specialist completion

In either case, the SpecialistAgent session (which is the one actually running the work) is **not linked to the issue** in `SessionService`.

---

## Solution

### Fix Location

**File:** `Abo.Core/Core/Orchestrator.cs`  
**Method:** `RunAgentLoopAsync`  
**Change:** Call `SessionService.SetCurrentIssue(sessionId, issueId, issueTitle)` at the start of every agent loop run (not just in `/api/interact`).

### Code Change

In `Orchestrator.RunAgentLoopAsync`, add at the beginning (after sessionId parameter is available):

```csharp
// Link session to issue for dashboard visibility
if (!string.IsNullOrWhiteSpace(issueId))
{
    _sessionService.SetCurrentIssue(sessionId, issueId, null);
}
```

This ensures:
- **ManagerAgent sessions** are linked to issues ✅ (already working via `/api/interact`, but also reinforced here)
- **SpecialistAgent sub-sessions** are linked to issues ✅ (fixes the bug)

### Why This Works

The `issueId` parameter is already passed through the entire chain:
- `/api/interact` → `Orchestrator.RunAgentLoopAsync(..., issueId: issueId)` ✅
- `ManagerAgent.HandleDelegateTaskAsync` → `Orchestrator.RunAgentLoopAsync(specialist, ..., issueId: issueId)` ✅

The Orchestrator simply needs to register the issue context in `SessionService` for **every** session it creates — including sub-sessions for delegated specialists.

### Dashboard Enhancement (Optional)

The Live Agent Sessions section (`renderLiveAgentsSection()`) could optionally display `currentIssueId` and `currentIssueTitle` for better traceability:

```javascript
// Current: only shows sessionId and messageCount
// Enhancement: show issue context if available
<span class="env-tag">Issue: #${s.currentIssueId || '—'}</span>
```

---

## Implementation Details

### Files to Modify

| File | Change |
|------|--------|
| `Abo.Core/Core/Orchestrator.cs` | Add `_sessionService.SetCurrentIssue(sessionId, issueId, null)` at start of `RunAgentLoopAsync` |

### No Changes Required

- `Abo.Pm/Program.cs` — `/api/interact` already sets the issue context (no change needed)
- `ManagerAgent.cs` — already passes `issueId` to `RunAgentLoopAsync`
- `SessionService.cs` — already has `SetCurrentIssue` method
- `SessionInfo` — already has `CurrentIssueId` field
- `Abo.Pm/wwwroot/dashboard/index.html` — already polls `/api/sessions` and displays sessions

### Backward Compatibility

This change is purely additive:
- Existing sessions without `issueId` will simply have `null` for `CurrentIssueId`
- Dashboard already handles this gracefully (displays "—" or omits the field)
- No breaking changes to any API contract

---

## Testing

### Manual Test
1. Open dashboard
2. Click "Start Triage" on an open issue (e.g., #347)
3. Verify the Live Agent Sessions section shows an active session linked to issue #347
4. The session should show the issue title or ID
5. When the specialist completes, the session should disappear after ~5 minutes

### Integration Test (Optional)
```csharp
[Fact]
public void SpecialistSession_IsLinkedToIssue()
{
    // Setup: create orchestrator with mocked SessionService
    // Act: RunAgentLoopAsync with issueId
    // Assert: SessionService.SetCurrentIssue was called with correct issueId
}
```

---

## Success Criteria

✅ SpecialistAgent sessions appear in Live Agent Sessions section when delegation is in progress  
✅ Sessions are linked to their issue ID and title  
✅ Both ManagerAgent and SpecialistAgent sessions are tracked  
✅ No breaking changes to existing functionality  

---

## References

- [Issue #290: Dashboard Agent Feedback – Technical Architecture](issue-290-dashboard-agent-feedback-technical-architecture)
- [SessionService](Abo.Core/Core/SessionService.cs)
- [Orchestrator.RunAgentLoopAsync](Abo.Core/Core/Orchestrator.cs)
- [ManagerAgent.HandleDelegateTaskAsync](Abo.Pm/Agents/ManagerAgent.cs)
- [Dashboard Frontend](Abo.Pm/wwwroot/dashboard/index.html)
