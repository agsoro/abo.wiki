# Contributing to ABO

Thank you for your interest in contributing to the ABO (Agsoro Bot Orchestrator) project! This document provides guidelines and instructions for developers who want to contribute to the project.

---

## Table of Contents

- [Introduction](#introduction)
- [Development Environment Setup](#development-environment-setup)
- [Coding Standards](#coding-standards)
- [Branch Naming Conventions](#branch-naming-conventions)
- [PR Submission Process](#pr-submission-process)
- [Code Review Guidelines](#code-review-guidelines)
- [Testing Requirements](#testing-requirements)
- [Documentation Guidelines](#documentation-guidelines)
- [Related Documentation](#related-documentation)
- [Getting Help](#getting-help)

## Introduction

Welcome to the ABO contributor community! Your contributions are essential to making this lightweight, privacy-first AI orchestration platform better for everyone. Whether you're fixing bugs, adding new features, improving documentation, or suggesting ideas, every contribution helps grow and improve the project.

ABO uses a multi-agent architecture where a Supervisor routes requests to specialized agents that perform work via local tool calls. We value code quality, testability, and maintainability in all contributions.

---

## Development Environment Setup

### Prerequisites

Before you begin, ensure you have the following installed on your development machine:

| Tool | Version | Purpose |
|------|---------|---------|
| .NET SDK | 9.0 or later | Build and run the application |
| Git | Latest stable | Version control |
| IDE | VS Code, Rider, or Visual Studio | Code editing |

### Setup Steps

Follow these steps to set up your local development environment:

1. **Fork the repository**
   
   Navigate to the [ABO repository](https://github.com/agsoro/abo) and click the "Fork" button to create your own copy.

2. **Clone your fork**
   ```bash
   git clone https://github.com/<your-username>/abo.git
   ```

3. **Add upstream remote**
   ```bash
   cd abo
   git remote add upstream https://github.com/agsoro/abo.git
   ```

4. **Install dependencies**
   ```bash
   dotnet restore Abo.sln
   ```

5. **Build the solution**
   ```bash
   dotnet build Abo.sln
   ```

6. **Run tests to verify setup**
   ```bash
   dotnet test Abo.sln
   ```

> **Note:** For detailed environment configuration, see the [Architecture Overview](./2-Architecture/architecture-overview).

---

## Coding Standards

Following consistent coding standards ensures code quality and maintainability across the project.

### C# Naming Conventions

| Element | Convention | Example |
|---------|------------|---------|
| Public types/methods | PascalCase | `GetIssueById()` |
| Private fields | camelCase | `_issueTracker` |
| Constants | PascalCase | `MaxRetryCount` |
| Parameters | camelCase | `issueId` |

### XML Documentation

All public APIs must include XML documentation comments:

```csharp
/// <summary>
/// Retrieves an issue by its unique identifier.
/// </summary>
/// <param name="issueId">The unique identifier of the issue.</param>
/// <returns>The issue if found; otherwise, null.</returns>
public Issue? GetIssueById(string issueId)
{
    // Implementation
}
```

### Nullable Reference Types

Enable nullable reference types for improved null safety:

```csharp
public string? GetIssueTitle(string issueId)
{
    // Return null if not found
}
```

### Async/Await Patterns

Use async/await for asynchronous operations:

```csharp
public async Task<Issue> CreateIssueAsync(CreateIssueRequest request)
{
    var issue = await _issueRepository.CreateAsync(request);
    return issue;
}
```

---

## Branch Naming Conventions

Use descriptive branch names following this pattern: `<type>/<issue>-short-description`

| Type | Pattern | Example |
|------|---------|---------|
| Feature | `feature/<issue>-short-description` | `feature/123-add-new-tool` |
| Bug Fix | `bugfix/<issue>-short-description` | `bugfix/456-fix-auth-issue` |
| Hotfix | `hotfix/<issue>-short-description` | `hotfix/789-critical-security` |
| Documentation | `docs/<issue>-short-description` | `docs/101-update-readme` |

### Creating a Feature Branch

```bash
git checkout main
git pull upstream main
git checkout -b feature/123-add-new-tool
```

---

## PR Submission Process

Follow these steps to submit a pull request:

1. **Create a branch** from `main` following the branch naming conventions above.

2. **Make atomic commits** — each commit should represent a single logical change:
   ```bash
   git add <changed-files>
   git commit -m "Add new issue tracker connector"
   ```

3. **Ensure all tests pass** before submitting:
   ```bash
   dotnet test Abo.sln
   ```

4. **Update documentation** if your changes affect how users interact with the project.

5. **Submit the PR** with a clear description:
   - Summary of changes
   - Related issue number
   - Testing performed

6. **Address review feedback** promptly and push updates to your branch.

---

## Code Review Guidelines

When reviewing or submitting code for review, ensure the following:

- ✅ Code follows ABO patterns and conventions
- ✅ Tests are included and passing
- ✅ Documentation is updated if applicable
- ✅ No breaking changes without prior discussion
- ✅ Security considerations are addressed

### Review Checklist

Before marking a PR as ready for review:

1. Run `dotnet build` and `dotnet test` locally
2. Verify code follows naming conventions
3. Check that all public APIs have XML documentation
4. Ensure new functionality has appropriate tests

---

## Testing Requirements

Quality testing is essential for maintaining a stable codebase.

### Types of Tests

| Test Type | Purpose | Location |
|-----------|---------|----------|
| Unit Tests | Test individual components in isolation | `Abo.Tests/Unit/` |
| Integration Tests | Test component interactions | `Abo.Tests/Integration/` |

### Running Tests

Run all tests before submitting a PR:

```bash
dotnet test Abo.sln
```

Run specific test projects:

```bash
dotnet test Abo.Tests/Abo.Tests.csproj
```

> **Note:** For detailed testing information, see [Testing Overview](./1-Getting-Started/testing-overview).

### Directory Structure

To understand the project layout better, see [Directory Structure](./2-Architecture/architecture-directory-structure).

---

## Documentation Guidelines

### Wiki Documentation

When updating the wiki:

1. **Follow the structure** — Place pages in appropriate directories (1-Getting-Started, 2-Architecture, etc.)
2. **Use consistent formatting** — Include table of contents, headers, and metadata tables
3. **Target your audience** — Clearly indicate if content is for guests, end users, or developers
4. **Link related pages** — Use cross-references to help readers navigate

### Code Comments

- Use XML documentation for public APIs
- Add inline comments for complex logic
- Update comments when modifying code

---

## Related Documentation

- [Architecture Overview](./2-Architecture/architecture-overview) — Agent loop, connectors, runtime data, web API
- [Directory Structure](./2-Architecture/architecture-directory-structure) — Project structure and organization
- [Testing Overview](./1-Getting-Started/testing-overview) — Testing strategies and tools
- [Changelog](./changelog) — Release history and notable changes

---

## Getting Help

If you have questions or need assistance:

- Open an issue on GitHub
- Check existing issues and discussions
- Review the [GitHub Wiki](https://github.com/agsoro/abo/wiki)

---

**Last Updated:** January 2025  
**Audience:** Developers  
**Maintained By:** ABO Contributors

---

*See also: [Architecture Overview](./2-Architecture/architecture-overview) | [Testing Overview](./1-Getting-Started/testing-overview)*

---

| Property | Value |
|---|---|
| Last Updated | 2025-01-27 |
| Audience | Developers |
| Maintained By | ABO Contributors |