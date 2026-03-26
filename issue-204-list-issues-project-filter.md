# Issue #204 — `ListIssuesAsync`: Filter to Configured Projects Only

## Problem

`ListIssuesAsync` in `GitHubIssueTrackerConnector` currently calls `GET /repos/{owner}/{repo}/issues?per_page=30` (GitHub REST API), returning **all** open repository issues regardless of whether they belong to any configured GitHub Project.

`IssueTrackerConfig.ProjectTitles` (a `Dictionary<string, string>` mapping logical key → GitHub project title) is already in use for `EnrichIssuesWithProjectFieldsAsync` and `SyncProjectV2Async`, but the initial issue fetch is completely unfiltered.

**Consequences:**
- Agents see issues outside their project scope → incorrect triage, false "active work" displays.
- Enrichment calls (`EnrichIssuesWithProjectFieldsAsync`) are wasted on issues that will never belong to any configured project.
- `state` / `labels` filters applied at REST level don't help with project scoping at all.
- The 30-issue hard cap is an arbitrary limit that doesn't map to any project boundary.

---

## Solution Design

### Core Approach: Replace REST-based List with GraphQL Project Items

When `_config.ProjectTitles` is populated, `ListIssuesAsync` should **query GitHub Projects V2 items via GraphQL** instead of using the REST issues endpoint. This reuses the existing GraphQL infrastructure already present in `EnrichIssuesWithProjectFieldsAsync`.

The REST fallback (current behavior) is **retained** for when `ProjectTitles` is empty (e.g., filesystem connector, unconfigured GitHub environments).

---

### New `ListIssuesAsync` Flow (when `ProjectTitles` is configured)

```
foreach configured project in _config.ProjectTitles:
  → GraphQL query: organization/user → projectsV2 (by title) → items(first: 100) → content (Issue) + fieldValues (Status)
  → Collect IssueRecord entries from project items
  → Apply state filter locally (compare issue.State)
  → Apply label filter locally (compare issue.Labels)
  → Merge and deduplicate across projects (by issue Id)
→ Return filtered, deduplicated IssueRecord list
```

---

### GraphQL Query

The query used in `EnrichIssuesWithProjectFieldsAsync` is adapted as the **primary data source**. It needs to also fetch issue-level fields (`state`, `title`, `body`, `labels`, `nodeId`) from the content:

```graphql
query($owner: String!) {
  organization(login: $owner) {
    projectsV2(first: 20) {
      nodes {
        title
        items(first: 100) {
          nodes {
            content {
              ... on Issue {
                number
                title
                body
                state
                url
                id          # nodeId
                labels(first: 20) {
                  nodes { name }
                }
              }
            }
            fieldValues(first: 10) {
              nodes {
                ... on ProjectV2ItemFieldSingleSelectValue {
                  name
                  field { ... on ProjectV2FieldCommon { name } }
                }
              }
            }
          }
        }
      }
    }
  }
}
```

This single GraphQL call replaces:
1. `GET /repos/.../issues?per_page=30` (REST)
2. `EnrichIssuesWithProjectFieldsAsync` (which would otherwise run after `ListIssuesAsync`)

---

### Filtering (Applied Locally After GraphQL Fetch)

| Filter | Mechanism |
|---|---|
| `state` parameter | Compare `issue.State` (from GraphQL `state` field, lowercased) against the requested state string |
| `labels` parameter | Check that all requested labels are contained in `issue.Labels` |
| Project scope | Only issues found in one of the configured projects are included |

> **Note:** GraphQL returns `state` as `OPEN` or `CLOSED` (uppercase). Normalize to lowercase before comparison.

---

### Pagination Consideration

The current `items(first: 100)` limit in the existing enrichment query is **sufficient for now** — most projects in scope have fewer than 100 active items. Pagination via `pageInfo { hasNextPage, endCursor }` + `items(first: 100, after: $cursor)` should be documented as a **known limitation** and addressed in a follow-up if needed.

A `Console.ForegroundColor = ConsoleColor.Yellow` warning should be emitted when the returned item count equals 100, indicating possible truncation.

---

### Enrichment Cache Integration

Because the GraphQL query now fetches all required data directly (including `Project` and `StepId`), the result can be **pre-warmed into `_enrichmentCache`** immediately after parsing, skipping any separate enrichment pass:

```csharp
_enrichmentCache[issue.Id] = (issue.Project, issue.StepId, DateTime.UtcNow);
```

This means that subsequent `GetIssueAsync` or `UpdateIssueAsync` calls within the same session will serve `Project` and `StepId` from cache, avoiding redundant GraphQL round trips.

---

### Fallback Behavior

