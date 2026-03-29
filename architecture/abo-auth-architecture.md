# Authentication Architecture - Abo.Pm

## Overview
This document outlines the authentication flow and UI implementation for the ABO Portal Management interface.

## Authentication Strategy

### Token-Based Authentication
- **Storage**: `sessionStorage` (cleared on browser close)
- **Header**: `Authorization: Bearer <token>`
- **Token Validation**: Server-side validation on each protected API call

### Auth Flow
```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│ login.html  │────▶│  index.html │────▶│  /api/*     │
│  (public)   │     │ (protected) │     │  (requires  │
└─────────────┘     └─────────────┘     │   token)    │
      │                   │             └─────────────┘
      │ logout            │ auth check
      ▼                   ▼
┌─────────────────────────────────────────┐
│           Redirect to login.html        │
└─────────────────────────────────────────┘
```

## File Structure

```
Abo.Pm/wwwroot/
├── index.html      # Main chat UI (protected)
└── login.html      # Login page (public)
```

## Backend Requirements

### Auth Service (SessionService already exists)
The existing `SessionService` should be extended or a new `AuthService` should be created to manage:
- Token generation
- Token validation
- User session tracking

### Required API Endpoints

| Endpoint | Method | Description | Auth Required |
|----------|--------|-------------|---------------|
| `/api/auth/login` | POST | Authenticate user, return token | No |
| `/api/auth/me` | GET | Get current user info | Yes |
| `/api/auth/logout` | POST | Invalidate current session | Yes |

### Login Request/Response
```json
// POST /api/auth/login
// Request
{ "username": "string", "password": "string" }

// Response (200 OK)
{ "token": "jwt-or-session-token", "username": "string", "expiresAt": "ISO8601" }

// Response (401 Unauthorized)
{ "error": "Invalid credentials" }
```

## Frontend Implementation

### login.html
- Minimal dark-themed design matching index.html
- Form fields: username, password
- Login button with loading state
- Error message display area
- On success: store token in sessionStorage, redirect to index.html

### index.html Updates

#### 1. Add Auth Helper Functions
```javascript
// Attach auth token to all requests
async function fetchWithAuth(url, options = {}) {
    const token = sessionStorage.getItem('authToken');
    if (token) {
        options.headers = {
            ...options.headers,
            'Authorization': `Bearer ${token}`
        };
    }
    return fetch(url, options);
}

// Validate session on page load
async function checkAuth() {
    const token = sessionStorage.getItem('authToken');
    if (!token) {
        window.location.href = '/login.html';
        return null;
    }
    try {
        const res = await fetchWithAuth('/api/auth/me');
        if (!res.ok) throw new Error('Not authenticated');
        return await res.json();
    } catch {
        sessionStorage.removeItem('authToken');
        window.location.href = '/login.html';
        return null;
    }
}
```

#### 2. Update Header Structure
```html
<header>
    <h1>🤖 ABO <span>...</span></h1>
    <div class="header-nav">...</div>
    <div id="user-info">
        <span id="username-display"></span>
        <button id="logout-btn">Logout</button>
    </div>
    <div id="status-badge">...</div>
</header>
```

#### 3. Update fetch() calls
Replace all `fetch()` calls with `fetchWithAuth()`:
- `/api/status`
- `/api/environments`
- `/api/interact`
- `/api/sessions`
- etc.

#### 4. Add Logout Handler
```javascript
document.getElementById('logout-btn').onclick = async () => {
    await fetchWithAuth('/api/auth/logout', { method: 'POST' });
    sessionStorage.removeItem('authToken');
    window.location.href = '/login.html';
};
```

## Security Considerations

1. **HTTPS Only**: In production, ensure all auth endpoints use HTTPS
2. **Token Expiry**: Implement token expiration and refresh mechanism
3. **CSRF Protection**: Consider adding CSRF tokens for state-changing operations
4. **Input Validation**: Server-side validation of all inputs
5. **Rate Limiting**: Implement login attempt rate limiting

## Styling Guidelines

- Match existing dark theme from index.html
- Use CSS variables for consistency:
  - `--bg-color: #0f172a`
  - `--surface-color: #1e293b`
  - `--text-color: #f8fafc`
  - `--primary-color: #3b82f6`
  - `--border-color: #334155`

## Dependencies

- **Backend**: Auth API endpoints (implemented in related issue)
- **Frontend**: No external dependencies required
