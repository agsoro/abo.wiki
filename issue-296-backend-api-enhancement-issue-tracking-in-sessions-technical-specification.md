# Issue #296: Backend API Enhancement - Issue Tracking in Sessions

**Status:** Architecture & Planning Complete  
**Date:** 2024  
**Related Issues:** #290 (parent), #296-1, #296-2 (sub-issues)

---

## Executive Summary

This specification details the backend implementation to track which issue is being processed by each agent session and return this context to the frontend. This enables the dashboard to display real-time feedback linking running agents to specific issues being processed.

**Key Changes:**
1. Enhance `InteractRequest` class to accept optional `issueId`
2. Extend `SessionInfo` class with `CurrentIssueId` and `CurrentIssueTitle` properties
3. Update `SessionService` to track issue context per session
4. Modify `/api/interact` handler to pass issue data to SessionService
5. Enhance `/api/sessions` response to include issue context

---

## Detailed Implementation Plan

### Phase 1: SessionService Enhancement

#### File: `Abo.Core/Core/SessionService.cs`

**Changes Required:**

1. **Extend SessionInfo Class:**
```csharp
public class SessionInfo
{
    public string SessionId { get; set; } = string.Empty;
    public int MessageCount { get; set; }
    public DateTime LastActivity { get; set; }
    public string LastRole { get; set; } = string.Empty;
    
    // NEW FIELDS:
    public string? CurrentIssueId { get; set; }        // e.g., "290"
    public string? CurrentIssueTitle { get; set; }     // e.g., "improve dashboard feedback"
}
```

2. **Add Issue Tracking Storage to SessionService:**
   - Add new `ConcurrentDictionary<string, (string IssueId, string? Title)>` to store current issue per session
   - Name it `_currentIssue` for consistency with `_history` and `_lastActivity`

3. **Implement Issue Context Methods:**

```csharp
// Set the current issue being processed by a session
public void SetCurrentIssue(string sessionId, string issueId, string? issueTitle = null)
{
    _currentIssue[sessionId] = (issueId, issueTitle);
}

// Get the current issue for a session (returns null if none set)
public (string? IssueId, string? Title) GetCurrentIssue(string sessionId)
{
    if (_currentIssue.TryGetValue(sessionId, out var issue))
        return issue;
    return (null, null);
}

// Clear the current issue when session becomes inactive or is cleaned up
public void ClearCurrentIssue(string sessionId)
{
    _currentIssue.TryRemove(sessionId, out _);
}
```

4. **Update GetActiveSessions() Method:**
   - When building `SessionInfo` objects, populate `CurrentIssueId` and `CurrentIssueTitle` from `_currentIssue` dictionary
   - Only include values if they exist (not null)

**Implementation Detail:**
```csharp
public List<SessionInfo> GetActiveSessions()
{
    var cutoff = DateTime.UtcNow.AddHours(-24);
    var result = new List<SessionInfo>();

    foreach (var kvp in _history)
    {
        var sessionId = kvp.Key;
        _lastActivity.TryGetValue(sessionId, out var lastActive);

        if (lastActive < cutoff) continue;

        var messageCount = kvp.Value.Count;
        var lastRole = kvp.Value.LastOrDefault()?.Role ?? "—";
        
        // Get current issue context if set
        var (issueId, issueTitle) = GetCurrentIssue(sessionId);

        result.Add(new SessionInfo
        {
            SessionId = sessionId,
            MessageCount = messageCount,
            LastActivity = lastActive,
            LastRole = lastRole,
            CurrentIssueId = issueId,      // NEW
            CurrentIssueTitle = issueTitle // NEW
        });
    }

    return result.OrderByDescending(s => s.LastActivity).ToList();
}
```

5. **Optional: Update ClearHistory() for Cleanup:**
   - When a session is fully cleared, also remove its issue context
   ```csharp
   public void ClearHistory(string sessionId)
   {
       _history.TryRemove(sessionId, out _);
       _lastActivity.TryRemove(sessionId, out _);
       _currentIssue.TryRemove(sessionId, out _);  // NEW
   }
   ```

---

### Phase 2: API Contract Enhancement

#### File: `Abo.Pm/Program.cs` - InteractRequest Class

**Add Two New Optional Properties:**
```csharp
public class InteractRequest
{
    public string Message { get; set; } = string.Empty;
    public string? UserName { get; set; }
    public string? UserId { get; set; }
    public string? SessionId { get; set; }
    public string? ChannelId { get; set; }
    public string? ParentId { get; set; }
    
    // NEW FIELDS FOR ISSUE TRACKING:
    public string? IssueId { get; set; }        // e.g., "290"
    public string? IssueTitle { get; set; }     // e.g., "improve dashboard feedback"
}
```

**Design Notes:**
- `IssueTitle` is optional and can be populated by frontend for convenience
- Backend doesn't rely on `IssueTitle` - it only needs `IssueId` and can fetch title if needed
- Both fields are nullable to maintain backward compatibility