If `_config.ProjectTitles` is null or empty → fall through to the existing REST-based implementation unchanged. This preserves backward compatibility for environments using `filesystem` tracker or unconfigured GitHub setups.

---

## Files to Modify

| File | Change |
|---|---|
| `Abo.Core/Integrations/GitHub/GitHubIssueTrackerConnector.cs` | **Modify `ListIssuesAsync`** (primary change); add private helper `FetchProjectItemsAsync`; update enrichment cache seeding |

**No interface changes required.** `IIssueTrackerConnector.ListIssuesAsync` signature is unchanged.

---

## Detailed Implementation Plan

### Step 1 — Add private helper `FetchProjectItemsAsync`

Extract the GraphQL project-item fetching logic into a reusable private method. This decouples the project item retrieval from the enrichment pipeline and makes `ListIssuesAsync` readable.

```csharp
/// <summary>
/// Queries all configured project titles via GraphQL and returns all issue items
/// mapped to IssueRecord, keyed by issue number (Id).
/// Warms the enrichment cache as a side effect.
/// </summary>
private async Task<List<IssueRecord>> FetchProjectItemsAsync()
{
    // Re-use EnsureProjectsCachedAsync for project node ID resolution
    await EnsureProjectsCachedAsync();

    var query = @"
query($owner: String!) {
  organization(login: $owner) {
    projectsV2(first: 20) {
      nodes {
        title
        items(first: 100) {
          pageInfo { hasNextPage }
          nodes {
            content {
              ... on Issue {
                number
                title
                body
                state
                id
                labels(first: 20) {
                  nodes { name }
                }
              }
            }
            fieldValues(first: 10) {
              nodes {
                ... on ProjectV2ItemFieldSingleSelectValue {
                  name
                  field { ... on ProjectV2FieldCommon { name } }
                }
              }
            }
          }
        }
      }
    }
  }
}";

    var results = new Dictionary<string, IssueRecord>(StringComparer.OrdinalIgnoreCase);

    var orgNode = await QueryOrgOrUserAsync(query, new { owner = _config.Owner });
    if (orgNode == null || !orgNode.Value.TryGetProperty("projectsV2", out var pV2)) return new List<IssueRecord>();

    foreach (var pNode in pV2.GetProperty("nodes").EnumerateArray())
    {
        var pTitle = pNode.GetProperty("title").GetString();
        // Only process configured projects
        if (pTitle == null || !_config.ProjectTitles.Values.Contains(pTitle, StringComparer.OrdinalIgnoreCase)) continue;

        var logicalKey = _config.ProjectTitles
            .FirstOrDefault(kv => string.Equals(kv.Value, pTitle, StringComparison.OrdinalIgnoreCase)).Key;

        if (!pNode.TryGetProperty("items", out var items)) continue;

        // Warn on pagination truncation
        if (items.TryGetProperty("pageInfo", out var pi) &&
            pi.TryGetProperty("hasNextPage", out var hn) && hn.GetBoolean())
        {
            Console.ForegroundColor = ConsoleColor.Yellow;
            Console.WriteLine($"[GitHub Connector Warning] Project '{pTitle}' has >100 items. Results may be truncated. Pagination not yet implemented.");
            Console.ResetColor();
        }

        foreach (var item in items.GetProperty("nodes").EnumerateArray())
        {
            if (!item.TryGetProperty("content", out var content) || content.ValueKind == JsonValueKind.Null) continue;
            if (!content.TryGetProperty("number", out var numEl)) continue;

            var numStr = numEl.GetInt32().ToString();
            var title = content.TryGetProperty("title", out var titleEl) ? titleEl.GetString() ?? "" : "";
            var body = content.TryGetProperty("body", out var bodyEl) ? bodyEl.GetString() ?? "" : "";
            var state = content.TryGetProperty("state", out var stateEl) ? (stateEl.GetString() ?? "OPEN").ToLowerInvariant() : "open";
            var nodeId = content.TryGetProperty("id", out var nidEl) ? nidEl.GetString() ?? "" : "";

            var labelsList = new List<string>();
            if (content.TryGetProperty("labels", out var labelsEl) && labelsEl.TryGetProperty("nodes", out var labelNodes))
            {
                foreach (var ln in labelNodes.EnumerateArray())
                {
                    if (ln.TryGetProperty("name", out var lnName))
                    {
                        var lv = lnName.GetString();
                        if (!string.IsNullOrWhiteSpace(lv)) labelsList.Add(lv);
                    }
                }
            }
            // Inject env label
            if (!string.IsNullOrWhiteSpace(_environmentName))
            {
                labelsList.RemoveAll(l => l.StartsWith("env: ", StringComparison.OrdinalIgnoreCase));
                labelsList.Add($"env: {_environmentName}");
            }

            // Parse StepId from Status field value
            var stepId = "";
            if (item.TryGetProperty("fieldValues", out var fVals))
            {
                foreach (var fv in fVals.GetProperty("nodes").EnumerateArray())
                {
                    if (fv.TryGetProperty("field", out var fNode) &&
                        fNode.TryGetProperty("name", out var fName) &&
                        string.Equals(fName.GetString(), "Status", StringComparison.OrdinalIgnoreCase))
                    {
                        if (fv.TryGetProperty("name", out var optName))
                        {
                            stepId = optName.GetString() ?? "";
                        }
                    }
                }
            }

            var record = new IssueRecord
            {
                Id = numStr,
                NodeId = nodeId,
                Title = title,
                Body = body,
                State = state,
                Project = logicalKey ?? "",
                StepId = stepId,
                Labels = labelsList
            };

            // Deduplicate: last-write wins (shouldn't happen in well-configured setups)
            results[numStr] = record;

            // Pre-warm enrichment cache
            _enrichmentCache[numStr] = (record.Project, record.StepId, DateTime.UtcNow);
        }
    }

    return results.Values.ToList();
}
```

