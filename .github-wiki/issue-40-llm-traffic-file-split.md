# Issue #40 — LLM Traffic: Split Monolithic `index.html` into Multiple Files

## Summary

`Abo.Pm/wwwroot/llm-traffic/index.html` is a ~900-line monolithic file containing all CSS (~330 lines), HTML markup (~60 lines), and JavaScript (~500 lines) for the LLM Traffic Viewer page. This refactor extracts CSS and JS into separate files for improved maintainability and code reviewability. **No functional changes.**

---

## Target File Layout

| File | Content |
|---|---|
| `Abo.Pm/wwwroot/llm-traffic/index.html` | Lean HTML shell only — `<link>` and `<script>` tags |
| `Abo.Pm/wwwroot/llm-traffic/llm-traffic.css` | All CSS (`:root` variables, layout, all component styles, animation) |
| `Abo.Pm/wwwroot/llm-traffic/llm-traffic.js` | All JavaScript (IIFE, helpers, rendering pipeline, data fetching, polling) |

---

## Extraction Boundaries

### `llm-traffic.css`

Extract everything inside the `<style>...</style>` block in `<head>` (lines ~8–338 of the current file). This includes:

- `:root` CSS custom property definitions (color tokens, role badge colors, finish reason colors)
- `* { box-sizing: border-box; }` reset
- `body`, `header`, `.header-nav`, `#status-indicator`, `#status-dot`, `@keyframes pulse`
- `main`, `.toolbar`, `#entry-count`
- `.entry-list`, `.entry-card`, `.entry-header`, `.type-badge` (REQUEST/RESPONSE/ERROR/SUMMARY variants)
- `.entry-timestamp`, `.entry-session`, `.header-meta-badges`, `.meta-pill` (and all variant color overrides)
- `.entry-preview`, `.expand-icon`
- `.entry-body`
- `.structured-body`, `.section-block`, `.section-header`, `.section-content`
- `.meta-grid`, `.meta-item`, `.meta-label`, `.meta-value`
- `.msg-row`, `.role-badge` (system/user/assistant/tool variants)
- `.msg-content`, `.system-prompt-preview`, `.system-prompt-full`, `.expand-msg-btn`
- `.tool-calls-container`, `.tool-call-block`, `.tool-call-header`, `.tool-call-name`, `.tool-call-id-label`, `.tool-call-args`
- `.tool-result-block`, `.tool-result-header`, `.tool-result-id`, `.tool-result-content`
- `.usage-grid`, `.usage-stat`, `.usage-label`, `.usage-value` (tokens-in/out/total/cost variants)
- `.finish-badge` (stop/tool_calls/length variants)
- `.raw-toggle-area`, `.raw-toggle-btn`, `.raw-json-container`, `.raw-json-container pre`
- `.error-body pre`
- `.toggle-icon`, `.collapsed` rules
- `.empty-state`, `#last-updated`

### `llm-traffic.js`

Extract the entire `<script>...</script>` block content (the full IIFE and all `window.*` global callbacks). Preserve verbatim:

- `(function () { 'use strict'; ... })();` IIFE wrapper
- All DOM refs, state variables (`allEntries`, `expandedIds`, `cardRegistry`)
- All helper functions: `escapeHtml`, `getEntryKey`, `formatTimestamp`, `formatCost`, `tryParseJson`, `prettyJson`, `parsePossibleStringJson`
- All rendering functions: `getDisplayType`, `buildHeaderMeta`, `renderStructuredBody`, `renderRequest`, `renderResponse`, `renderError`, `renderFallback`, and all `render*Section`/`render*Content` helpers
- Global callback functions (must remain `window.*` globals for inline `onclick=` handlers in dynamically generated HTML):
  - `window.toggleSystemPrompt`
  - `window.toggleCollapsible`
  - `window.toggleSectionCollapse`
  - `window.toggleRawJson`
- `buildCard`, `applyFilters`, `renderEntries`, `fetchData` functions
- Event listeners and initial `fetchData()` call + `setInterval`

### `index.html` (result after extraction)

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ABO - LLM Traffic Viewer</title>
    <link rel="stylesheet" href="llm-traffic.css">
