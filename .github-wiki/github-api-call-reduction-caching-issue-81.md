# GitHub API Call Reduction — Caching Strategy (Issue #81)

## Problem

GitHub enforces rate limits on both REST and GraphQL APIs. The current `GitHubIssueTrackerConnector` makes redundant and expensive API calls on every agent invocation:

| Operation | REST calls | GraphQL calls |
|---|---|---|
| `ListIssuesAsync` | 1 | 1–2 (EnsureProjectsCached + EnrichIssues) |
| `GetIssueAsync` | 1–2 | 1–2 (EnsureProjectsCached + EnrichIssues) |
| `UpdateIssueAsync` | 1–2 | 2–5 (EnsureProjectsCached + EnrichIssues + SyncProjectV2: node query + optionally add/update mutations) |
| `CreateIssueAsync` | 1 | 2–4 |

**Critical hotspot:** `EnrichIssuesWithProjectFieldsAsync` is the most expensive call — it fetches **all** project board items (up to 100 per project) via GraphQL on **every** `ListIssues`, `GetIssue`, and `UpdateIssue` call, even though the same data is rarely changing between calls within a short window.

---

## Solution Design

### 1. Enrichment Result Cache (Primary Fix)

Add a **static, in-process, TTL-based cache** for the result of `EnrichIssuesWithProjectFieldsAsync`. Cache the `(Project, StepId)` tuple keyed by issue number.

**Cache structure:**

```csharp
// Key: issue number (string), Value: (Project, StepId, CachedAt)
private static readonly Dictionary<string, (string Project, string StepId, DateTime CachedAt)> _enrichmentCache
    = new(StringComparer.OrdinalIgnoreCase);

private static readonly TimeSpan EnrichmentCacheTtl = TimeSpan.FromSeconds(60);
```

**Cache usage in `EnrichIssuesWithProjectFieldsAsync`:**

1. Before issuing the GraphQL call, check if **all** requested issues already have a fresh cache entry (within TTL).
2. If all are cached → skip the GraphQL call entirely, apply cached values directly to the records.
3. If any issue is missing or stale → do the full GraphQL call, then update **all** returned entries in the cache.

**Cache invalidation in mutation operations:**

- `UpdateIssueAsync` → after `SyncProjectV2Async` completes, remove the affected issue's cache entry (force re-fetch next time).
- `CreateIssueAsync` → no existing entry to invalidate (new issue); optionally pre-warm the cache entry after sync.

### 2. Eliminate Duplicate Enrichment in `UpdateIssueAsync`

Currently `UpdateIssueAsync`:
1. Calls `GetIssueAsync(issueId)` to read existing labels (which itself calls `EnrichIssuesWithProjectFieldsAsync`)
2. Then calls `EnrichIssuesWithProjectFieldsAsync` again after the REST PATCH

With caching in place, the second call will be served from cache (fast). The first call (via `GetIssueAsync`) should also benefit from cache. **No structural refactoring needed here** — caching alone resolves the duplicate work.

### 3. Org/User Fallback Unification (Minor Improvement)

Both `EnsureProjectsCachedAsync` and `EnrichIssuesWithProjectFieldsAsync` independently perform the org → user fallback. Extract a private helper:

```csharp
private async Task<JsonElement?> QueryOrgOrUserAsync(string query, object variables)
```

This helper tries the `organization` query first, then falls back to `user`, and returns the resolved entity element (or null).

### 4. Cache Invalidation on `DeleteIssueAsync`

Remove the cache entry for a deleted issue after successful deletion.

---

## Implementation Plan (for Developer)

### File to modify: `Abo.Core/Integrations/GitHub/GitHubIssueTrackerConnector.cs`

#### Step 1 — Add static cache fields (alongside existing `_projectNodeIds` / `_projectStatuses`)

```csharp
private static readonly Dictionary<string, (string Project, string StepId, DateTime CachedAt)> _enrichmentCache
    = new(StringComparer.OrdinalIgnoreCase);
private static readonly TimeSpan _enrichmentCacheTtl = TimeSpan.FromSeconds(60);
```

#### Step 2 — Modify `EnrichIssuesWithProjectFieldsAsync`

Add a short-circuit at the top of the method:

