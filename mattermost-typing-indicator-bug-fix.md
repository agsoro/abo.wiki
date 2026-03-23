# Mattermost Typing Indicator Bug Fix

**Issue:** Typing indicator does not show when texting the bot via Mattermost Direct Message  
**Status:** Planned — Ready for Developer Implementation

---

## Root Cause Analysis

### Bug #1 (Primary) — Wrong `parent_id` passed for DM typing indicator

**File:** `Abo.Core/Integrations/Mattermost/MattermostListenerService.cs`  
**Method:** `HandleMessageAsync()`

In `HandleMessageAsync`, a `threadId` variable is computed and used for **two different purposes**:
1. As `root_id` for the reply message (correct)  
2. As `parent_id` in the WebSocket typing indicator (incorrect for DMs)

```csharp
// CURRENT (buggy) code:
var threadId = !string.IsNullOrEmpty(post.RootId) ? post.RootId : post.Id;

var typingTask = Task.Run(async () =>
{
    while (!typingCts.Token.IsCancellationRequested)
    {
        await SendTypingOverWebSocketAsync(post.ChannelId, threadId); // ← threadId = post.Id in DMs!
        ...
    }
}, typingCts.Token);
```

**What happens in a DM (non-threaded message):**
- `post.RootId` is empty → `threadId = post.Id` (the ID of the received message itself)
- `SendTypingOverWebSocketAsync` is called with `parentId = post.Id`
- The WebSocket action sent becomes: `{ "action": "user_typing", "data": { "channel_id": "...", "parent_id": "<incoming-message-id>" } }`

**Why this fails:** Mattermost's `user_typing` WebSocket action interprets `parent_id` as the root ID of a thread. Passing the incoming post's own ID as `parent_id` is semantically invalid — that post is not the root of a thread in a DM context. Mattermost silently ignores the typing indicator because the `parent_id` doesn't refer to a valid thread root.

**For a plain DM, `parent_id` must be omitted** (or sent as empty string, which `SendTypingOverWebSocketAsync` already handles correctly by conditionally excluding it).

---

### Bug #2 (Secondary) — No immediate typing indicator sent before first 5-second delay

The typing loop runs `SendTypingOverWebSocketAsync` first, then waits 5 seconds. This means the indicator is sent immediately at start, which is correct. **No change needed here.**

However — if the agent takes less than 5 seconds, the user sees a typing indicator only for a brief moment at the start. This is acceptable behavior and not a bug.

---

### `SendTypingOverWebSocketAsync` — Already Correct

The method already has logic to omit `parent_id` when empty:
```csharp
if (!string.IsNullOrEmpty(parentId))
    action.Data["parent_id"] = parentId;
```
So the fix only needs to be in the **caller**.

---

## Required Code Changes

### Change in `MattermostListenerService.cs` → `HandleMessageAsync()`

**Separate `threadId` (for message replies) from `typingParentId` (for typing indicator):**

```csharp
// For reply: stay in the thread (RootId) or start a new one from the incoming post
var threadId = !string.IsNullOrEmpty(post.RootId) ? post.RootId : post.Id;

// For typing indicator: only include parent_id when genuinely inside a thread.
// In a plain DM, post.RootId is empty — do NOT pass post.Id as parent_id,
// as Mattermost would interpret it as an invalid thread root and discard the indicator.
var typingParentId = !string.IsNullOrEmpty(post.RootId) ? post.RootId : null;

using var typingCts = CancellationTokenSource.CreateLinkedTokenSource(cancellationToken);
var typingTask = Task.Run(async () =>
{
    while (!typingCts.Token.IsCancellationRequested)
    {
        await SendTypingOverWebSocketAsync(post.ChannelId, typingParentId); // ← use typingParentId
        try { await Task.Delay(TimeSpan.FromSeconds(5), typingCts.Token); }
        catch (OperationCanceledException) { break; }
    }
}, typingCts.Token);
```

**This is the only code change required.**

---

## What Does NOT Need to Change

| Component | Status |
|---|---|
| `SendTypingOverWebSocketAsync` | ✅ Already correctly omits `parent_id` when null/empty |
| WebSocket URI construction (`/api/v4/websocket`) | ✅ Correct |
| `MattermostClient.SendTypingAsync` (REST) | ℹ️ Not used for typing — retained as fallback |
| `MattermostClient.SendMessageAsync` | ✅ Correct |
| `MattermostWebSocketAction` DTO | ✅ Correct |
| Bot user ID capture from `hello` / `status_change` | ✅ Correct |

---

## File to Edit

```
Abo.Core/Integrations/Mattermost/MattermostListenerService.cs
```

**Line range:** Inside `HandleMessageAsync()`, around the `var threadId = ...` declaration and the typing loop.

**Diff summary:**
```diff
- var threadId = !string.IsNullOrEmpty(post.RootId) ? post.RootId : post.Id;
+ var threadId = !string.IsNullOrEmpty(post.RootId) ? post.RootId : post.Id;
+ var typingParentId = !string.IsNullOrEmpty(post.RootId) ? post.RootId : null;

  var typingTask = Task.Run(async () =>
  {
      while (!typingCts.Token.IsCancellationRequested)
      {
-         await SendTypingOverWebSocketAsync(post.ChannelId, threadId);
+         await SendTypingOverWebSocketAsync(post.ChannelId, typingParentId);
          ...
      }
  }, typingCts.Token);
```

---

## Testing Guidance

1. Send a direct message to the bot in Mattermost (non-threaded DM)
2. Observe that the typing indicator ("Bot is typing...") appears while the agent processes the message
3. Confirm the indicator disappears once the bot sends its reply
4. **Thread scenario:** Reply inside a thread in a channel — confirm typing indicator still appears (now passes `post.RootId` as `parent_id`)

---

## Architecture Notes

- Typing indicators in Mattermost **must** use the WebSocket `user_typing` action — the REST endpoint `POST /api/v4/users/me/typing` is unreliable for bot tokens
- The bot authenticates the WebSocket via `Authorization: Bearer {BotToken}` header on connect
- The `_wsSendLock` semaphore ensures thread-safe WebSocket sends (concurrent sends throw `InvalidOperationException`)
- The typing loop is cancelled via a linked `CancellationTokenSource` immediately before the reply is sent
