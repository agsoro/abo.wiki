# Architecture Overview

## Project Structure

The ABO system is organized into three main projects:

- **Abo.Core**: Core business logic, services, and shared models
- **Abo.Pm**: Project management web API and frontend
- **Abo.Tests**: Test infrastructure

## Key Architectural Decisions

### DTO Reuse Strategy
- **Single Source of Truth**: All API DTOs are defined in `Abo.Core/Models/` and reused across projects
- **Avoid Duplication**: Projects reference `Abo.Core` and use its DTOs directly
- **Consistency**: Ensures API contracts remain consistent across all consumers

### Current DTOs in Abo.Core/Models/AuthDtos.cs:
- `LoginRequest` / `LoginResponse`
- `InitPasswordRequest` / `InitPasswordResponse`
- `RegisterRequest`
- `UserInfoResponse`
- `ErrorResponse`

### API Layer
- Abo.Pm uses minimal API endpoints with direct DTO binding
- Authentication middleware validates tokens before accessing protected endpoints
- All auth-related endpoints use DTOs from Abo.Core.Models

### Service Architecture
- Services are registered as singletons for state management
- Background services handle cleanup and initialization tasks
- Integration clients (Mattermost, XpectoLive) are registered via HttpClientFactory

## Development Guidelines

1. **Never duplicate DTOs** - Always extend or reuse existing Core DTOs
2. **Maintain separation of concerns** - Core contains business logic, Pm contains presentation
3. **Use dependency injection** - All services should be registered and injected
4. **Follow the established patterns** - Minimal APIs, async/await, proper error handling