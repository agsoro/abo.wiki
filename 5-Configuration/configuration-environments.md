# Configuration – Environments & Wiki Types

Environments map physical directories to specific issue trackers and wikis. This tells the `SpecialistAgent` where to read/write files, which issue tracker to use, and how to connect to the wiki.

---

## Table of Contents

- [environments.json](#environmentsjson)
- [Technology Field](#technology-field)
- [Issue Tracker Types](#issue-tracker-types)
- [Wiki Types](#wiki-types)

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

> **POSIX paths (Linux/macOS):** On Linux/macOS, `Dir` must use POSIX absolute paths. No drive letters, no backslashes.

### Fields

| Field | Required | Description |
|---|---|---|
| `Name` | ✅ | Environment identifier (referenced by issue labels like `env: abo`) |
| `Type` | ✅ | Environment type (currently `local`) |
| `Os` | ✅ | Operating system hint (`win`, `linux`, `mac`) |
| `Technology` | ✅ | Technology stack: `dotnet`, `python`, `node`, or `mixed` |
| `Dir` | ✅ | Absolute path to the repository root |
| `IssueTracker` | ✅ | Issue tracker configuration |
| `Wiki` | optional | Wiki configuration |

---

## Technology Field

The `Technology` field tells the `SpecialistAgent` which runtime tools to make available.

| Value | Description | Tools mounted |
|---|---|---|
| `dotnet` | .NET projects only | `dotnet` |
| `python` | Python projects only | `python`, `shell` |
| `node` | Node.js projects only | `shell` |
| `mixed` | Multi-technology projects | `dotnet`, `python`, `shell` |

> Non-runtime tools (`git`, `read_file`, `write_file`, `list_dir`, `mkdir`, `search_regex`, `http_get`, issue tracker and wiki tools) are always available regardless of `Technology`.

---

## Issue Tracker Types

| `IssueTracker.Type` | Connector | Description |
|---|---|---|
| `github` | `GitHubIssueTrackerConnector` | Full GitHub API integration (REST + GraphQL for project boards) |
| `filesystem` | `FileSystemIssueTrackerConnector` | Local filesystem-based issue tracking |

---

## Wiki Types

| `Wiki.Type` | Connector | `RootPath` Meaning |
|---|---|---|
| `filesystem` | `FileSystemWikiConnector` | Relative subpath appended to `Dir` |
| `github` | `GitHubWikiConnector` | `owner/repo` — wiki maintained at `.github-wiki/` |
| `xpectolive` | `XpectoLiveWikiConnector` | XpectoLive Space ID |

---

*See also: [Architecture – Runtime Data](../2-Architecture/architecture-runtime-data) | [Secrets Configuration](./configuration-secrets)*

---

| Property | Value |
|---|---|
| Last Updated | 2025-01-27 |
| Audience | Developers |
| Maintained By | Architecture Team |