```csharp
// Check if all issues have a fresh cache entry
var now = DateTime.UtcNow;
var allCached = issues.All(i =>
    _enrichmentCache.TryGetValue(i.Id, out var entry) &&
    (now - entry.CachedAt) < _enrichmentCacheTtl);

if (allCached)
{
    foreach (var issue in issues)
    {
        var cached = _enrichmentCache[issue.Id];
        if (string.IsNullOrEmpty(issue.Project))  issue.Project = cached.Project;
        if (string.IsNullOrEmpty(issue.StepId))   issue.StepId  = cached.StepId;
    }
    return;
}
```

After the GraphQL response is processed and issues are enriched, update the cache:

```csharp
foreach (var issue in issues)
{
    _enrichmentCache[issue.Id] = (issue.Project, issue.StepId, DateTime.UtcNow);
}
```

#### Step 3 — Invalidate cache in mutations

In `UpdateIssueAsync`, after `SyncProjectV2Async`:
```csharp
_enrichmentCache.Remove(issueId);
```

In `CreateIssueAsync`, after `SyncProjectV2Async`:
```csharp
_enrichmentCache.Remove(record.Id);   // Ensure fresh fetch next time
```

In `DeleteIssueAsync`, after success:
```csharp
_enrichmentCache.Remove(issueId);
```

#### Step 4 — Extract `QueryOrgOrUserAsync` helper (optional, low-priority)

Refactor the org/user fallback pattern used in both `EnsureProjectsCachedAsync` and `EnrichIssuesWithProjectFieldsAsync` into a shared helper to reduce duplication and avoid subtle divergence.

```csharp
private async Task<JsonElement?> QueryOrgOrUserAsync(string orgQuery, object variables)
{
    // Try org first
    var json = await SendGraphQLRequestAsync(new { query = orgQuery, variables });
    using var doc = JsonDocument.Parse(json);
    if (doc.RootElement.TryGetProperty("data", out var data))
    {
        if (data.TryGetProperty("organization", out var org) && org.ValueKind != JsonValueKind.Null)
            return org.Clone();
        if (data.TryGetProperty("user", out var user) && user.ValueKind != JsonValueKind.Null)
            return user.Clone();
    }
    // Fallback: replace organization with user in query text
    var userQuery = orgQuery.Replace("organization(login: $owner)", "user(login: $owner)");
    var userJson = await SendGraphQLRequestAsync(new { query = userQuery, variables });
    using var userDoc = JsonDocument.Parse(userJson);
    if (userDoc.RootElement.TryGetProperty("data", out var uData))
    {
        if (uData.TryGetProperty("user", out var usr) && usr.ValueKind != JsonValueKind.Null)
            return usr.Clone();
        if (uData.TryGetProperty("organization", out var uOrg) && uOrg.ValueKind != JsonValueKind.Null)
            return uOrg.Clone();
    }
    return null;
}
```

---

## Expected Impact

| Scenario | Before | After |
|---|---|---|
| Same issue fetched twice within 60 sec | 2 GraphQL calls | 1 GraphQL call (second from cache) |
| `ListIssues` then `GetIssue` for same issue (within 60 sec) | 2 full GraphQL scans | 1 GraphQL scan |
| Cronjob loop iterating 10 issues | 10+ GraphQL scans | 1 GraphQL scan (all cached after list) |
| `UpdateIssue` with existing labels re-read | 2 enrichment calls | 0–1 enrichment calls (cached) |

**The cronjob scenario (issue #88) is particularly important:** A 10-minute cronjob looping over active issues would previously trigger O(N) full project scans per iteration. With the cache, the first `ListIssues` warms the cache for all issues; subsequent `GetIssue` and `UpdateIssue` calls in the same loop serve from cache.

---

## No Interface Changes Required

All changes are internal to `GitHubIssueTrackerConnector.cs`. No interface changes, no new files, no config changes needed for the basic implementation.

---

## TTL Configuration (Future Consideration)

The 60-second TTL is hardcoded as a `static readonly`. If needed in the future, this could be made configurable via `IssueTrackerConfig` (add `int EnrichmentCacheTtlSeconds { get; set; } = 60`), but this is **not required** for the initial implementation.

---

## Thread Safety Note

The static dictionaries (`_projectNodeIds`, `_projectStatuses`, `_enrichmentCache`) are shared across all instances. The existing code already uses non-thread-safe static dictionaries (`_projectNodeIds`, `_projectStatuses`) — no regression is introduced by adding `_enrichmentCache` with the same pattern. If thread-safety becomes a concern in a future multi-threaded context, these should be migrated to `ConcurrentDictionary`.
