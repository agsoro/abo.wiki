# Technical Architecture: Dashboard New Issue Creation (Issue #287)

## Overview

This document outlines the technical approach for adding a new issue creation function to the ABO web dashboard. Users will be able to create a new issue directly from the dashboard interface without needing to interact via the chat interface.

---

## Requirements Analysis

### Clarifications Addressed

1. **Where in the dashboard should the function appear?**
   - Add a floating action button (FAB) in the top-right corner of the dashboard header OR
   - Add a "Create New Issue" button in the header navigation alongside existing nav links
   - **Recommended**: Top-right FAB (persistent, easy access, modern UX pattern)

2. **What fields should be available in the creation form?**
   - **Required fields**:
     - Title (text input, max 200 characters)
     - Body/Description (textarea, markdown support)
     - Type (dropdown: bug, feature, improvement, task, chore)
     - Size (dropdown: S, M, L, XL)
   
   - **Optional fields**:
     - Environment (dropdown, populated from configured environments)
     - Project (dropdown: requested, release-current, release-next)
     - Initial Labels (text input, comma-separated)

3. **Should it integrate with existing issue templates?**
   - **Yes**: Check if the issue tracker (GitHub or FileSystem) has templates
   - For now, support basic creation without enforcing templates
   - Future enhancement: Parse GitHub issue templates and provide form helpers

