# Auth API Architecture

## Overview
Authentication API for the ABO web interface using session-based token authentication.

## Components

### 1. AuthService (Abo.Core)
- **Location**: `Abo.Core/Services/AuthService.cs`
- **Purpose**: Core authentication logic, user management, session handling
- **Features**:
  - BCrypt password hashing
  - Session token generation (256-bit random)
  - User CRUD operations
  - Mattermost integration for password delivery

### 2. SessionStore (Abo.Core)
- **Location**: `Abo.Core/Models/WebSession.cs`
- **Purpose**: Persistent session storage (JSON file-based)
- **Session Model**:
  - Token (256-bit random string, URL-safe Base64)
  - Username
  - CreatedAt / ExpiresAt
  - IpAddress / UserAgent (optional)

### 3. AuthDtos (Abo.Core)
- **Location**: `Abo.Core/Models/AuthDtos.cs`
- **Request DTOs**: `LoginRequest`, `InitPasswordRequest`
- **Response DTOs**: `LoginResponse`, `UserInfoResponse`, `InitPasswordResponse`, `ErrorResponse`

### 4. HttpContext Extensions (Abo.Pm)
- **Location**: `Abo.Pm/Extensions/HttpContextAuthExtensions.cs`
- **Purpose**: Extract Bearer token and validate authentication from HTTP context

## API Endpoints

| Method | Endpoint | Auth Required | Description |
|--------|----------|---------------|-------------|
| POST | `/api/auth/login` | No | Authenticate user, return session token |
| POST | `/api/auth/logout` | Yes | Invalidate session token |
| GET | `/api/auth/me` | Yes | Get current user info |
| POST | `/api/auth/init-password` | Yes (Admin) | Create new user with generated password |

## Configuration

### appsettings.json
```json
{
  "Auth": {
    "SessionExpirationHours": 24,
    "DefaultPasswordLength": 16
  }
}
```

## Data Storage
- **Credentials**: `Data/credentials.json`
- **Sessions**: `Data/sessions.json`

## Dependencies
- BCrypt.Net-Next (password hashing)
- Abo.Integrations.Mattermost (password delivery)

## Implementation Notes
- Use `Results.Json()` for consistent JSON responses
- Log all authentication attempts (success and failure)
- Validate admin role for protected endpoints
