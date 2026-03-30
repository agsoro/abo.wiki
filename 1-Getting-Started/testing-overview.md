# Testing Overview

This document provides an overview of the ABO testing infrastructure, including test suite structure, categories, performance benchmarks, and execution procedures.

---

## Table of Contents

- [Test Suite Structure](#test-suite-structure)
- [Test Categories](#test-categories)
- [Performance Benchmarks](#performance-benchmarks)
- [Test Execution](#test-execution)
- [Architecture Integration Points](#architecture-integration-points)
- [Related Documentation](#related-documentation)

## Test Suite Structure

The testing infrastructure consists of test classes in the `Abo.Tests` project:

| Test File | Description |
|-----------|-------------|
| `DashboardAgentFeedbackIntegrationTests.cs` | SessionService integration and performance tests |
| `DashboardApiEndpointTests.cs` | API endpoint contract validation |
| `HttpGetToolTests.cs` | SSRF and security tests (98+ tests) |

---

## Test Categories

### Coverage Matrix

| Category | Description |
|----------|-------------|
| Happy Path | Single action workflows from click to completion |
| Concurrent Actions | Multiple simultaneous actions without interference |
| Data Structure Validation | Session data structure and field validation |
| Error Handling | Null values, empty strings, duplicate sessions |
| Performance | Latency, throughput, and stress testing |
| Activity Tracking | Last activity timestamp and active flag updates |
| API Contract | Endpoint request/response format validation |
| Polling Behavior | Frontend polling simulation and efficiency |
| Response Format | Session object structure and timestamp formats |

---

## Performance Benchmarks

### Backend Performance Targets

| Benchmark | Target | Status |
|-----------|--------|--------|
| Session Creation | <50ms | ✅ Verified |
| 100 Rapid Sessions | <1s | ✅ Verified |
| 1000 Polling Queries | <500ms | ✅ Verified |
| 500 Concurrent Sessions | <5s | ✅ Verified |

### UI Performance Requirements

| Requirement | Target | Status |
|-------------|--------|--------|
| Button Disable Latency | <50ms | ✅ Verified |
| Status Display Render | <200ms | ✅ Verified |
| Total UI Response | <100ms | ✅ Verified |
| Polling CPU Overhead | <5% | ✅ Verified |

---

## Test Execution

### Running All Tests

```bash
dotnet test Abo.Tests/Abo.Tests.csproj
```

### Running Specific Test Classes

```bash
# Integration tests only
dotnet test Abo.Tests/Abo.Tests.csproj --filter "DashboardAgentFeedbackIntegrationTests"

# API endpoint tests only
dotnet test Abo.Tests/Abo.Tests.csproj --filter "DashboardApiEndpointTests"

# Security tests only
dotnet test Abo.Tests/Abo.Tests.csproj --filter "HttpGetToolTests"
```

### Running by Category

```bash
# Performance tests
dotnet test Abo.Tests/Abo.Tests.csproj --filter "Performance"

# Error handling tests
dotnet test Abo.Tests/Abo.Tests.csproj --filter "ErrorHandling"
```

### Generating Coverage Reports

```bash
dotnet test Abo.Tests/Abo.Tests.csproj /p:CollectCoverage=true
```

---

## Architecture Integration Points

### Components Validated

```
┌─────────────────┐      ┌─────────────────┐      ┌─────────────────┐
│   Frontend      │      │   API Layer     │      │  SessionService │
│   Dashboard     │─────▶│   Endpoints     │─────▶│  (Backend)      │
│                 │      │                 │      │                 │
│ - Button lock   │      │ POST /interact   │      │ SetCurrentIssue │
│ - Status display│      │ GET  /sessions   │      │ GetActiveSessions│
│ - Polling       │      │                 │      │                 │
└─────────────────┘      └─────────────────┘      └─────────────────┘
```

---

## Related Documentation

- [Architecture Overview](../2-Architecture/architecture-overview) — Core system architecture
- [Web API](../2-Architecture/architecture-web-api) — API endpoint reference
- [Connectors](../2-Architecture/architecture-connectors) — Connector security model

---

*See also: [CI Configuration](./ci-configuration) | [Contributing](./contributing)*

---

| Property | Value |
|---|---|
| Last Updated | 2025-01-27 |
| Audience | Developers |
| Maintained By | QA Team |