4. **UI/UX constraints?**
   - Follow existing dark theme (CSS variables already defined)
   - Modal dialog overlay pattern
   - Non-blocking (doesn't refresh page on success)
   - Show confirmation/error messages via toast notifications
   - Keyboard shortcut support (Ctrl+N or Cmd+N to open)

---

## Technical Architecture

### Frontend Components

#### 1. Modal Form (HTML/CSS/JavaScript)

**Location**: `Abo.Pm/wwwroot/dashboard/index.html`

**Components**:
- Modal overlay with semi-transparent background
- Form container with fields
- Create button (enabled only when required fields are filled)
- Cancel button
- Toast notification area for feedback

**Form Fields** (in order):
```
[ ] Title (required, text input)
[ ] Description (required, textarea, 500 chars max)
[ ] Type (required, dropdown: bug, feature, improvement, task, chore)
[ ] Size (required, dropdown: S, M, L, XL)
[ ] Environment (optional, dropdown)
[ ] Project (optional, dropdown: requested, release-current, release-next)
[ ] Additional Labels (optional, text input, comma-separated)
```

**CSS Classes**:
- `.new-issue-modal` - Modal container
- `.new-issue-modal-overlay` - Background overlay (click to close)
- `.new-issue-form` - Form wrapper
- `.form-group` - Individual field wrapper
- `.form-input` - Text/select inputs
- `.form-textarea` - Textarea
- `.form-buttons` - Action buttons area
- `.btn-primary` - Create button
- `.btn-secondary` - Cancel button
- `.toast-notification` - Toast message
- `.toast-success` / `.toast-error` - Notification variants

#### 2. Floating Action Button (FAB)

**Placement**: Top-right of dashboard, fixed position

**Appearance**:
- Circular button with "+" icon or "✏️" icon
- Tooltip: "Create New Issue (Ctrl+N)"
- Color: Primary blue (#3b82f6)
- Hover effect: Slightly lighter shade

**Event Handlers**:
- Click: Open modal
- Keyboard shortcut: Ctrl+N (Windows/Linux) or Cmd+N (macOS) opens modal
- Escape key: Close modal

#### 3. Form Submission Flow

```
User clicks FAB
      ↓
Modal opens (form cleared or pre-populated)
      ↓
User fills form
      ↓
User clicks "Create" button
      ↓
Validate form fields (client-side)
      ↓
POST to /api/issues/create (new endpoint)
      ↓
Backend processes creation
      ↓
Show success toast + close modal
      ↓
Auto-refresh dashboard data
      ↓
New issue appears in "Requested" section
```

**Error Handling**:
- Show error toast with message from server
- Keep modal open, allow retry
- Disable button temporarily to prevent double-submission

---

### Backend API Changes

#### 1. New Endpoint: `POST /api/issues/create`

**Purpose**: Create a new issue in the configured issue tracker

**Request Body**:
```json
{
  "title": "string (required, 1-200 chars)",
  "body": "string (required, 1-5000 chars)",
  "type": "string (required: bug|feature|improvement|task|chore)",
  "size": "string (required: S|M|L|XL)",
  "environmentName": "string (optional, default: first configured environment)",
  "project": "string (optional: requested|release-current|release-next)",
  "additionalLabels": ["string (optional, comma-separated)"]
}
```

**Response (200 - Success)**:
```json
{
  "success": true,
  "issueId": "123",
  "issueUrl": "https://github.com/owner/repo/issues/123",
  "message": "Issue #123 created successfully"
}
```

**Response (400 - Validation Error)**:
```json
{
  "success": false,
  "error": "Title is required and must be 1-200 characters"
}
```

**Response (500 - Server Error)**:
```json
{
  "success": false,
  "error": "Failed to create issue in tracker: [error details]"
}
```

#### 2. Implementation Details

**File**: `Abo.Pm/Program.cs`

**Handler Logic**:
1. Validate request body:
   - Title: 1-200 characters, not whitespace-only
   - Body: 1-5000 characters, not whitespace-only
   - Type: Must be one of allowed types
   - Size: Must be one of S|M|L|XL

2. Load configured environments from `Data/Environments/environments.json`

3. If no environment specified, use first environment with issue tracker

4. Get the appropriate issue tracker connector (GitHub or FileSystem)

5. Call `tracker.CreateIssueAsync()` with:
   - title, body, type, size
   - additionalLabels: combine project + environment + user-provided labels
   - project: if specified
   - stepId: "open" (default initial step)

6. Return success response with created issue ID and URL

**Error Handling**:
- Catch tracker errors and return 500 with descriptive message
- Log all creation attempts (audit trail)
- Rate limiting: Consider implementing per-user/per-session rate limiting

#### 3. Environment Enumeration Endpoint (Optional Enhancement)

**Endpoint**: `GET /api/environments`

**Purpose**: Provide frontend with list of available environments for dropdown

**Response**:
```json
[
  {
    "name": "abo",
    "displayName": "ABO (GitHub)",
    "hasIssueTracker": true
  },
  {
    "name": "prod",
    "displayName": "Production (FileSystem)",
    "hasIssueTracker": true
  }
]
```

---

### Database/Storage Considerations

**No new storage required**. Issues are created directly in the configured issue tracker (GitHub or FileSystem). The ABO system automatically syncs and caches these issues.

---

## Integration Points

### 1. Issue Tracker Connector Interface

Uses existing `IIssueTrackerConnector.CreateIssueAsync()` method:

```csharp
Task<IssueRecord> CreateIssueAsync(
    string title,                           // User input: Title
    string body,                            // User input: Description
    string type,                            // User input: Type
    string size,                            // User input: Size
    string[]? additionalLabels = null,      // Environment + Project + User labels
    string? project = null,                 // User input: Project
    string? stepId = null                   // Default: "open"
);
```

**Labels Construction**:
```
labels = [
    `type: ${type}`,
    `size: ${size}`,
    `env: ${environmentName}`,
    ...(project ? [`project: ${project}`] : []),
    ...userProvidedLabels
]
```

### 2. Session/User Context

The `/api/issues/create` endpoint should:
- Accept optional `userId` and `userName` from request header or query parameter
- Log creation with user information for audit trail
- Use existing `UserService` to track creator

---

## Implementation Phases

### Phase 1: MVP (Recommended for Release)
- ✅ Frontend: Modal form with required fields (title, body, type, size)
- ✅ Frontend: FAB trigger
- ✅ Backend: `/api/issues/create` endpoint
- ✅ Error handling and validation
- ✅ Success/error toast notifications
- ⚠️ No keyboard shortcuts initially (can be added in Phase 2)
- ⚠️ No environment dropdown (hardcoded to default environment)

### Phase 2: Enhanced UX
- ✅ Keyboard shortcut (Ctrl+N / Cmd+N)
- ✅ Environment dropdown (`/api/environments`)
- ✅ Project selection dropdown
- ✅ Additional labels support
- ✅ Form pre-population based on user context
- ✅ Auto-focus on title field when modal opens

### Phase 3: Advanced Features
- Issue template selection and parsing
- Markdown preview in description field
- Tag auto-complete for labels
- Issue creation history in sidebar
- Bulk issue creation wizard

---

## File Modifications Summary

| File | Change | Scope |
|------|--------|-------|
| `Abo.Pm/wwwroot/dashboard/index.html` | Add FAB + modal form + JS handlers | Frontend |
| `Abo.Pm/Program.cs` | Add `/api/issues/create` POST endpoint | Backend |
| *(Optional)* `Abo.Pm/Program.cs` | Add `/api/environments` GET endpoint | Backend |
| *(Optional)* `Abo.Pm/Services/LoggingService.cs` | Log issue creation audit trail | Backend |

---

## Testing Strategy

### Unit Tests
- Form validation (required fields, character limits)
- Label construction logic
- Error response handling

### Integration Tests
- Create issue via POST endpoint with mock tracker
- Verify issue appears in `/api/issues` list after creation
- Test with both GitHub and FileSystem trackers

### Manual/E2E Tests
- Open dashboard in browser
- Click FAB → Form appears
- Fill form → Submit
- Success notification appears
- Dashboard auto-refreshes
- New issue visible in correct section
- Try creating with invalid data → Error message shown

---

## Security Considerations

1. **Input Validation**: All fields validated on both client and server
2. **Rate Limiting**: Prevent abuse (e.g., max 10 issues per hour per user)
3. **Permissions**: Assume all authenticated users can create issues (future: add role-based checks)
4. **XSS Prevention**: Sanitize HTML in title/body if markdown rendering is added
5. **SQL Injection**: N/A (using issue tracker API, not direct DB access)

---

## UI/UX Design Notes

### Modal Accessibility
- Semantic HTML form elements
- Label associations with form fields
- ARIA attributes for screen readers
- Keyboard navigation: Tab, Shift+Tab, Enter to submit, Esc to close

### Visual Hierarchy
- Title input prominent (larger font)
- Required fields marked with "*"
- Helpful inline error messages (under each field)
- Toast notifications for overall feedback

### Mobile Responsiveness
- Modal: 90% viewport width on mobile, 600px max-width on desktop
- Form fields: Full-width stacking on mobile
- Buttons: Touch-friendly (min 44px height)

---

## Deployment Notes

### Dependencies
- No new NuGet packages required
- Uses existing issue tracker connectors
- Uses existing services (SessionService, UserService)

### Configuration
- No new configuration keys required
- Uses existing environment configuration

### Rollout
- Can be deployed independently (backward compatible)
- Dashboard will show new FAB after deployment
- Existing dashboard functionality unchanged

---

## Success Metrics

1. **Adoption**: % of users who create issues via dashboard vs. chat
2. **Time to Create**: Average time from clicking FAB to issue creation
3. **Error Rate**: % of form submissions that fail
4. **User Feedback**: Qualitative feedback on UX

---

## Future Enhancements

1. **Issue Templates**: Parse GitHub issue templates, provide form helpers
2. **Keyboard Shortcuts**: Global shortcuts (Ctrl+N) and help overlay
3. **Draft Auto-Save**: Save form state to localStorage periodically
4. **Bulk Operations**: Create multiple issues from structured input
5. **Smart Suggestions**: Auto-fill type/size based on title keywords
6. **Webhook Integration**: Trigger workflows on issue creation

---

*See also: [Web API Architecture](architecture-web-api) | [Dashboard Architecture](issue-180-environment-dashboard) | [Issue Tracker Connectors](architecture-connectors)*
