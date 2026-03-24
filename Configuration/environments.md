# Configuration – Environments & Wiki Types

Environments map physical directories to specific issue trackers and wikis. This tells the `SpecialistAgent` where to read/write files, which issue tracker to use, and how to connect to the wiki.

---

## `environments.json`

Located at `Data/Environments/environments.json` (relative to the `Abo.Pm` working directory at runtime).

### Example Configuration

```json
[
  {
    "Name": "abo",
    "Type": "local",
    "Os": "win",
    "Dir": "C:\\src\\agsoro\\abo",
    "IssueTracker": {
      "Type": "github",
      "Owner": "agsoro",
      "Repository": "abo",
      "ProjectTitles": {
        "planned": "planned",
        "requested": "requested",
        "release-current": "release 1.1",
        "release-next": "release 1.2"
      }
    },
    "Wiki": {
      "Type": "github",
      "RootPath": "agsoro/abo"
    }
  }
]
```

### Fields

| Field | Description |
|---|---|
| `Name` | Environment identifier (referenced by issue labels like `env: abo`) |
| `Type` | Environment type (currently `local`) |
| `Os` | Operating system hint (`win`, `linux`, `mac`) |
| `Dir` | Absolute path to the repository root on the local filesystem |
| `IssueTracker` | Issue tracker configuration (see below) |
| `Wiki` | Wiki configuration (see below) |

---

## Issue Tracker Types

| `IssueTracker.Type` | Connector | Description |
|---|---|---|
| `github` | `GitHubIssueTrackerConnector` | Full GitHub API integration (REST + GraphQL for project boards) |
| `filesystem` | `FileSystemIssueTrackerConnector` | Local filesystem-based issue tracking |

### GitHub Issue Tracker Fields

| Field | Description |
|---|---|
| `Owner` | GitHub organization or username |
| `Repository` | GitHub repository name |
| `ProjectTitles` | Maps logical project keys (used in labels) to GitHub Project board titles. Required for the `GitHubIssueTrackerConnector` to resolve and update project assignments via the GitHub GraphQL API. |

---

## Wiki Types

| `Wiki.Type` | Connector | `RootPath` Meaning |
|---|---|---|
| `filesystem` | `FileSystemWikiConnector` | Relative subpath appended to `Dir` (e.g., `\Docs`) |
| `github` | `GitHubWikiConnector` | `owner/repo` (e.g., `agsoro/abo`) — wiki clone maintained at `.github-wiki/` |
| `xpectolive` | `XpectoLiveWikiConnector` | XpectoLive Space ID |

### GitHub Wiki Connector Details

- The GitHub wiki is maintained as a local git clone at `.github-wiki/` in the repository root.
- All wiki page create/update/move operations commit and push to the GitHub wiki remote automatically.
- GitHub wiki does **not** natively support subdirectories in page navigation — all `.md` files must live at the root or use filesystem subdirectories with prefix-based naming conventions.

### FileSystem Wiki Connector Details

- Reads and writes `.md` files under `{Dir}/{Wiki.RootPath}`.
- No git operations — direct filesystem access.

### XpectoLive Wiki Connector Details

- Delegates to `XpectoLiveWikiClient` for all operations.
- `RootPath` is the Space ID in the XpectoLive wiki.
- Supports page creation, update, move, and collaborative editing rooms.

---

*See also: [Architecture – Runtime Data](../Architecture/runtime-data.md) | [Architecture – Connectors](../Architecture/connectors.md) | [Secrets Configuration](secrets.md)*