---

### Phase 3: /api/interact Handler Enhancement

#### File: `Abo.Pm/Program.cs` - POST /api/interact Handler

**Location:** Around line 320-365 in Program.cs

**Changes:**

1. **After obtaining sessionId, add this code:**
```csharp
// Extract issue context if provided (NEW)
if (!string.IsNullOrWhiteSpace(req.IssueId))
{
    sessionService.SetCurrentIssue(req.SessionId ?? sessionId, req.IssueId, req.IssueTitle);
}
```

**Full Updated Handler Pattern:**
```csharp
app.MapPost("/api/interact", async ([FromBody] InteractRequest req, 
    Orchestrator orchestrator, 
    AgentSupervisor supervisor, 
    UserService userService, 
    MattermostClient mattermostClient,
    SessionService sessionService)  // ADD THIS PARAMETER
    =>
{
    if (string.IsNullOrWhiteSpace(req.Message)) 
        return Results.BadRequest("Message is empty.");

    var sessionId = req.SessionId ?? "web-session";
    var userName = req.UserName ?? "Web User";
    var userId = req.UserId ?? sessionId;

    userService.GetOrCreateUser(userId, userName);
    
    // NEW: Set issue context if provided
    if (!string.IsNullOrWhiteSpace(req.IssueId))
    {
        sessionService.SetCurrentIssue(sessionId, req.IssueId, req.IssueTitle);
    }

    var history = orchestrator.GetSessionHistory(sessionId);
    var agent = await supervisor.GetBestAgentAsync(req.Message, history);

    // ... rest of the handler remains unchanged
});
```

**Timing:** The issue context should be set *after* determining the `sessionId` but *before* starting the agent loop. This ensures the session is properly tagged from the beginning.

---

### Phase 4: JSON Response Enhancement

#### File: `Abo.Pm/Program.cs` - GET /api/sessions Handler

**Location:** Around line 203-207 in Program.cs

**Current Code:**
```csharp
app.MapGet("/api/sessions", (SessionService sessionService) =>
{
    var sessions = sessionService.GetActiveSessions();
    return Results.Ok(sessions);
});
```

**No changes needed!** Because:
- `SessionService.GetActiveSessions()` returns `List<SessionInfo>`
- When `SessionInfo` objects are serialized to JSON, the new `CurrentIssueId` and `CurrentIssueTitle` properties are automatically included
- ASP.NET Core's default JSON serializer will include null values by default (or they can be excluded with JsonSerializerOptions if desired)

**Expected JSON Response:**
```json
{
  "sessions": [
    {
      "sessionId": "dashboard-action-290-1234567",
      "messageCount": 5,
      "lastActivity": "2024-01-15T10:30:45Z",
      "lastRole": "assistant",
      "currentIssueId": "290",
      "currentIssueTitle": "improve dashboard feedback"
    },
    {
      "sessionId": "web-session",
      "messageCount": 12,
      "lastActivity": "2024-01-15T10:25:30Z",
      "lastRole": "user",
      "currentIssueId": null,
      "currentIssueTitle": null
    }
  ]
}
```

---

## Data Flow Summary

```
┌─────────────────────────────────────────────────────────────┐
│ Frontend (Dashboard)                                         │
│  POST /api/interact {                                       │
│    message: "Start triage",                                 │
│    sessionId: "dashboard-action-290-1234567",              │
│    issueId: "290",                                          │
│    issueTitle: "improve dashboard feedback"                │
│  }                                                           │
└──────────────────────┬──────────────────────────────────────┘
                       ↓
┌─────────────────────────────────────────────────────────────┐
│ Backend (Program.cs) - POST /api/interact                   │
│  1. Parse InteractRequest with IssueId & IssueTitle        │
│  2. SessionService.SetCurrentIssue(sessionId, issueId, ...) │
│  3. Execute agent loop                                      │
└──────────────────────┬──────────────────────────────────────┘
                       ↓
┌─────────────────────────────────────────────────────────────┐
│ SessionService                                               │
│  _currentIssue: ConcurrentDictionary<string, (id, title)>  │
│  { "dashboard-action-290-1234567": ("290", "...") }        │
└──────────────────────┬──────────────────────────────────────┘
                       ↓
┌─────────────────────────────────────────────────────────────┐
│ Frontend Polling                                             │
│  GET /api/sessions (every 2 seconds)                        │
└──────────────────────┬──────────────────────────────────────┘
                       ↓
┌─────────────────────────────────────────────────────────────┐
│ Backend (Program.cs) - GET /api/sessions                    │
│  1. SessionService.GetActiveSessions()                      │
│  2. For each session, include CurrentIssueId/Title          │
│  3. Return JSON with issue context                          │
└──────────────────────┬──────────────────────────────────────┘
                       ↓
┌─────────────────────────────────────────────────────────────┐
│ Frontend (Dashboard)                                         │
│  Receives: { sessionId, currentIssueId, currentIssueTitle } │
│  Renders: "⏳ Running – Issue #290: improve dashboard..."  │
└─────────────────────────────────────────────────────────────┘
```

