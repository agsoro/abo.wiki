# Fix: LLM Traffic — Preserve User Focus/Selection Across Auto-Refresh (Issue #2)

> **Issue**: [#2 – webinterface: llm-traffic should not reset focus/selection of user with regular data updates](https://github.com/agsoro/abo2/issues/2)
> **Status**: Ready for Developer Implementation
> **Component**: `Abo.Pm/wwwroot/llm-traffic/index.html`
> **Environment**: `abo` (local, Windows)
> **Effort Estimate**: ~2–4 hours
> **Depends on / Coordinated with**: Issue #3 (LLM Traffic Structured Viewer) — see coordination note below

---

## 1. Problem Analysis

### Root Cause

The `llm-traffic` page polls the backend API every **5 seconds** via `setInterval(fetchData, 5000)`.

On each poll, `fetchData()` calls `renderEntries()`, which **fully rebuilds the entire DOM** of `#entry-list` using `innerHTML`:

```javascript
// renderEntries() — current behavior (lines ~1253–1332)
const fragment = document.createDocumentFragment();
// ... builds all card DOM nodes fresh ...
entryListEl.innerHTML = '';      // ← wipes the list
entryListEl.appendChild(fragment); // ← replaces with fresh nodes
```

Every new set of DOM nodes means:
- **Expanded cards collapse** — the `expandedIds` Set correctly tracks which entries should be expanded, but each card's *internal* sub-state (collapsed system prompt, collapsed tool-call args, collapsed tools section, raw JSON toggled open) is thrown away.
- **Scroll position resets** — the browser may or may not restore scroll, but any scroll position within a card body is lost because the element is destroyed.
- **Focused element is destroyed** — if the user has keyboard focus on a button inside a card, that DOM node is gone and focus falls back to `<body>`.

### What State Is Currently Preserved

The `expandedIds` Set (line 683) is a module-level variable and survives re-renders. The key used is:
```javascript
(entry.Timestamp || '') + '_' + (entry.SessionId || '') + '_' + (entry.Type || '')
```
So cards that were **expanded** do get re-expanded after a refresh — but *all internal content* is re-rendered from scratch (lazy body build at line 1310/1320), losing any toggled state inside the body.

### What State Is Lost on Every Refresh

| State | DOM Location | Currently Preserved? |
|---|---|---|
| Card expanded/collapsed | `.entry-card.expanded` class | ✅ Yes (via `expandedIds` Set) |
| System prompt expanded | `.system-msg-preview` show/hide | ❌ No |
| Tool call args collapsed | `.tool-call-block.collapsed` class | ❌ No |
| Tools section collapsed | section header toggle state | ❌ No |
| Raw JSON visible | `#<id>` display style | ❌ No |
| Scroll position of `#entry-list` | `scrollTop` | ❌ No |
| Scroll position of card body | inner scroll | ❌ No |
| Keyboard focus | `document.activeElement` | ❌ No |

---

## 2. Solution Design

### Chosen Approach: Capture & Restore State Around Re-Renders

The simplest and most robust approach is to **snapshot the user's UI state immediately before** rebuilding the DOM, and **reapply it immediately after**. No virtual DOM or diffing library is needed.

This is preferable over a full diff-based render because:
- The existing `renderEntries()` produces HTML strings (not a VDOM), so diffing would require a larger refactor.
- Issue #3 already refactors the body renderer — a coord strategy handles interaction (see §5).
- The state to preserve is well-understood and small.

### State Snapshot Object

```javascript
// Captured before renderEntries() rebuilds the DOM
const snapshot = {
  scrollTop: entryListEl.scrollTop,
  focusedKey: null,          // data-key of the card that holds the focused element
  expandedBodies: {}         // key → object of internal toggle states
};
```

#### Internal Body State Per Card

For each **currently expanded** card, walk the live DOM to record:

```javascript
snapshot.expandedBodies[key] = {
  systemPromptExpanded: bool,   // was the system prompt "show more" clicked?
  collapsedToolCalls: Set,      // IDs of tool-call blocks in collapsed state
  collapsedSections: Set,       // IDs of section headers in collapsed state
  rawJsonVisible: bool          // was "Show Raw JSON" toggled open?
};
```

---

## 3. Implementation Steps

### Step 1 — Add `captureUiState()` helper

```javascript
function captureUiState() {
  const state = {
    scrollTop: entryListEl.scrollTop,
    focusedKey: null,
    bodies: {}
  };

  // Identify which card holds focus (if any)
  const active = document.activeElement;
  if (active && active !== document.body) {
    const card = active.closest('[data-key]');
    if (card) state.focusedKey = card.dataset.key;
  }

  // Snapshot internal toggle state of every expanded card body
  entryListEl.querySelectorAll('.entry-card.expanded').forEach(card => {
    const key = card.dataset.key;
    const body = card.querySelector('.entry-body');
    if (!body) return;

    const bodyState = {
      systemPromptExpanded: false,
      rawJsonVisible: false,
      collapsedBlocks: new Set()  // IDs of .tool-call-block or .tool-result-block with .collapsed
    };

    // System prompt: check if the preview is hidden (meaning full text is shown)
    const sysPreview = body.querySelector('.system-msg-preview');
    if (sysPreview) {
      bodyState.systemPromptExpanded = (sysPreview.style.display === 'none');
    }

    // Raw JSON container
    const rawContainer = body.querySelector('.raw-json-container');
    if (rawContainer) {
      bodyState.rawJsonVisible = (rawContainer.style.display === 'block');
    }

    // Collapsed blocks (tool-call-block, tool-result-block)
    body.querySelectorAll('.tool-call-block.collapsed, .tool-result-block.collapsed').forEach(el => {
      if (el.id) bodyState.collapsedBlocks.add(el.id);
    });

    // Collapsed sections (tools-defined section etc.)
    body.querySelectorAll('[data-section-id]').forEach(el => {
      // Store data-section-id values of collapsed sections
    });

    state.bodies[key] = bodyState;
  });

  return state;
}
```

> **Note to developer**: Confirm the exact selectors against the current DOM structure. The selectors above are derived from the CSS class names already in use (lines 589–595 of `index.html`).

---

### Step 2 — Add `restoreUiState(state)` helper

```javascript
function restoreUiState(state) {
  // 1. Restore scroll position
  entryListEl.scrollTop = state.scrollTop;

  // 2. Restore internal body toggle states for expanded cards
  entryListEl.querySelectorAll('.entry-card.expanded').forEach(card => {
    const key = card.dataset.key;
    const bodyState = state.bodies[key];
    if (!bodyState) return;

    const body = card.querySelector('.entry-body');
    if (!body) return;

    // System prompt
    if (bodyState.systemPromptExpanded) {
      const btn = body.querySelector('.expand-msg-btn');
      if (btn) toggleSystemPrompt(/* id */, btn); // or replicate the DOM manipulation directly
    }

    // Raw JSON
    if (bodyState.rawJsonVisible) {
      const rawContainer = body.querySelector('.raw-json-container');
      if (rawContainer) rawContainer.style.display = 'block';
      const btn = body.querySelector('.raw-toggle-btn');
      if (btn) btn.textContent = '📋 Hide Raw JSON';
    }

    // Collapsed tool/result blocks — re-collapse any that were collapsed
    bodyState.collapsedBlocks.forEach(id => {
      const block = document.getElementById(id);
      if (block && !block.classList.contains('collapsed')) {
        block.classList.add('collapsed');
      }
    });
  });

  // 3. Restore focus
  if (state.focusedKey) {
    const card = entryListEl.querySelector(`[data-key="${CSS.escape(state.focusedKey)}"]`);
    if (card) {
      // Focus the card header button as a best-effort proxy
      const focusTarget = card.querySelector('.entry-header') || card;
      focusTarget.focus({ preventScroll: true });
    }
  }
}
```

---

### Step 3 — Add `data-key` attribute to card elements

The card DOM node needs to carry its key for the state capture/restore selectors to work.

In `renderEntries()`, update the card creation:

```javascript
// Current (line ~1273):
card.className = `entry-card${isExpanded ? ' expanded' : ''}`;

// Updated:
card.className = `entry-card${isExpanded ? ' expanded' : ''}`;
card.dataset.key = key;   // ← add this line
```

---

### Step 4 — Wire state capture/restore into `renderEntries()`

```javascript
function renderEntries() {
  const uiState = captureUiState();   // ← NEW: snapshot before DOM wipe

  const filtered = applyFilters();
  entryCountEl.textContent = `${filtered.length} entr${filtered.length !== 1 ? 'ies' : 'y'}`;

  if (filtered.length === 0) {
    entryListEl.innerHTML = `<p class="no-entries">No entries match the current filters.</p>`;
    return;
  }

  const fragment = document.createDocumentFragment();
  filtered.forEach(entry => {
    const key = getKey(entry);
    // ... (existing card build logic unchanged) ...
  });

  entryListEl.innerHTML = '';
  entryListEl.appendChild(fragment);

  restoreUiState(uiState);             // ← NEW: reapply state after DOM rebuild
}
```

---

### Step 5 — Ensure expanded card bodies are rebuilt before `restoreUiState`

Currently, card bodies are rendered **lazily** the first time a card is expanded (click handler). After a refresh, expanded cards have their bodies re-rendered inside the `renderEntries()` loop (line 1320):

```javascript
if (isExpanded) {
  bodyEl.innerHTML = `<div class="structured-body">${renderStructuredBody(entry)}</div>`;
}
```

This is correct — the body HTML is present in the DOM by the time `restoreUiState()` runs at the end of `renderEntries()`. No change needed here, just verify the order is correct.

---

### Step 6 — (Optional Enhancement) Debounce filter-triggered re-renders

Filter changes (`filterType.change`, `filterSession.input`) also call `renderEntries()`. Apply the same `captureUiState` / `restoreUiState` pattern there — it is already handled by the same function wrapper.

However, for **filter-triggered** renders the user is actively changing state, so a simple approach is to **skip state restoration when the render was triggered by a user filter interaction** (use a flag: `let renderSource = 'auto'`).

This is a low-priority enhancement; the core fix (Steps 1–5) is sufficient.

---

## 4. Coordination with Issue #3

Issue #3 (LLM Traffic Structured Viewer) is currently in **check/review** state and has already been implemented. Its work:

- Added `renderStructuredBody()`, replacing the raw `<pre>` body renderer.
- Updated `renderEntries()` to call the structured renderer.
- Introduced toggle functions: `toggleSystemPrompt()`, `toggleCollapsible()`, `toggleSectionCollapse()`, `toggleRawJson()`.

### Coordination Strategy

> ⚠️ **Issue #3's implementation is the baseline for this fix.** Do not base this fix on the pre-Issue-#3 code state.

Since Issue #3 introduced all the toggle mechanisms this fix needs to restore, the developer must:

1. **Pull the latest code** (Issue #3 already merged/in-check) as the working baseline.
2. **Verify the exact CSS class names and IDs** used by the toggle functions in the current `index.html` — the selectors in this plan are based on the reviewed source but should be confirmed line-by-line.
3. **Run through the acceptance criteria** for both Issue #3 and Issue #2 after implementing to ensure neither fix regresses the other.

There is **no structural conflict** — Issue #3 refactors the body renderer; Issue #2 adds state capture/restore wrappers around `renderEntries()`. They are orthogonal changes.

---

## 5. Acceptance Criteria

### Functional

- [ ] **Scroll position preserved**: Scrolling to a specific entry in the list, then waiting 5 seconds (or triggering manual refresh) — the list stays scrolled to the same position.
- [ ] **Expanded cards stay expanded**: Opening a card, waiting 5+ seconds — the card remains open without collapsing.
- [ ] **System prompt expanded state preserved**: Clicking "Show full system prompt" and waiting 5 seconds — the expanded state is maintained.
- [ ] **Tool call args expanded/collapsed preserved**: Expanding or collapsing tool call arg blocks — state is maintained across refresh.
- [ ] **Raw JSON toggle preserved**: Clicking "Show Raw JSON" on a card and waiting — the raw view stays visible.
- [ ] **Focus not stolen**: If a button inside a card is focused (via keyboard Tab navigation), the next auto-refresh must not cause focus to jump to `<body>` or elsewhere.
- [ ] **New entries appear**: When new LLM traffic arrives between poll cycles, new cards appear at the top (or bottom, per current sort order) without disrupting the user's view of existing entries.

### Non-Regression

- [ ] All existing filter functionality (type dropdown, session text filter, limit) continues to work.
- [ ] Cards still expand/collapse correctly on click after the fix.
- [ ] No JavaScript errors in the browser console during normal operation.
- [ ] The 5-second auto-refresh interval is unchanged.

---

## 6. Effort Estimate

| Task | Estimate |
|---|---|
| Study current `renderEntries()` and toggle function implementations | 30 min |
| Implement `captureUiState()` | 45 min |
| Implement `restoreUiState()` | 45 min |
| Add `data-key` attribute, wire into `renderEntries()` | 15 min |
| Manual testing against live `llm_traffic.jsonl` data | 30 min |
| Edge case handling (empty list, filter change, new entries) | 30 min |
| **Total** | **~3–4 hours** |

---

## 7. Files to Modify

| File | Change |
|---|---|
| `Abo.Pm/wwwroot/llm-traffic/index.html` | Add `captureUiState()`, `restoreUiState()`, add `data-key` to card DOM, wire both into `renderEntries()` |

> **No backend changes required.**

---

## 8. Developer Notes

- The `getKey(entry)` function (line 698) currently produces `Timestamp_SessionId_Type` — this is used as the `data-key` value. Verify this is unique enough; if two entries can share the same key, the snapshot could mis-restore. If uniqueness is a concern, append an index.
- The `CSS.escape()` call in `restoreUiState()` is required if the key contains characters that are not valid in CSS attribute selectors (e.g. `:` in ISO timestamps).
- For focus restoration, returning focus to the **card header** is an acceptable proxy — restoring exact sub-element focus is fragile and unnecessary.
- The `toggleSystemPrompt`, `toggleCollapsible`, `toggleSectionCollapse`, and `toggleRawJson` functions are exposed on `window` (lines ~1203–1234). Prefer replicating the DOM manipulation logic directly in `restoreUiState()` rather than calling them, to avoid double-toggle bugs.
