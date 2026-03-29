# Abo.Pm HTTP Context Authentication Extension

## Overview
This document describes the HttpContext extension method for extracting and validating Bearer tokens from HTTP requests in the Abo.Pm project.

## Location
`Abo.Pm/HttpContextExtensions.cs`

## Architecture

### Purpose
Provides a reusable extension method for all protected API endpoints to authenticate requests via Bearer tokens without implementing authentication middleware.

### Design Decisions
- **Non-authoritative**: The extension does NOT automatically reject unauthorized requests. Callers receive an `(IsAuthenticated, Username)` tuple and decide how to handle unauthenticated requests.
- **Session-based validation**: Tokens are validated against the `SessionStore` managed by `AuthService`.
- **Separation of concerns**: Token extraction, validation, and request handling are kept separate.

### Dependencies
- `Abo.Core.Services.AuthService` - Core authentication service
- `Abo.Core.Models.SessionStore` - Session storage model (contains `GetSessionAsync`)
- `Microsoft.AspNetCore.Http.HttpContext` - ASP.NET Core HTTP context

### Behavior Flow
1. Extract `Authorization` header from request
2. Check for `Bearer ` prefix (case-insensitive)
3. Extract token value
4. Call `sessionStore.GetSessionAsync(token)` to validate
5. Return `(IsAuthenticated, Username)` tuple
6. If token missing, invalid, or expired → return `(false, null)`

### Usage Pattern
```csharp
// In any API endpoint:
app.MapGet("/api/protected", async (HttpContext context, AuthService authService) =>
{
    var (isAuthenticated, username) = await context.TryGetAuthenticatedUserAsync(authService, sessionStore);
    
    if (!isAuthenticated)
    {
        return Results.Unauthorized();
    }
    
    // Proceed with authenticated request...
});
```

## Files
- `Abo.Pm/HttpContextExtensions.cs` - Extension methods

## Notes
- This file is part of Issue #410 (Auth API endpoints in Program.cs)
- Depends on Issue #409 (Auth Core - AuthService, SessionStore)
