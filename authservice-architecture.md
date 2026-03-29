# AuthService Architecture

## Overview
Core authentication infrastructure for the ABO web interface using BCrypt password hashing and JSON-based session storage.

## Components

### 1. Models (`Abo.Core/Models/`)

#### CredentialsStore.cs
JSON model for persistent user credentials storage.
```csharp
public class CredentialsStore
{
    public Dictionary<string, CredentialEntry> Users { get; set; } = new();
}

public class CredentialEntry
{
    public string PasswordHash { get; set; } = string.Empty;
    public DateTime CreatedAt { get; set; } = DateTime.UtcNow;
    public DateTime? LastLogin { get; set; }
    public bool IsActive { get; set; } = true;
}
```

#### WebSession.cs
Session model for active web sessions.
```csharp
public class WebSession
{
    public string Token { get; set; } = string.Empty;
    public string Username { get; set; } = string.Empty;
    public DateTime CreatedAt { get; set; }
    public DateTime ExpiresAt { get; set; }
}
```

### 2. Services (`Abo.Core/Services/`)

#### SessionStore.cs
Manages session lifecycle with JSON persistence.
- **File:** `Data/sessions.json`
- **Session Expiration:** 24 hours
- **Methods:**
  - `SaveSessionAsync(WebSession session)`
  - `GetSessionAsync(string token)` → `Task<WebSession?>`
  - `DeleteSessionAsync(string token)`
  - `CleanupExpiredSessionsAsync()`

#### AuthService.cs
Core authentication service.
- **Credentials File:** `Data/credentials.json`
- **Password Hashing:** BCrypt.Net-Next (work factor: 12)
- **Methods:**
  - `ValidateCredentialsAsync(string username, string password)` → `Task<bool>`
  - `CreateUserAsync(string username, string password)` → `Task<bool>`
  - `GenerateSessionTokenAsync(string username)` → `Task<string>`
  - `ValidateSessionTokenAsync(string token)` → `Task<bool>`
  - `GetUsernameFromTokenAsync(string token)` → `Task<string?>`
  - `InvalidateSessionAsync(string token)`
  - `InvalidateAllSessionsForUserAsync(string username)`
  - `SendInitialPasswordAsync(string username, string password)`

### 3. Dependencies
- **NuGet:** BCrypt.Net-Next v4.0.3
- **MattermostClient:** For sending initial CEO password via DM

### 4. File Storage
```
Abo/
  Data/
    credentials.json   # User credentials (hashed passwords)
    sessions.json      # Active web sessions
```

### 5. Security Specifications
- **Token Generation:** `System.Security.Cryptography.RandomNumberGenerator` (32 bytes, base64url encoded)
- **Password Generation:** 16 chars, alphanumeric + special chars
- **BCrypt Work Factor:** 12 (default, ~250ms on modern hardware)
- **Session Duration:** 24 hours
- **Thread Safety:** File operations protected with locks

### 6. CEO Initialization Flow
On first startup:
1. Check if CEO user exists in `credentials.json`
2. If not:
   - Generate secure random 16-char password
   - Hash with BCrypt
   - Store in credentials.json
   - Send password via Mattermost DM to configured CeoUserName

## Implementation Notes
- Use `JsonSerializer` with source generators for optimal performance
- Session cleanup should run on application startup and periodically
- All file I/O must use async methods with proper exception handling
- Log all authentication events (login attempts, session creation/invalidation)
