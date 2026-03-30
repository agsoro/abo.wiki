# CI Configuration Guide

This document describes the CI pipeline configuration needed to support the test categorization system implemented in [#417](https://github.com/agsoro/abo/issues/417).

---

## Table of Contents

- [Test Categories](#test-categories)
- [Current Test Classification](#current-test-classification)
- [Running Tests Locally](#running-tests-locally)
- [CI Pipeline Structure](#ci-pipeline-structure)
- [Required Secrets](#required-secrets)
- [Pipeline Stages](#pipeline-stages)
- [GitHub Actions Workflow](#github-actions-workflow)
- [Workflow Configuration](#workflow-configuration)
- [Environment File Location](#environment-file-location)
- [Environment Configuration](#environment-configuration)
- [Notes](#notes)

## Test Categories

Tests are categorized using xUnit's `Trait` attribute:

- **Unit Tests** (`Category=Unit`) - Fast tests with no external dependencies
- **Integration Tests** (`Category=Integration`) - Tests requiring external services (GitHub, XpectoLive)

## Current Test Classification

The test suite contains the following categorized tests:

**Unit Tests (12 test files):**
- `AgentSupervisorTests.cs`
- `DashboardAgentFeedbackIntegrationTests.cs`
- `DashboardApiEndpointTests.cs`
- `GitHubIssueTrackerConnectorPrefixTests.cs`
- `GitHubWikiConnectorPrefixTests.cs`
- `LlmConsumptionTests.cs`
- `MattermostTypingIndicatorTests.cs`
- `PatchFileToolTests.cs`
- `PatchWikiPageToolTests.cs`
- `ReadFileToolTests.cs`
- `RunPythonAsyncTests.cs`
- `WriteFileToolTests.cs`

**Integration Tests (2 test files):**
- `GitHubIssueTrackerConnectorIntegrationTests.cs`
- `XpectoLiveWikiClientIntegrationTests.cs`

## Running Tests Locally

```bash
# Run all tests
dotnet test Abo.sln

# Run only unit tests (no secrets needed)
dotnet test --filter "Category=Unit"

# Run only integration tests (requires secrets)
dotnet test --filter "Category=Integration"
```

## CI Pipeline Structure

### Required Secrets

Integration tests require the following secrets to be configured in CI:

| Secret Name | Description |
|-------------|-------------|
| `INTEGRATIONS_GITHUB_TOKEN` | GitHub API token for issue tracker integration |
| `INTEGRATIONS_XPECTOLIVE_APIKEY` | XpectoLive API key for wiki integration |
| `DATA_ENVIRONMENTS_JSON` | Base64-encoded environment configuration file |

### Pipeline Stages

```
stages:
  - unit-tests       # dotnet test --filter "Category=Unit" (no secrets needed)
  - integration-tests # dotnet test --filter "Category=Integration" (with secrets)
```

## GitHub Actions Workflow

The CI workflow is defined in `.github/workflows/tests.yml`. Key points:

1. **Unit Tests Job**: Runs on every push/PR without any secrets
2. **Integration Tests Job**: 
   - Depends on unit tests passing first
   - Requires secrets to be configured
   - Won't run on PRs from forks (GitHub Actions security limitation)

## Workflow Configuration

```yaml
name: Tests

on:
  push:
    branches: [main, release-*]
  pull_request:
    branches: [main]

env:
  DOTNET_VERSION: '9.0.x'

jobs:
  unit-tests:
    name: Unit Tests
    runs-on: ubuntu-latest
    
    steps:
      - uses: actions/checkout@v4
      
      - name: Setup .NET
        uses: actions/setup-dotnet@v4
        with:
          dotnet-version: ${{ env.DOTNET_VERSION }}
      
      - name: Restore dependencies
        run: dotnet restore Abo.sln
      
      - name: Build
        run: dotnet build Abo.sln --configuration Release --no-restore
      
      - name: Run Unit Tests
        run: dotnet test --filter "Category=Unit" --configuration Release --no-build --verbosity normal

  integration-tests:
    name: Integration Tests
    runs-on: ubuntu-latest
    needs: unit-tests  # Only run if unit tests pass
    
    steps:
      - uses: actions/checkout@v4
      
      - name: Setup .NET
        uses: actions/setup-dotnet@v4
        with:
          dotnet-version: ${{ env.DOTNET_VERSION }}
      
      - name: Restore dependencies
        run: dotnet restore Abo.sln
      
      - name: Build
        run: dotnet build Abo.sln --configuration Release --no-build
      
      - name: Configure Environment
        run: |
          mkdir -p Abo.Pm/Data
          echo "${{ secrets.DATA_ENVIRONMENTS_JSON }}" | base64 -d > Abo.Pm/Data/environments.json
      
      - name: Run Integration Tests
        env:
          Integrations__GitHub__Token: ${{ secrets.INTEGRATIONS_GITHUB_TOKEN }}
          Integrations__XpectoLive__ApiKey: ${{ secrets.INTEGRATIONS_XPECTOLIVE_APIKEY }}
        run: dotnet test --filter "Category=Integration" --configuration Release --no-build --verbosity normal
```

## Environment File Location

**Important:** The `environments.json` file must be placed at `Abo.Pm/Data/environments.json` (not at the repository root `Data/environments.json`).

The workflow creates the directory and places the file:
```bash
mkdir -p Abo.Pm/Data
echo "${{ secrets.DATA_ENVIRONMENTS_JSON }}" | base64 -d > Abo.Pm/Data/environments.json
```

This is because the integration tests use the path:
```csharp
Path.Combine(AppContext.BaseDirectory, @"..\..\..\..\Abo.Pm"), "Data", "environments.json")
```

From the test binary location (`Abo.Tests/bin/Release/net9.0/`), this resolves to `<repo_root>/Abo.Pm/Data/environments.json`.

## Environment Configuration

The `Data/environments.json` file should be configured with appropriate test environment settings. See [Configuration – Environments](./5-Configuration/configuration-environments) for details.

## Notes

- Unit tests should **always pass** without requiring any external configuration
- Integration tests are skipped in PRs from forks (GitHub Actions limitation)
- The integration tests stage depends on the unit tests stage passing first
- **Note**: Pushes of workflow files via Personal Access Token require the `workflow` scope

---

*See also: [Testing Overview](./1-Getting-Started/testing-overview) | [Contributing](./contributing)*

---

| Property | Value |
|---|---|
| Last Updated | 2025-01-27 |
| Audience | Developers |
| Maintained By | DevOps Team |