</head>
<body>
    <header>
        <h1>&#128202; LLM Traffic <span style="font-size: 1rem; color: var(--text-muted); font-weight: normal;">Viewer</span></h1>
        <nav class="header-nav">
            <a href="/">&#128172; Chat</a>
            <a href="/processes/">&#9881;&#65039; Prozesse</a>
            <a href="/agents/">&#129302; Agents</a>
            <a href="/open-work/">&#128203; Offene Arbeit</a>
            <a href="/llm-traffic/" class="active">&#128202; LLM Traffic</a>
            <a href="/llm-stats/">&#128200; LLM Stats</a>
        </nav>
        <div id="status-indicator">
            <div id="status-dot"></div>
            <span id="status-text">Connecting...</span>
        </div>
    </header>

    <main>
        <div class="toolbar">
            <label>
                Type:
                <select id="filter-type">
                    <option value="">All</option>
                    <option value="REQUEST">REQUEST</option>
                    <option value="RESPONSE">RESPONSE</option>
                    <option value="SUMMARY_REQUEST">SUMMARY_REQUEST</option>
                    <option value="SUMMARY_RESPONSE">SUMMARY_RESPONSE</option>
                    <option value="ERROR">ERROR</option>
                </select>
            </label>
            <label>
                Session:
                <input type="text" id="filter-session" placeholder="Filter by session ID..." style="width: 200px;">
            </label>
            <label>
                Limit:
                <input type="number" id="limit-input" value="100" min="1" max="1000" style="width: 80px;">
            </label>
            <div class="spacer"></div>
            <span id="entry-count">0 entries</span>
        </div>

        <div id="entry-list" class="entry-list">
            <div class="empty-state">
                <div class="icon">&#9203;</div>
                <p>Loading data...</p>
            </div>
        </div>

        <div id="last-updated"></div>
    </main>

    <script src="llm-traffic.js" defer></script>
</body>
</html>
```

---

## Implementation Rules

1. **No functional changes** — pure mechanical extraction, zero behavior change.
2. The `<link rel="stylesheet" href="llm-traffic.css">` tag goes in `<head>` (replacing the `<style>` block).
3. The `<script src="llm-traffic.js" defer></script>` tag goes at the end of `<body>` (replacing the `<script>` block). The `defer` attribute is safe here because the script uses `document.getElementById(...)` calls inside an IIFE that runs after DOM is ready — `defer` preserves this.
4. **Do not restructure or refactor** the CSS or JS content — copy verbatim.
5. **Do not modify** the `window.toggleSystemPrompt`, `window.toggleCollapsible`, `window.toggleSectionCollapse`, `window.toggleRawJson` global assignments — they are required for inline `onclick=` event handlers in dynamically generated HTML.
6. No server-side changes needed — `app.UseStaticFiles()` in `Program.cs` already serves all `wwwroot` files including `.css` and `.js`.
7. Other pages (`llm-stats`, `agents`, `open-work`) are **out of scope** for this issue.

---

## Files to Create / Modify

| Action | File |
|---|---|
| **Modify** | `Abo.Pm/wwwroot/llm-traffic/index.html` |
| **Create** | `Abo.Pm/wwwroot/llm-traffic/llm-traffic.css` |
| **Create** | `Abo.Pm/wwwroot/llm-traffic/llm-traffic.js` |

---

## Verification Checklist (for Developer)

- [ ] `index.html` contains only HTML shell, `<link>` and `<script>` tags — no `<style>` or inline `<script>` blocks
- [ ] `llm-traffic.css` loads correctly (page is visually identical)
- [ ] `llm-traffic.js` loads correctly (all interactivity works: expand/collapse cards, filter controls, polling)
- [ ] All four `window.*` toggles work: `toggleSystemPrompt`, `toggleCollapsible`, `toggleSectionCollapse`, `toggleRawJson`
- [ ] No browser console errors
- [ ] Static file serving confirmed via browser DevTools (200 OK for `.css` and `.js`)

---

## Risk

**Low.** Pure mechanical extraction with no logic changes. ASP.NET static file middleware is already in place. The only risk is accidental content omission during copy — mitigated by the verification checklist above.
