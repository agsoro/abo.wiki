# CI Configuration Guide

This document describes the CI pipeline configuration needed to support the test categorization system.

## Test Categories

Tests are categorized using xUnit's `Trait` attribute:

- **Unit Tests** (`Category=Unit`) - Fast tests with no external dependencies
- **Integration Tests** (`Category=Integration`) - Tests requiring external services (GitHub, XpectoLive)

### Running Tests Locally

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

### Recommended GitHub Actions Workflow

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
        run: dotnet build Abo.sln --configuration Release --no-restore
      
      - name: Configure Environment
        run: |
          echo "${{ secrets.DATA_ENVIRONMENTS_JSON }}" | base64 -d > Data/environments.json
      
      - name: Run Integration Tests
        env:
          Integrations:GitHub:Token: ${{ secrets.INTEGRATIONS_GITHUB_TOKEN }}
          Integrations:XpectoLive:ApiKey: ${{ secrets.INTEGRATIONS_XPECTOLIVE_APIKEY }}
        run: dotnet test --filter "Category=Integration" --configuration Release --no-build --verbosity normal
```

## Environment Configuration

The `Data/environments.json` file should be configured with appropriate test environment settings. See [Configuration – Environments](https://github.com/agsoro/abo/wiki/configuration-environments) for details.

## Notes

- Unit tests should **always pass** without requiring any external configuration
- Integration tests are skipped in PRs from forks (GitHub Actions limitation)
- The integration tests stage depends on the unit tests stage passing first
