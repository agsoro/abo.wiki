# Auth API Endpoints - Issue #410

## Overview
Add authentication API endpoints to the ABO web interface for login, logout, session management, and user initialization.

## Status
**Blocked by Issue #409 (Auth Core)** - AuthService, SessionStore, and models must be implemented first.

## Prerequisites
This issue depends on Issue #409 and its sub-issues:
- #421 - CredentialsStore and WebSession models
- #422 - SessionStore service
- #423 - AuthService with BCrypt hashing
- #424 - CEO user initialization

## Sub-Issues Created

| ID | Title | Size | Status | Description |
|----|-------|------|--------|-------------|
| #425 | Create Auth API DTOs | S | Planned | LoginRequest, LoginResponse, UserInfoResponse, etc. |
| #426 | HttpContext extension | S | Planned | TryGetAuthenticatedUserAsync extension method |
| #427 | Implement Auth API endpoints | M | Planned | /api/auth/* endpoints in Program.cs |
| #428 | Authorization middleware | M | Planned | Protect all /api/* except public endpoints |

## API Endpoints

### Public Endpoints (no auth required)

#### POST /api/auth/login
**Request:**
```json
{
  "username": "ceo",
  "password": "..."
}
```
**Response (success):**
```json
{
  "token": "abc123...",
  "username": "ceo",
  "expiresAt": "2024-01-02T00:00:00Z"
}
```
**Response (failure):**
```json
{
  "error": "Invalid username or password"
}
```

#### POST /api/auth/register
For self-registration (optional feature):
```json
{
  "username": "...",
  "mattermostUsername": "...",
  "password": "..."
}
```

### Protected Endpoints (require Bearer token)

#### POST /api/auth/logout
**Headers:** `Authorization: Bearer <token>`
**Response:** `204 No Content`

#### GET /api/auth/me
**Headers:** `Authorization: Bearer <token>`
**Response:**
```json
{
  "username": "ceo",
  "isAuthenticated": true
}
```

#### POST /api/auth/init-password
**Headers:** `Authorization: Bearer <token>` (requires CEO/admin role)
**Request:**
```json
{
  "username": "newuser"
}
```
**Response:**
```json
{
  "message": "Initial password sent via Mattermost",
  "username": "newuser"
}
```

## Implementation Details

### 1. Register Services in DI (Program.cs)
```csharp
builder.Services.AddSingleton<AuthService>();
builder.Services.AddSingleton<SessionStore>();
builder.Services.AddHostedService<AuthCleanupService>();
```

### 2. Auth Configuration Binding
```csharp
builder.Services.Configure<AuthOptions>(builder.Configuration.GetSection("Auth"));
```

### 3. Authorization Middleware
All `/api/*` endpoints except public ones require authentication:
- `/api/status` - Public
- `/api/environments` - Public
- `/api/auth/login` - Public
- `/api/auth/register` - Public
- All other `/api/*` - Protected

## Files to Create/Modify
- `Abo.Pm/AuthDtos.cs` - Request/Response DTOs
- `Abo.Pm/HttpContextExtensions.cs` - Auth extension method
- `Abo.Pm/Program.cs` - Add endpoints and middleware

## Execution Order
1. #425 (DTOs) → #426 (HttpContext extension) → #427 (Auth endpoints) → #428 (Middleware)
