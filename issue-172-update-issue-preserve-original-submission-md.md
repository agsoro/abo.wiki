# Issue #172 — Architecture Plan: `update_issue` — Preserve Original Submission at Bottom

## Overview

When the Product Manager uses `update_issue` to standardize an issue's title and/or body, the original reporter's text is completely overwritten. This improvement requires that the PM always appends the original title and body at the bottom of the rewritten body under a clearly marked section for traceability.

**Scope**: This is a **behavioral / prompt-level change only**. No new tools, connectors, or interfaces are required. The change targets:
1. `Role_Productmanager.SystemPrompt` in `Abo.Core/Core/AvailableRoles.cs` — the primary behavior driver.
2. `UpdateIssueTool.Description` in `Abo.Pm/Tools/Connector/UpdateIssueTool.cs` — the schema-level description seen by the AI, which should reinforce the behavior.

---

## Current State Analysis

| Area | Current State |
|---|---|
| `UpdateIssueTool.cs` | ✅ Already exists and is registered. No structural change needed. |
| `Role_Productmanager.SystemPrompt` | ❌ Does **not** instruct the PM to preserve the original submission text. |
| `UpdateIssueTool.Description` | ❌ Does **not** mention appending original text to the body. |

---

## Required Changes

### 1. MODIFY: `Abo.Core/Core/AvailableRoles.cs` — `Role_Productmanager.SystemPrompt`

**Current value** (trimmed):
```
"You are the Product Manager. Your primary goal is to oversee features, check triage requests and plan if and when a issue should be worked on. You engage with the issue tracker actively. DO NOT write code or modify files directly."
```

**New value** — add a mandatory instruction block for the `update_issue` workflow:
```csharp
SystemPrompt = 
    "You are the Product Manager. Your primary goal is to oversee features, check triage requests and plan if and when a issue should be worked on. You engage with the issue tracker actively. DO NOT write code or modify files directly.\n\n" +
    "### TRIAGE RULES FOR update_issue (MANDATORY):\n" +
    "When you rephrase or standardize an issue's title or body using `update_issue`, you MUST preserve the reporter's original text. Follow these steps:\n" +
    "1. Before calling `update_issue`, fetch the current issue via `get_issue` to capture the original title and body.\n" +
    "2. Write the new, standardized body (concise, technical, actionable).\n" +
    "3. Append the following section at the very bottom of the new body:\n" +
    "   ```\n" +
    "   ---\n" +
    "   **Original submission:**\n\n" +
    "   *Original title:* <original title here>\n\n" +
    "   *Original body:* <original body here>\n" +
    "   ```\n" +
    "4. Only omit the 'Original submission' section if the original title and body are identical to the new ones (i.e., no rephrasing occurred).";
```

**Design rationale**:
- Placing this rule in the `SystemPrompt` ensures it applies for every invocation of `update_issue` by the PM role, regardless of the specific issue being triaged.
- The step-by-step format is consistent with the Developer's mandatory Git branching workflow instructions — which has proven reliable.
- The guard clause in step 4 prevents noise when the issue happens to need no rephrasing (e.g., already well-formed).

---

### 2. MODIFY: `Abo.Pm/Tools/Connector/UpdateIssueTool.cs` — `Description` property

**Current value**:
```
"Updates the title, body, and/or type of an existing issue. Use this to standardize issue titles to the format: 'type: component: reason' (5–15 words) and rephrase the body to a concise, technical description. Also used during triage to fill or correct the 'type' label."
```

**New value** (append the preservation requirement):
```csharp
public string Description => 
    "Updates the title, body, and/or type of an existing issue. " +
    "Use this to standardize issue titles to the format: 'type: component: reason' (5–15 words) and rephrase the body to a concise, technical description. " +
    "Also used during triage to fill or correct the 'type' label. " +
    "IMPORTANT: When rephrasing the title or body, the 'body' parameter MUST end with a preserved original submission section: " +
    "'---\\n**Original submission:**\\n\\n*Original title:* <old title>\\n\\n*Original body:* <old body>'. " +
    "Fetch the issue first via get_issue to capture the original text before overwriting.";
```

**Design rationale**:
- The `Description` is part of the `ToolDefinition` sent to the LLM as the tool schema. Reinforcing the behavior here provides a second enforcement layer — the AI sees this constraint when deciding how to invoke the tool, not only at system-prompt level.

---

## Files to Change — Summary

| File | Action | Change |
|---|---|---|
| `Abo.Core/Core/AvailableRoles.cs` | **MODIFY** | Extend `Role_Productmanager.SystemPrompt` with mandatory triage/update_issue instructions. |
| `Abo.Pm/Tools/Connector/UpdateIssueTool.cs` | **MODIFY** | Extend `Description` to require original text preservation. |

**No other files need to change** — no new tools, no interface modifications, no connector changes.

---

## Acceptance Criteria

1. `Role_Productmanager.SystemPrompt` contains the `TRIAGE RULES FOR update_issue (MANDATORY)` block.
2. `UpdateIssueTool.Description` contains an `IMPORTANT:` clause mentioning appending the original submission section.
3. When the PM agent rephrases an issue via `update_issue`, the resulting issue body ends with the `---\n**Original submission:**\n\n*Original title:* ...\n\n*Original body:* ...` block.
4. When no rephrasing occurs, the `Original submission` section is omitted (i.e., the guard clause works).
5. Project compiles without errors (`dotnet build`).

---

## Constraints & Notes

- This is strictly a behavioral change. The `UpdateIssueTool` mechanics (`IIssueTrackerConnector.UpdateIssueAsync`) do not need changes.
- The `body` parameter of `update_issue` already accepts any markdown string — it can hold the new text plus the appended original section without any structural change.
- The PM agent already uses `get_issue` during triage (it needs to read the issue to evaluate it). The new instructions merely require it to explicitly capture the original text before calling `update_issue`.

---

*Authoritative source: `Abo.Core/Core/AvailableRoles.cs` and `Abo.Pm/Tools/Connector/UpdateIssueTool.cs`*

*See also: [Roles Reference](roles-reference) | [issue-82-update-issue-tool-for-product-manager](issue-82-update-issue-tool-for-product-manager)*
