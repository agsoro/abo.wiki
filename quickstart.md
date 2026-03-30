# Quickstart

Get up and running with **ABO (Agsoro Bot Orchestrator)** in under 10 minutes. This guide walks you through the essential setup steps to start automating your issue management workflows.

---

## Table of Contents

- [Prerequisites](#prerequisites)
- [Step 1: Installation](#step-1-installation)
- [Step 2: Configuration](#step-2-configuration)
- [Step 3: First Run](#step-3-first-run)
- [Step 4: Basic Operations](#step-4-basic-operations)
- [Step 5: Verify Setup](#step-5-verify-setup)
- [Troubleshooting](#troubleshooting)
- [Next Steps](#next-steps)
- [What's New in v1.2](#whats-new-in-v12)

## Prerequisites

Before you begin, ensure you have the following:

| Requirement | Version | Notes |
|-------------|---------|-------|
| [.NET SDK](https://dotnet.microsoft.com/download) | `.NET 9+` | Required to run the application |
| Git | Latest | To clone the repository |
| Text editor | Any | VS Code recommended |
| ✓ Linux environment | Ubuntu/Debian | For production deployments |

> 🔧 **Tip:** Run `dotnet --version` in your terminal to verify .NET is installed.

---

## Step 1: Installation

### Clone the Repository

```bash
git clone https://github.com/agsoro/abo.git
cd abo
```

### Build the Solution

```bash
dotnet build Abo.sln
```

> ⚠️ **Note:** Ensure all dependencies restore successfully before proceeding.

### Verify Build

```bash
dotnet test Abo.sln
```

Expected output: `Build succeeded.` and tests pass with `✓` indicators.

---

## Step 2: Configuration

### Create the Data Directory

ABO requires a `Data` folder at runtime for configuration and state:

```bash
mkdir -p Abo.Pm/Data
mkdir -p Abo.Pm/Data/Environments
```

### Configure Environment Settings

Create `environments.json` in the `Data/Environments` folder:

```json
[
  {
    "Name": "abo",
    "Type": "local",
    "Os": "linux",
    "Technology": "dotnet",
    "Dir": "/path/to/your/abo",
    "IssueTracker": {
      "Type": "github",
      "Owner": "your-org",
      "Repository": "your-repo",
      "ProjectTitles": {
        "planned": "planned",
        "requested": "requested",
        "release-current": "release-current",
        "release-next": "release-next"
      }
    },
    "Wiki": {
      "Type": "github",
      "RootPath": "owner/repo"
    }
  }
]
```

### Configure Secrets

For sensitive configuration, use either:

**Option A: Environment Variables** (Production)
```bash
export Integrations__GitHub__Token="your-github-token"
export Integrations__Mattermost__BotToken="your-bot-token"
```

**Option B: .NET User Secrets** (Development only)
```bash
dotnet user-secrets set "Integrations:GitHub:Token" "your-github-token" --project Abo.Pm
dotnet user-secrets set "Integrations:Mattermost:BotToken" "your-bot-token" --project Abo.Pm
```

> 🔧 **Tip:** See [Secrets Configuration](./5-Configuration/configuration-secrets) for detailed secret management options.

---

## Step 3: First Run

### Start the Application

```bash
dotnet run --project Abo.Pm
```

### Expected Output

```
ABO - Agsoro Bot Orchestrator
Starting application...
Environment: Development
Wiki connected: ✓
Issue Tracker connected: ✓
Agent Supervisor initialized: ✓

Application started successfully on http://localhost:5000
```

> ⚠️ **Note:** The actual port may vary. Check your `appsettings.json` for the `Urls` configuration.

### Access the Web UI

Open your browser and navigate to:
```
http://localhost:5000
```

---

## Step 4: Basic Operations

### Common Commands

| Operation | Command | Description |
|-----------|---------|-------------|
| Start | `dotnet run --project Abo.Pm` | Launch the application |
| Stop | `Ctrl+C` | Gracefully shutdown |
| Build | `dotnet build Abo.sln` | Compile all projects |
| Test | `dotnet test Abo.sln` | Run test suite |
| Clean | `dotnet clean Abo.sln` | Remove build artifacts |

### Issue Management

- Create issues via the Web UI or Mattermost integration
- Assign issues to agents using `@abo` commands in Mattermost
- Monitor agent progress through the dashboard

---

## Step 5: Verify Setup

### Health Check

```bash
curl http://localhost:5000/api/health
```

Expected response:
```json
{
  "status": "healthy",
  "environment": "Development",
  "timestamp": "2025-01-20T10:30:00Z"
}
```

### Test Agent Connection

1. Open the Web UI
2. Navigate to **Agents** → **Status**
3. Verify both `ManagerAgent` and `SpecialistAgent` show **Active** status

### Verify Wiki Connection

```bash
curl http://localhost:5000/api/wiki/status
```

Expected: `200 OK` with wiki connectivity confirmed.

---

## Troubleshooting

| Issue | Solution |
|-------|----------|
| Build fails | Ensure .NET 9+ is installed: `dotnet --version` |
| Wiki connection fails | Verify `environments.json` settings and API tokens |
| Tests failing | Run `dotnet restore` before `dotnet build` |
| Port already in use | Change port in `appsettings.json` or stop conflicting service |

> 🔧 **Tip:** For detailed troubleshooting, see [Troubleshooting](./8-Troubleshooting/Home).

---

## Next Steps

Now that ABO is running, explore these resources:

- 📖 **[Linux Setup Guide](./1-Getting-Started/setup-linux)** — Full production setup instructions for Ubuntu/Debian
- 🏗️ **[Architecture Overview](./2-Architecture/architecture-overview)** — Understand the agent system and data flow
- 🔧 **[Configuration Guide](./5-Configuration/configuration-appsettings)** — Advanced configuration options
- 🤖 **[Agent System](./3-Agents/agents-overview)** — Learn about ManagerAgent and SpecialistAgent
- 💬 **[Mattermost Integration](./6-Services/services-integrations)** — Connect to your team chat
- 📋 **[Usage Guide](./usage-guide)** — Common workflows and operations

---

## What's New in v1.2

This release includes:
- Expanded troubleshooting documentation
- Improved error messages with actionable guidance
- Enhanced wiki navigation structure
- Integration test coverage improvements

*Need help? Open an issue on [GitHub](https://github.com/agsoro/abo/issues) or contact the maintainers.*

---

*See also: [Linux Setup Guide](./1-Getting-Started/setup-linux) | [Configuration Guide](./5-Configuration/configuration-appsettings)*

---

| Property | Value |
|---|---|
| Last Updated | 2025-01-27 |
| Audience | End Users |
| Maintained By | Documentation Team |