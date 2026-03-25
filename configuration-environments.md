# Configuration – Environments & Wiki Types

Environments map physical directories to specific issue trackers and wikis. This tells the `SpecialistAgent` where to read/write files, which issue tracker to use, and how to connect to the wiki.

---

## `environments.json`

Located at `Data/Environments/environments.json` (relative to the `Abo.Pm` working directory at runtime).

### Example Configuration

#### Windows

```json
[
  {
    "Name": "abo",
    "Type": "local",
    "Os": "win",
    "Technology": "dotnet",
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

#### Linux

```json
[
  {
    "Name": "abo",
    "Type": "local",
    "Os": "linux",
    "Technology": "python",
    "Dir": "/home/user/repos/abo",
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

> **POSIX paths (Linux/macOS):** On Linux/macOS, `Dir` must use POSIX absolute paths (e.g., `/home/user/repos/abo`). No drive letters, no backslashes.

### Fields

| Field | Required | Description |
|---|---|---|
| `Name` | ✅ | Environment identifier (referenced by issue labels like `env: abo`) |
| `Type` | ✅ | Environment type (currently `local`) |
| `Os` | ✅ | Operating system hint (`win`, `linux`, `mac`) |
| `Technology` | ✅ | Technology stack of the environment's projects. Controls which runtime tools agents can use. See below. |
| `Dir` | ✅ | Absolute path to the repository root on the local filesystem |
| `IssueTracker` | ✅ | Issue tracker configuration (see below) |
| `Wiki` | optional | Wiki configuration (see below) |

---

## Technology Field

The `Technology` field is **mandatory**. It tells the `SpecialistAgent` which runtime tools to make available, reducing LLM noise by only presenting relevant tools.

| Value | Description | Tools mounted |
|---|---|---|
| `dotnet` | .NET projects only | `dotnet` |
| `python` | Python projects only | `python`, `shell` |
| `node` | Node.js projects only | `shell` |
| `mixed` | Multi-technology projects | `dotnet`, `python`, `shell` |

> Non-runtime tools (`git`, `read_file`, `write_file`, `list_dir`, `mkdir`, `search_regex`, `http_get`, issue tracker and wiki tools) are always available regardless of `Technology`.

**Startup enforcement:** `EnvironmentValidationService` validates the `Technology` field at startup. A missing or invalid value logs an error and is reported to the CEO in the startup greeting.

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

*See also: [Architecture – Runtime Data](architecture-runtime-data) | [Architecture – Connectors](architecture-connectors) | [Secrets Configuration](configuration-secrets)*