---

## Backward Compatibility

✅ **Fully Backward Compatible:**

1. **Old Clients (without issueId):**
   - Can still call POST /api/interact without `issueId` parameter
   - `req.IssueId` will be null
   - Session will be created without issue context
   - `CurrentIssueId` and `CurrentIssueTitle` will be null in response

2. **JSON Response:**
   - New fields are nullable and will appear as `null` for old sessions
   - Clients not expecting these fields can ignore them

3. **SessionService:**
   - Existing methods unchanged (`GetHistory`, `AddMessage`, `ReplaceHistory`)
   - New methods are additive only

---

## Testing Strategy

### Unit Tests (SessionService)

**Test 1: SetCurrentIssue and GetCurrentIssue**
```
Given: A new session
When:  SetCurrentIssue("session-1", "290", "Feature Title")
Then:  GetCurrentIssue("session-1") returns ("290", "Feature Title")
```

**Test 2: GetActiveSessions includes issue context**
```
Given: SessionService with active sessions
And:   Session-1 has issue context ("290", "Title")
And:   Session-2 has no issue context
When:  GetActiveSessions() is called
Then:  Result includes two sessions
And:   Session-1 has CurrentIssueId="290", CurrentIssueTitle="Title"
And:   Session-2 has CurrentIssueId=null, CurrentIssueTitle=null
```

**Test 3: ClearHistory removes issue context**
```
Given: Session with issue context set
When:  ClearHistory("session-1") is called
Then:  GetCurrentIssue("session-1") returns (null, null)
```

**Test 4: Multiple sessions track issues independently**
```
Given: Multiple sessions with different issue contexts
When:  SetCurrentIssue applied to each
Then:  Each session returns correct (IssueId, Title) pair
And:   No cross-session contamination
```

### Integration Tests

**Test 1: POST /api/interact with issueId**
```
Given: Request with issueId="290"
When:  POST /api/interact is called
Then:  SessionService tracks the issue
And:   GET /api/sessions returns currentIssueId="290"
```

**Test 2: Backward compatibility (no issueId)**
```
Given: Legacy request without issueId
When:  POST /api/interact is called
Then:  Session created successfully
And:   GET /api/sessions returns currentIssueId=null
```

**Test 3: Concurrent session tracking**
```
Given: Multiple POST /api/interact calls with different issueIds
When:  All requests are made concurrently
Then:  GET /api/sessions returns all sessions with correct issue contexts
And:   No race conditions or lost data
```

---

## Performance Considerations

1. **Memory:** One additional (string, string?) pair per active session
   - Minimal impact: ~100 bytes per session × typical 5-10 active sessions = ~0.5-1 KB

2. **CPU:** One ConcurrentDictionary lookup per `SetCurrentIssue()` call
   - O(1) operation, negligible impact

3. **JSON Serialization:** Two additional nullable strings per session
   - Minimal impact on response size and serialization time

---

## Deployment Checklist

- [ ] Update `SessionInfo` class with new properties
- [ ] Add `_currentIssue` ConcurrentDictionary to SessionService
- [ ] Implement `SetCurrentIssue()`, `GetCurrentIssue()`, `ClearCurrentIssue()` methods
- [ ] Update `GetActiveSessions()` to include issue context
- [ ] Update `ClearHistory()` to clean up issue context
- [ ] Add `IssueId` and `IssueTitle` properties to `InteractRequest` class
- [ ] Update `/api/interact` handler to call `SessionService.SetCurrentIssue()`
- [ ] Add `SessionService` parameter to `/api/interact` handler dependency injection
- [ ] Run unit tests for SessionService
- [ ] Run integration tests for /api/interact and /api/sessions
- [ ] Verify backward compatibility with existing clients
- [ ] Test concurrent load (multiple simultaneous sessions)
- [ ] Verify no null reference exceptions
- [ ] Code review
- [ ] Deploy to staging environment

---

## Future Enhancements

1. **Session Cleanup:** Automatically clear issue context when sessions become inactive (optional, for memory optimization)
2. **Audit Trail:** Log when sessions transition between issues (for debugging)
3. **Issue Metadata Cache:** Cache issue titles to avoid repeated lookups (if title not provided by client)
4. **Session Webhooks:** Notify external systems when sessions start/end (for monitoring)

---

## Related Documentation

- **Parent Issue:** #290 - Dashboard Agent Feedback Feature
- **Architecture:** issue-290-dashboard-agent-feedback-technical-architecture.md
- **Frontend Implementation:** Issue #296-1 (Sister task)
- **API Reference:** SessionService.cs, Program.cs (/api/interact, /api/sessions)

---

## Sign-Off

**Software Architect:** Planning Complete  
**Status:** Ready for Developer Implementation  
**Next Step:** Create implementation sub-issues and assign to developers