### Step 2 — Modify `ListIssuesAsync`

Replace the current implementation with a branching strategy:

```csharp
public async Task<IEnumerable<IssueRecord>> ListIssuesAsync(string? state = null, string[]? labels = null)
{
    // When ProjectTitles are configured, use GraphQL project items as the primary data source
    if (_config.ProjectTitles != null && _config.ProjectTitles.Any())
    {
        try
        {
            var allItems = await FetchProjectItemsAsync();

            // Apply state filter locally
            if (!string.IsNullOrWhiteSpace(state))
                allItems = allItems.Where(i => string.Equals(i.State, state, StringComparison.OrdinalIgnoreCase)).ToList();

            // Apply label filter locally (all requested labels must be present)
            if (labels != null && labels.Any())
                allItems = allItems.Where(i => labels.All(l => i.Labels.Contains(l, StringComparer.OrdinalIgnoreCase))).ToList();

            return allItems;
        }
        catch (Exception ex)
        {
            Console.ForegroundColor = ConsoleColor.Yellow;
            Console.WriteLine($"[GitHub Connector Warning] GraphQL project-scoped list failed: {ex.Message}. Falling back to REST.");
            Console.ResetColor();
            // Fall through to REST fallback
        }
    }

    // Fallback: REST-based listing (no ProjectTitles configured, or GraphQL failed)
    var path = "issues?per_page=30";
    if (!string.IsNullOrWhiteSpace(state)) path += $"&state={Uri.EscapeDataString(state)}";
    if (labels != null && labels.Any()) path += $"&labels={Uri.EscapeDataString(string.Join(",", labels))}";

    using var req = CreateGitHubRequest(HttpMethod.Get, path);
    var json = await SendGitHubRequestAsync(req);
    var ghIssues = JsonSerializer.Deserialize<List<GitHubIssue>>(json, _jsonOptions);
    var records = ghIssues?.Select(i => i.ToRecord(_environmentName)).ToList() ?? new List<IssueRecord>();
    await EnrichIssuesWithProjectFieldsAsync(records);
    return records;
}
```

---

## Behavior Summary

| Scenario | Behavior |
|---|---|
| `ProjectTitles` populated | GraphQL project-scoped fetch; REST never called |
| `ProjectTitles` empty | REST fallback (unchanged) |
| GraphQL fetch fails | Warning emitted; REST fallback used |
| `state` filter | Applied locally after GraphQL fetch |
| `labels` filter | Applied locally (all must match) after GraphQL fetch |
| Enrichment cache | Pre-warmed during `FetchProjectItemsAsync`; `EnrichIssuesWithProjectFieldsAsync` not called separately |
| Pagination (>100 items) | Warning logged; items truncated (known limitation) |

---

## Backward Compatibility

- `IIssueTrackerConnector` interface: **unchanged**
- `GetIssueAsync`, `UpdateIssueAsync`, `CreateIssueAsync`, `SyncProjectV2Async`: **unchanged**
- `EnrichIssuesWithProjectFieldsAsync`: still used by `GetIssueAsync` and `UpdateIssueAsync`
- REST fallback preserved for `ProjectTitles == null || empty`

---

## Out of Scope (Follow-up Issues)

- **Pagination** (`pageInfo`/cursor-based) for projects with >100 items
- Making the `per_page=30` REST cap configurable
- Filtering by `ProjectTitles` key (logical) rather than always querying all configured titles

---

*Resolves: [Issue #204](https://github.com/agsoro/abo/issues/204)*  
*Related: [Issue #81 — Caching](github-api-call-reduction-caching-issue-81) | [Services – Integrations](services-integrations)*
