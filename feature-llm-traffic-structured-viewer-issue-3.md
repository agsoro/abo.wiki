# Feature: LLM Traffic Structured Viewer (Issue #3)

> **Issue**: [#3 – feature: llm-traffic should show the structure of the calls in a nice way](https://github.com/agsoro/abo2/issues/3)
> **Status**: Work-in-progress
> **Component**: `Abo.Pm/wwwroot/llm-traffic/index.html`
> **Environment**: `abo` (local, Windows)

---

## Problem Statement

The current `llm-traffic` page (`/llm-traffic/index.html`) displays the raw JSON body of every LLM request and response in a plain `<pre>` block. This makes it very hard to:

- Quickly identify the **system prompt**
- Scan the **message thread** (user / assistant / tool messages in sequence)
- Understand **tool calls** (which tool was invoked, with what arguments)
- Match **tool results** back to the originating tool call
- Differentiate **REQUEST** vs. **RESPONSE** payloads semantically
- Spot summarization requests (type `SUMMARY_REQUEST` / `SUMMARY_RESPONSE`)

---

## Data Structure Analysis

### Traffic Log Entry (`llm_traffic.jsonl`)

Each line is a JSON object:

```json
{
  "Timestamp": "2025-07-01T12:00:00.000Z",
  "SessionId": "web-session",
  "Type": "REQUEST | RESPONSE | ERROR | SUMMARY_REQUEST | SUMMARY_RESPONSE",
  "Content": "<serialized JSON string>"
}
```

### REQUEST `Content` – maps to `ChatCompletionRequest`

```json
{
  "model": "anthropic/claude-haiku-4.5",
  "messages": [
    { "role": "system", "content": "You are ..." },
    { "role": "user",   "content": "Help me with ..." },
    { "role": "assistant", "content": null, "tool_calls": [
        { "id": "call_abc", "type": "function", "function": { "name": "read_file", "arguments": "{\"relativePath\":\"src/main.cs\"}" } }
    ]},
    { "role": "tool", "tool_call_id": "call_abc", "content": "file contents here..." }
  ],
  "tools": [
    { "type": "function", "function": { "name": "read_file", "description": "...", "parameters": {} } }
  ],
  "max_tokens": null,
  "temperature": null
}
```

### RESPONSE `Content` – maps to `ChatCompletionResponse`

```json
{
  "id": "gen-...",
  "choices": [
    {
      "index": 0,
      "message": {
        "role": "assistant",
        "content": "Here is the answer...",
        "tool_calls": [
          { "id": "call_xyz", "type": "function", "function": { "name": "write_file", "arguments": "{...}" } }
        ]
      },
      "finish_reason": "tool_calls | stop"
    }
  ],
  "usage": {
    "prompt_tokens": 1234,
    "completion_tokens": 456,
    "total_tokens": 1690,
    "cost": 0.0012
  }
}
```

### Message Roles

| Role | Source | Visual Style |
|---|---|---|
| `system` | System prompt | Purple/violet badge, italic text, collapsible |
| `user` | End-user input | Blue badge |
| `assistant` | LLM answer (text or tool dispatch) | Green badge |
| `tool` | Tool execution result | Orange badge, linked to originating call |

---

## Proposed Solution: Structured Card UI

### Overview

Replace the raw `<pre>` JSON dump inside expanded entry cards with a **structured, readable, section-based layout**. No backend changes needed — all parsing happens in the existing frontend JavaScript.

### Visual Hierarchy for an Expanded Entry Card

```
┌─────────────────────────────────────────────────────────────┐
│ [REQUEST] 2025-07-01 12:00:00 UTC  session-id  [model-name] │  ← header row (existing)
│ preview text...                                          [▼] │
├─────────────────────────────────────────────────────────────┤
│ EXPANDED BODY (replaces raw <pre>)                          │
│                                                             │
│  ┌── 📋 METADATA ─────────────────────────────────────┐    │
│  │  Model: anthropic/claude-haiku-4.5  Tools: 12       │    │
│  └────────────────────────────────────────────────────┘    │
│                                                             │
│  ┌── 💬 MESSAGES (4) ─────────────────────────────────┐    │
│  │  [SYSTEM]  ▶ You are a Software Architect...  [▼]  │    │  ← collapsible
│  │  [USER]    Help me design the solution for...      │    │
│  │  [ASSISTANT] ⚙ tool_calls: read_file, write_file  │    │  ← no text content
│  │    ├─ 🔧 read_file({ "relativePath": "src/..." })  │    │
│  │    └─ 📤 Result [call_abc]: file contents here...  │    │  ← matched result
│  │  [ASSISTANT] Here is my analysis of the code...   │    │
│  └────────────────────────────────────────────────────┘    │
│                                                             │
│  ┌── 📊 USAGE ─────────────────────────────────────────┐   │
│  │  Input: 1,234  Output: 456  Total: 1,690  $0.0012   │   │  (RESPONSE only)
│  └────────────────────────────────────────────────────┘    │
│                                                             │
│  [📋 Raw JSON]  ← toggle button always available           │
└─────────────────────────────────────────────────────────────┘
```

---

## Technical Implementation Plan

### 1. Entry Card Header Enhancement

Extend the existing `.entry-header` row to also show:
- **Model name** (extracted from REQUEST `Content.model` or `RESPONSE.model`)
- **Message count** (badge: `12 msgs`)
- **Tool-call count** (badge: `3 🔧` if any tool calls exist in the messages)
- **Finish reason** for RESPONSE cards (`stop` / `tool_calls` / `length`)
- **Token cost** for RESPONSE cards (small muted text: `$0.0012`)

### 2. Structured Body Renderer

Add a new JavaScript function `renderStructuredBody(entry)` that:

1. **Parses** `entry.Content` as JSON (already partially done in `getPreview`).
2. **Detects type** (`REQUEST` or `RESPONSE`) and calls the appropriate sub-renderer.
3. **Returns an HTML string** (or DOM fragment) replacing the current `<pre>` block.
4. Always appends a **"Show Raw JSON"** toggle button at the bottom so developers can still access the raw format.

#### REQUEST renderer (`renderRequest(parsed)`)

- **Metadata section**: model name, number of tools defined.
- **Messages section**: iterates `parsed.messages`, rendering each with:
  - Role badge (color-coded: system=purple, user=blue, assistant=green, tool=orange).
  - `system` messages: collapsed by default (first 200 chars + expand button).
  - `user` messages: full content text.
  - `assistant` messages with `tool_calls`: shows each tool call as a pill/block with function name + prettified JSON arguments.
  - `assistant` messages with `content`: shows text content.
  - `tool` messages: orange "Result" block, labelled with `tool_call_id`, matched to the preceding `assistant` tool call by ID.
- **Tools section** (collapsible): list of available tool definitions (name + description).

#### RESPONSE renderer (`renderResponse(parsed)`)

- **Choice section**: renders `parsed.choices[0].message` exactly like an assistant message above.
- **Finish reason badge**: `stop` (green), `tool_calls` (amber), `length` (red).
- **Usage section**: token counts and cost formatted with color-coding (mirrors `llm-stats` color scheme).

#### ERROR / SUMMARY renderer

- `ERROR`: highlight in red, show the raw error body in a styled `<pre>`.
- `SUMMARY_REQUEST` / `SUMMARY_RESPONSE`: indicate clearly with a yellow "SUMMARY" badge and use the same REQUEST/RESPONSE rendering logic.

### 3. Tool Call ↔ Result Linking

Within the messages array of a REQUEST, `assistant` tool-call messages are immediately followed by `tool` result messages with matching `tool_call_id`. The renderer shall:
1. Build a map of `toolCallId → toolCallName` while iterating messages.
2. When rendering a `role: "tool"` message, look up the `tool_call_id` in the map to display the tool name alongside the result.
3. Visually connect them with an indented "└─" tree-style line.

### 4. CSS Additions (same file, `:root` tokens reused)

New CSS classes (added to the existing `<style>` block):

```
.structured-body         – outer container, replaces <pre>
.meta-section            – model/tools metadata row
.messages-section        – messages container
.msg-row                 – individual message row (flex, role + content)
.role-badge              – colored role pill (system/user/assistant/tool)
.msg-content             – text content area
.tool-call-block         – indented block for a single tool call
.tool-call-name          – function name (monospace, accented)
.tool-call-args          – prettified JSON arguments (<pre>, collapsible)
.tool-result-block       – indented result for a tool response
.usage-section           – token/cost row (RESPONSE only)
.finish-badge            – finish_reason pill
.raw-toggle-btn          – "Show Raw JSON" button
.raw-json-container      – hidden <pre> revealed by toggle
.system-msg-preview      – truncated system prompt text
.expand-msg-btn          – small "show more" link
```

### 5. New Color Tokens

Extend `:root` in the `<style>` block:

```css
--role-system-bg:   rgba(139, 92, 246, 0.12);   /* purple */
--role-system-fg:   #a78bfa;
--role-user-bg:     rgba(59, 130, 246, 0.12);    /* blue (already --request-bg) */
--role-user-fg:     #60a5fa;
--role-assistant-bg: rgba(22, 163, 74, 0.12);    /* green (already --response-bg) */
--role-assistant-fg: #4ade80;
--role-tool-bg:     rgba(234, 88, 12, 0.12);     /* orange */
--role-tool-fg:     #fb923c;
--finish-stop-fg:   #4ade80;
--finish-toolcalls-fg: #fbbf24;
--finish-length-fg: #f87171;
```

### 6. Header Preview Enhancement

Update `getPreview()` to enrich the preview text:
- For REQUEST: `[claude-haiku-4.5 · 8 msgs · 3 🔧] first user message...`
- For RESPONSE: `[stop · ↑1234 ↓456 · $0.0012] assistant content...`

---

## File Changes Required

| File | Change |
|---|---|
| `Abo.Pm/wwwroot/llm-traffic/index.html` | **Main change**: All CSS and JS enhancements; structured renderer replaces raw `<pre>` |

> **No backend changes required.** The API at `/api/llm-traffic` already returns the full raw `Content` string; all parsing and rendering is done client-side in JavaScript.

---

## Implementation Steps (for Developer)

1. **Add CSS tokens** – extend `:root` with new color variables for role badges.
2. **Add CSS classes** – append new structural classes to the `<style>` block.
3. **Update `getPreview()`** – enhance preview to include model name, message count, tool count, cost.
4. **Implement `renderStructuredBody(entry)`** – new function, replaces `formatContent()` in the body renderer.
5. **Implement `renderRequest(parsed)`** – renders messages list with tool call tree.
6. **Implement `renderResponse(parsed)`** – renders choice message + usage stats.
7. **Implement `renderError(content)`** – simple error body renderer.
8. **Add Raw JSON toggle** – small button at bottom of each card.
9. **Update `renderEntries()`** – call `renderStructuredBody()` instead of `escapeHtml(formatContent(...))` when building `.entry-body`.
10. **Test** against actual `llm_traffic.jsonl` data covering REQUEST, RESPONSE, SUMMARY_REQUEST, SUMMARY_RESPONSE, and ERROR entries.

---

## Acceptance Criteria

- [ ] Each REQUEST card shows: model name, list of messages with colored role badges, tool call blocks (name + prettified args), tool result blocks linked by `tool_call_id`.
- [ ] Each RESPONSE card shows: assistant message, finish reason badge, token usage + cost if present.
- [ ] `system` messages are **collapsed by default** with a show/hide toggle (they are long and usually not the focus).
- [ ] Tool arguments are rendered as prettified, readable JSON (not a minified string).
- [ ] Tool results are visually linked to their originating tool call (same `tool_call_id`).
- [ ] SUMMARY_REQUEST and SUMMARY_RESPONSE are visually distinct (amber "SUMMARY" badge on card header).
- [ ] A "Show Raw JSON" toggle is available on every card to fall back to the old view.
- [ ] The card header preview is enriched with model name and key metrics.
- [ ] All existing filter functionality (type, session, limit) continues to work unchanged.
- [ ] No backend/API changes are needed.
- [ ] The page auto-refreshes every 5 seconds as before.
