# ABO Authentication Architecture

## Overview

ABO has two authentication implementations serving different purposes:

## 1. Core AuthService (`Abo.Core.Services.AuthService`)

**Location:** `Abo.Core/Services/AuthService.cs`

**Purpose:** 
- File-based credential storage (`credentials.json`)
- User management (create, delete, password reset)
- Session management
- **CEO user initialization on first startup**

**Key Features:**
- BCrypt password hashing (work factor 12)
- Secure password generation (16 chars: uppercase, lowercase, digits, special)
- Mattermost DM integration for credential delivery
- Async initialization with thread-safe file operations

**CEO Initialization Flow:**
```
1. Application starts
2. Call AuthService.InitializeAsync(mattermostClient, ceoUsername)
3. Check if "ceo" user exists in credentials.json
4. If not:
   - Generate 16-char secure password
   - Hash with BCrypt (work factor 12)
   - Create user with admin + user roles
   - Save to credentials.json
   - Send password via Mattermost DM to CeoUserName
5. If Mattermost not configured: log warning, don't fail
```

## 2. Program.cs AuthService (API Authentication)

**Location:** `Abo.Pm/Program.cs` (lines 921-1051)

**Purpose:**
- Simple JWT-like token authentication for web API
- In-memory user store
- Configuration-based user loading

**Usage:**
- `/api/auth/login` - Authenticate and get token
- `/api/auth/me` - Get current user info
- `/api/auth/logout` - Invalidate token

## Configuration

### Mattermost Integration
```json
{
  "Integrations": {
    "Mattermost": {
      "BaseUrl": "https://your-mattermost.com/api/v4",
      "BotToken": "your-bot-token",
      "CeoUserName": "ceo-mattermost-username"
    }
  }
}
```

### Auth Options (optional)
```json
{
  "Auth": {
    "SessionExpirationHours": 24,
    "DefaultPasswordLength": 16
  }
}
```

## Data Storage

### credentials.json Structure
```json
{
  "users": [
    {
      "username": "ceo",
      "passwordHash": "$2a$12$...",
      "createdAt": "2024-01-01T00:00:00Z",
      "lastPasswordChange": null,
      "passwordChanged": false,
      "mattermostUserId": null,
      "roles": ["admin", "user"]
    }
  ]
}
```

### sessions.json Structure
```json
{
  "sessions": [
    {
      "token": "base64-token",
      "username": "ceo",
      "createdAt": "2024-01-01T00:00:00Z",
      "expiresAt": "2024-01-02T00:00:00Z",
      "ipAddress": "127.0.0.1",
      "userAgent": "Mozilla/5.0..."
    }
  ]
}
```

## Implementation Notes

1. **Thread Safety:** Both stores use `SemaphoreSlim` for concurrent file access
2. **Password Security:** Never log passwords; only send via secure channels (Mattermost DM)
3. **Graceful Degradation:** If Mattermost is unavailable, log warning but continue operation
4. **Session Cleanup:** Expired sessions are automatically cleaned up

## Related Files

- `Abo.Core/Services/AuthService.cs` - Core authentication service
- `Abo.Core/Models/CredentialsStore.cs` - Credential data models
- `Abo.Core/Integrations/Mattermost/MattermostClient.cs` - Mattermost integration
- `Abo.Pm/Program.cs` - API authentication endpoints (different implementation)
