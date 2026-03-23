# Issue 39 – `read_file`: `important` Parameter for Size Limit Override

**Status:** Planned  
**Priority:** Should-have  
**Label:** `env: abo`  
**Issue:** [#39](https://github.com/...) – *tool: read_file: add a parameter to override the size limits on important files*

---

## 1. Problem Statement

The `read_file` tool currently enforces a hard 50 KB size limit on all files. When an agent needs to read a large-but-critical file (e.g., a generated JSON report, a large config, a compiled output log), it receives an error and cannot proceed — even when there is no alternative and the cost is understood and accepted. The issue requests a 5× size multiplier (up to 250 KB) when the agent explicitly flags a file as "important".

---

## 2. Architecture Overview

The affected stack has three layers:

```
ReadFileTool.cs           (Abo.Pm/Tools/Connector)       ← LLM-facing tool definition & argument parsing
       ↓
IWorkspaceConnector.cs    (Abo.Core/Core/Connectors)      ← Interface contract
       ↓
LocalWorkspaceConnector.cs (Abo.Core/Core/Connectors)     ← Actual file I/O + size enforcement
```

All three layers must be updated in lockstep. The change flows top-down: the LLM sees the new parameter via the JSON schema in `ReadFileTool`, passes it down through the interface, and the connector applies the correct limit.

---

## 3. Design Decisions

### 3.1 Parameter Name & Type

| Attribute | Decision | Rationale |
|-----------|----------|-----------|
| **Name** | `important` | Matches the issue wording exactly; semantically clear to the LLM |
| **Type** | `bool` (optional, default `false`) | Simple; avoids ambiguity; not a numeric multiplier the LLM must calculate |
| **Required** | No | Full backward compatibility — existing calls without the parameter behave identically |

### 3.2 Size Limits

| Mode | Limit | Rationale |
|------|-------|-----------|
| Normal (`important = false` or omitted) | **50 KB** | Existing behavior, unchanged |
| Important (`important = true`) | **250 KB** | Exactly 5× the normal limit, as requested in the issue |

**Why 250 KB and not higher?**  
250 KB (256 000 bytes) is a pragmatic cap:
- Keeps LLM context window usage controlled (large files dominate the context)
- Reflects the issue's explicit "factor 5" requirement
- Still safely below the 500 KB skip threshold used by `SearchRegexAsync`

### 3.3 Error Message

When the 250 KB limit is exceeded, the error message should clearly state the elevated limit was used, so an agent does not erroneously retry with `important=true` on a file that is genuinely too large:

```
Error: File '{relativePath}' exceeds the 250KB limit even for important files. The file is too large to be read by this tool.
```

### 3.4 Tool Description

The tool `Description` property **must be updated** to document the new parameter so the LLM knows when and how to use it. Clear guidance prevents overuse (agents flagging everything as `important`).

### 3.5 Security & Resource Implications

- **No path-traversal risk**: The `GetFullPath()` security check in `LocalWorkspaceConnector` is unaffected.
- **Memory**: Reading 250 KB into memory is negligible. The existing `ReadAllTextAsync` approach is retained.
- **LLM context cost**: The description must make clear that `important=true` is expensive (consumes more LLM context tokens). This is deliberate friction to prevent casual overuse.
- **No rate-limiting or audit logging needed** at this stage: the `important` flag is an agent-visible parameter; misuse is constrained by the LLM's instruction-following.

---

## 4. Detailed File Changes

### 4.1 `Abo.Core/Core/Connectors/IWorkspaceConnector.cs`

**Change:** Add `important` parameter to `ReadFileAsync` signature with default value `false`.

```csharp
// Before
Task<string> ReadFileAsync(string relativePath);

// After
Task<string> ReadFileAsync(string relativePath, bool important = false);
```

> **Backward compatibility:** The default value `false` means all existing call sites (none found in the codebase outside of `ReadFileTool` and `LocalWorkspaceConnector`) compile without modification.

---

### 4.2 `Abo.Core/Core/Connectors/LocalWorkspaceConnector.cs`

**Change:** Update `ReadFileAsync` to accept the `important` flag and apply the correct limit.

Add constants:

```csharp
/// <summary>Standard maximum file size for read_file (50 KB).</summary>
private const int StandardReadLimitBytes = 50 * 1024;

/// <summary>Elevated maximum file size when important=true (250 KB = 5× standard).</summary>
private const int ImportantReadLimitBytes = 250 * 1024;
```

Update the method:

```csharp
public async Task<string> ReadFileAsync(string relativePath, bool important = false)
{
    var path = GetFullPath(relativePath);
    if (!File.Exists(path)) return $"Error: File '{relativePath}' not found.";
    try
    {
        var fileInfo = new FileInfo(path);
        var limitBytes = important ? ImportantReadLimitBytes : StandardReadLimitBytes;
        var limitKb = limitBytes / 1024;

        if (fileInfo.Length > limitBytes)
        {
            return important
                ? $"Error: File '{relativePath}' exceeds the {limitKb}KB limit even for important files. The file is too large to be read by this tool."
                : $"Error: File '{relativePath}' exceeds the {limitKb}KB limit. Use the 'important' parameter if the file is critical and you accept the higher resource cost.";
        }

        return await File.ReadAllTextAsync(path);
    }
    catch (Exception ex)
    {
        return $"Error reading file: {ex.Message}";
    }
}
```

> **Note:** The normal-mode error message is updated to hint at the `important` parameter — this improves agent self-service without requiring CEO escalation.

---

### 4.3 `Abo.Pm/Tools/Connector/ReadFileTool.cs`

**Changes:**
1. Add `important` to the JSON schema `ParametersSchema` (optional bool).
2. Update `Description` to document the parameter and its cost implications.
3. Update `ExecuteAsync` to parse the optional bool and pass it to the connector.

```csharp
public string Description =>
    "Reads the contents of a file in the project directory using the provided relative path. " +
    "Files are limited to 50KB by default. Set 'important' to true only if the file is critical " +
    "and must be read in full — this raises the limit to 250KB but consumes significantly more " +
    "LLM context. Use sparingly.";

public object ParametersSchema => new
{
    type = "object",
    properties = new
    {
        relativePath = new
        {
            type = "string",
            description = "The relative path to the file to open (e.g., 'src/main.cs')."
        },
        important = new
        {
            type = "boolean",
            description = "Optional. Set to true to raise the size limit to 250KB for critical files. Use only when necessary as it costs more LLM context."
        }
    },
    required = new[] { "relativePath" },
    additionalProperties = false
};

public async Task<string> ExecuteAsync(string argumentsJson)
{
    try
    {
        using var doc = JsonDocument.Parse(argumentsJson);
        var root = doc.RootElement;

        if (!root.TryGetProperty("relativePath", out var pathEl))
            return "Error: relativePath parameter is required.";

        var relativePath = pathEl.GetString();
        if (string.IsNullOrWhiteSpace(relativePath))
            return "Error: relativePath cannot be empty.";

        bool important = false;
        if (root.TryGetProperty("important", out var importantEl)
            && importantEl.ValueKind == JsonValueKind.True)
        {
            important = true;
        }

        return await _connector.ReadFileAsync(relativePath, important);
    }
    catch (Exception ex)
    {
        return $"Error parsing arguments: {ex.Message}";
    }
}
```

> **Implementation note:** Switch from `Dictionary<string, string>` deserialization to `JsonDocument`-based parsing (matching the pattern established in `HttpGetTool.cs`) — this is more robust for mixed-type parameters (string + bool).

---

## 5. Files NOT Changed

| File | Reason |
|------|--------|
| `AvailableRoles.cs` | Roles reference the tool by name `"read_file"` only — no schema awareness |
| `SpecialistAgent.cs` | Tool is instantiated as `new ReadFileTool(_currentWorkspace)` — no changes needed |
| `IIssueTrackerConnector.cs` | Unrelated |
| All Wiki/Issue connectors | Unrelated |

---

## 6. Backward Compatibility

| Scenario | Behavior |
|----------|----------|
| Call with only `relativePath` (existing behavior) | ✅ Identical — `important` defaults to `false`, 50 KB limit applies |
| Call with `important: false` explicitly | ✅ Identical to default |
| Call with `important: true` | ✅ New behavior — 250 KB limit applied |
| Call with `important: null` or missing | ✅ Treated as `false` by the `JsonValueKind.True` check |

No breaking changes. No migration needed.

---

## 7. Testing Strategy

### 7.1 Unit Tests — `LocalWorkspaceConnector`

Create `ReadFileToolTests.cs` in `Abo.Tests/` covering:

| Test Case | `important` | File size | Expected result |
|-----------|-------------|-----------|-----------------|
| `ReadFile_UnderStandardLimit_Succeeds` | `false` | 10 KB | Returns content |
| `ReadFile_AtStandardLimit_Succeeds` | `false` | 50 KB | Returns content |
| `ReadFile_ExceedsStandardLimit_ReturnsError` | `false` | 60 KB | Error mentioning 50KB + important hint |
| `ReadFile_Important_UnderElevatedLimit_Succeeds` | `true` | 200 KB | Returns content |
| `ReadFile_Important_AtElevatedLimit_Succeeds` | `true` | 250 KB | Returns content |
| `ReadFile_Important_ExceedsElevatedLimit_ReturnsError` | `true` | 300 KB | Error mentioning 250KB |
| `ReadFile_DefaultBehavior_IsEquivalentToImportantFalse` | omitted | 60 KB | Same error as `important=false` |
| `ReadFile_FileNotFound_ReturnsError` | `true` | — | File not found error |

### 7.2 Unit Tests — `ReadFileTool` (JSON parsing)

| Test Case | Input JSON | Expected |
|-----------|-----------|----------|
| `ExecuteAsync_WithImportantTrue_PassesTrueToConnector` | `{"relativePath":"f.txt","important":true}` | Connector called with `important=true` |
| `ExecuteAsync_WithImportantFalse_PassesFalseToConnector` | `{"relativePath":"f.txt","important":false}` | Connector called with `important=false` |
| `ExecuteAsync_WithoutImportant_DefaultsFalse` | `{"relativePath":"f.txt"}` | Connector called with `important=false` |
| `ExecuteAsync_MissingRelativePath_ReturnsError` | `{}` | Error message returned |

### 7.3 Integration / Manual Verification

- Verify the JSON schema is correctly surfaced to the LLM (check `GetToolDefinitions()` output via the `SpecialistAgent`).
- Verify the updated error message for normal-limit breaches includes the hint about `important`.

---

## 8. Risks & Mitigations

| Risk | Likelihood | Mitigation |
|------|-----------|------------|
| LLM over-uses `important=true` on everything | Medium | Description explicitly warns about higher context cost |
| File > 250 KB fails silently without a clear message | Low | Distinct error messages for normal vs. important limit breaches |
| Binary/non-text files cause garbage output | Low (existing risk) | Not in scope; unchanged from current behavior |
| Interface change breaks other `IWorkspaceConnector` implementations | Low | Default parameter value `= false` ensures no compile errors |

---

## 9. Implementation Checklist (for Developer)

- [ ] `IWorkspaceConnector.cs` — add `bool important = false` to `ReadFileAsync` signature
- [ ] `LocalWorkspaceConnector.cs` — add `StandardReadLimitBytes` and `ImportantReadLimitBytes` constants; update `ReadFileAsync` logic and error messages
- [ ] `ReadFileTool.cs` — update `Description`; add `important` to `ParametersSchema`; refactor `ExecuteAsync` to use `JsonDocument` and pass `important` flag
- [ ] `Abo.Tests/ReadFileToolTests.cs` — create new test file with all unit tests listed in §7
- [ ] Run `dotnet test` — all existing tests must still pass
- [ ] Run `dotnet build` — zero warnings (project uses `TreatWarningsAsErrors = true`)

---

## 10. Summary

This is a minimal, surgical change touching exactly 3 source files. It is fully backward-compatible (optional parameter with a safe default), well-constrained in scope (250 KB hard cap = 5× the current limit as requested), and self-documenting to the LLM via an updated tool description that discourages casual overuse. The change follows the established patterns in the codebase (e.g., `HttpGetTool`'s `JsonDocument`-based parsing, named constants for limits).
