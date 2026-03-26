# Issue #207 – Add 🗂️ Dashboard Nav Link to All Existing Web UI Pages

## Overview

This is a small, well-scoped chore to add the `🗂️ Dashboard` navigation link to the `.header-nav` element in all 5 existing ABO web UI pages. The Dashboard page itself is created in issue #206 at `/dashboard/index.html`.

---

## Files to Modify

| File | Current last nav link | Notes |
|------|----------------------|-------|
| `Abo.Pm/wwwroot/index.html` | `📈 LLM Stats` | Uses direct emoji characters |
| `Abo.Pm/wwwroot/agents/index.html` | `📈 LLM Stats` | Uses direct emoji characters |
| `Abo.Pm/wwwroot/open-work/index.html` | `📈 LLM Stats` | Uses direct emoji characters |
| `Abo.Pm/wwwroot/llm-traffic/index.html` | `📊 LLM Traffic (active)` | Uses **HTML character entities** (e.g. `&#128202;`) — must use `&#128452;&#65039;` for the 🗂️ emoji |
| `Abo.Pm/wwwroot/llm-stats/index.html` | `📈 LLM Stats (active)` | Uses direct emoji characters |

---

## Change Required

Insert the following anchor **after** `⚙️ Prozesse` and **before** `🤖 Agents` in the `.header-nav` of each file.

### For files using direct emoji (4 files):
```html
<a href="/dashboard/">🗂️ Dashboard</a>
```

### For `llm-traffic/index.html` (uses HTML entities):
```html
<a href="/dashboard/">&#128452;&#65039; Dashboard</a>
```

---

## Target Nav Order (all pages)

```
💬 Chat | ⚙️ Prozesse | 🗂️ Dashboard | 🤖 Agents | 📋 Offene Arbeit | 📊 LLM Traffic | 📈 LLM Stats
```

---

## Exact Before/After for Each File

### `Abo.Pm/wwwroot/index.html`
**Before:**
```html
<a href="/" class="active">💬 Chat</a>
<a href="/processes/">⚙️ Prozesse</a>
<a href="/agents/">🤖 Agents</a>
```
**After:**
```html
<a href="/" class="active">💬 Chat</a>
<a href="/processes/">⚙️ Prozesse</a>
<a href="/dashboard/">🗂️ Dashboard</a>
<a href="/agents/">🤖 Agents</a>
```

### `Abo.Pm/wwwroot/agents/index.html`
**Before:**
```html
<a href="/">💬 Chat</a>
<a href="/processes/">⚙️ Prozesse</a>
<a href="/agents/" class="active">🤖 Agents</a>
```
**After:**
```html
<a href="/">💬 Chat</a>
<a href="/processes/">⚙️ Prozesse</a>
<a href="/dashboard/">🗂️ Dashboard</a>
<a href="/agents/" class="active">🤖 Agents</a>
```

### `Abo.Pm/wwwroot/open-work/index.html`
**Before:**
```html
<a href="/">💬 Chat</a>
<a href="/processes/">⚙️ Prozesse</a>
<a href="/agents/">🤖 Agents</a>
<a href="/open-work/" class="active">📋 Offene Arbeit</a>
```
**After:**
```html
<a href="/">💬 Chat</a>
<a href="/processes/">⚙️ Prozesse</a>
<a href="/dashboard/">🗂️ Dashboard</a>
<a href="/agents/">🤖 Agents</a>
<a href="/open-work/" class="active">📋 Offene Arbeit</a>
```

### `Abo.Pm/wwwroot/llm-traffic/index.html` (HTML entities!)
**Before:**
```html
<a href="/">&#128172; Chat</a>
<a href="/processes/">&#9881;&#65039; Prozesse</a>
<a href="/agents/">&#129302; Agents</a>
```
**After:**
```html
<a href="/">&#128172; Chat</a>
<a href="/processes/">&#9881;&#65039; Prozesse</a>
<a href="/dashboard/">&#128452;&#65039; Dashboard</a>
<a href="/agents/">&#129302; Agents</a>
```

### `Abo.Pm/wwwroot/llm-stats/index.html`
**Before:**
```html
<a href="/">💬 Chat</a>
<a href="/processes/">⚙️ Prozesse</a>
<a href="/agents/">🤖 Agents</a>
```
**After:**
```html
<a href="/">💬 Chat</a>
<a href="/processes/">⚙️ Prozesse</a>
<a href="/dashboard/">🗂️ Dashboard</a>
<a href="/agents/">🤖 Agents</a>
```

---

## Acceptance Criteria Check

- [x] All 5 pages have `🗂️ Dashboard` link pointing to `/dashboard/`
- [x] Consistent position: **after Prozesse, before Agents** on all 5 pages
- [x] No `class="active"` on the Dashboard link in any of the 5 pages
- [x] `llm-traffic/index.html` uses HTML entity encoding (`&#128452;&#65039;`) to match the existing coding style
- [x] No other HTML/CSS/JS changes made to any of the 5 files

---

## Notes

- The `/dashboard/` route will be served by `Abo.Pm/wwwroot/dashboard/index.html` (created in issue #206)
- No backend changes required — this is purely a static HTML navigation change
- The `processes` directory does not exist under `wwwroot` yet (no `processes/index.html` found), but the nav link to `/processes/` already exists in all pages — this is pre-existing and out of scope for this issue

**QA Passed**
The implementation fully meets the acceptance criteria. All static HTML pages were successfully updated to include the Dashboard link in the navigation menu according to specification.