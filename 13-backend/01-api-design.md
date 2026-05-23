# Backend API Design -- Building the Communication Layer

## Why API Design Matters

The backend API is the contract between the mobile app and the server. A well-designed API makes the mobile app simple, performant, and maintainable. A poorly designed API makes the mobile app complex, slow, and buggy.

In a social discovery app, the API must handle:
- **High read volume** -- Users browse hundreds of profiles, refresh feeds, check notifications
- **Real-time updates** -- Chat messages, presence indicators, notification delivery
- **Complex state transitions** -- Interest sent, accepted, declined; profile visibility changes
- **Secure authentication** -- Token-based auth with refresh, OTP verification
- **Media uploads** -- Profile photos, document uploads

The API design follows RESTful conventions with a few key patterns optimized for mobile consumption.

## API Architecture Overview

```mermaid
flowchart TD
    subgraph Mobile["Mobile App"]
        Client["API Client\n(axios/fetch wrapper)"]
        WS["WebSocket Client\n(socket.io)"]
    end

    subgraph Gateway["API Gateway Layer"]
        Auth["Authentication\nToken validation"]
        RateLimit["Rate Limiting\nPer-user throttling"]
        Versioning["API Versioning\n/v1/, /v2/"]
    end

    subgraph Services["Service Layer"]
        Profile["Profile Service\nCRUD + photos + hobbies"]
        Match["Match Service\nFeed + interactions"]
        Chat["Chat Service\nConversations + messages"]
        Payment["Payment Service\nPlans + transactions"]
        Notification["Notification Service\nPush + in-app"]
    end

    subgraph Data["Data Layer"]
        DB["PostgreSQL\nPrimary database"]
        Cache["Redis\nSession + rate limit"]
        Storage["Object Storage\nProfile photos"]
    end

    Mobile -->|"HTTPS"| Gateway
    Mobile -->|"WebSocket"| Chat
    Gateway --> Services
    Services --> Data
```

## API Design Principles

### 1. RESTful Resource Naming

Endpoints are named after resources, not actions:

```javascript
// GOOD -- resource-oriented
GET    /profiles/           // List profiles
GET    /profiles/:id/       // Get profile detail
POST   /profiles/           // Create profile
PATCH  /profiles/:id/       // Update profile
DELETE /profiles/:id/       // Delete profile

// GOOD -- sub-resources
GET    /profiles/:id/photos/        // List photos
POST   /profiles/:id/photos/        // Upload photo
DELETE /profiles/:id/photos/:pid/   // Delete photo

// BAD -- action-oriented
GET    /getProfile/
POST   /updateProfile/
```

### 2. Consistent Response Format

Every API response follows the same structure:

```javascript
// Success response
{
  "ok": true,
  "data": {
    "results": [...],        // List results
    "count": 42,             // Total count (for lists)
    "next": "?page=3",       // Pagination cursor (for infinite scroll)
    "previous": null
  },
  "message": null
}

// Error response
{
  "ok": false,
  "data": null,
  "message": "Profile not found",
  "errors": {
    "email": ["This email is already registered."]
  }
}
```

**Why `ok` instead of HTTP status?**
- Mobile apps can check `response.ok` consistently regardless of HTTP status code
- HTTP status codes are still used properly (200, 201, 400, 401, 403, 404, 500)
- The `ok` field is a convenience for the mobile client

### 3. Cursor-Based Pagination

For infinite-scrolling feeds, cursor-based pagination is used instead of page numbers:

```javascript
// Request
GET /matches/feed/?cursor=abc123&limit=20

// Response
{
  "ok": true,
  "data": {
    "results": [...],
    "next_cursor": "def456",    // Pass this for next page
    "has_more": true
  }
}
```

**Why cursor-based over page-based:**

| Feature | Cursor Pagination | Page-Based Pagination |
|---------|-------------------|----------------------|
| New items inserted at start | No duplicates | Duplicates appear |
| Stable ordering | Yes (cursor is position-based) | No (items shift pages) |
| Infinite scroll | Natural fit | Requires offset calculation |
| Performance | Fast (index scan) | Slower (offset scan at deep pages) |
| Skipping items | Not possible | Can skip to any page |

### 4. Selective Field Loading

Minimize data transfer by letting the client specify which fields it needs:

```javascript
// Request -- only request fields you need
GET /profiles/123/?fields=id,first_name,age,photos.thumbnail

// Response -- only requested fields returned
{
  "ok": true,
  "data": {
    "id": 123,
    "first_name": "Priya",
    "age": 28,
    "photos": [
      { "thumbnail": "https://..." }
    ]
  }
}
```

## Core API Endpoints

### Authentication

| Method | Endpoint | Purpose | Rate Limit |
|--------|----------|---------|------------|
| POST | /auth/registration/ | Start registration, send OTP | 3/min per phone |
| POST | /auth/registration/verify/ | Verify registration OTP | 10/min per phone |
| POST | /auth/login/send-otp/ | Send login OTP | 3/min per phone |
| POST | /auth/login/verify-otp/ | Verify login OTP | 10/min per phone |
| POST | /auth/login/google/ | Google OAuth login | 5/min per IP |
| POST | /auth/token/refresh/ | Refresh access token | 10/min per user |
| POST | /auth/logout/ | Invalidate refresh token | 5/min per user |

### Profile

| Method | Endpoint | Purpose |
|--------|----------|---------|
| GET | /auth/profile/ | Get full user profile |
| PUT | /auth/profile/ | Update full profile |
| GET | /auth/profile/completion/ | Profile completion percentage |
| POST | /auth/profile/photos/ | Upload photo (multipart) |
| DELETE | /auth/profile/photos/:id/ | Delete photo |
| POST | /auth/profile/hobbies/ | Add hobby |
| DELETE | /auth/profile/hobbies/:id/ | Remove hobby |

### Matches (High Volume)

| Method | Endpoint | Purpose |
|--------|----------|---------|
| GET | /matches/feed/ | Discovery feed (cursor-based) |
| GET | /matches/profiles/:uuid/ | Profile detail |
| GET | /matches/engagement-stats/ | Activity counts per category |
| POST | /matches/interests/ | Send interest |
| PATCH | /matches/interests/:id/ | Accept/decline interest |
| DELETE | /matches/interests/:id/ | Cancel interest |
| POST | /matches/shortlists/ | Shortlist profile |
| DELETE | /matches/shortlists/:id/ | Remove shortlist |
| POST | /matches/blocks/ | Block profile |
| DELETE | /matches/blocks/:id/ | Unblock profile |

### Chat

| Method | Endpoint | Purpose |
|--------|----------|---------|
| GET | /chats/conversations/ | List conversations |
| POST | /chats/create/ | Create conversation |
| GET | /chats/conversations/:id/messages/ | Get message history (cursor) |
| POST | /chats/conversations/:id/messages/ | Send message |
| PATCH | /chats/messages/:id/ | Edit message |
| DELETE | /chats/messages/:id/ | Delete message |
| POST | /chats/messages/:id/read/ | Mark message as read |

## WebSocket Events

For real-time features (chat, notifications, presence):

| Event | Direction | Payload | Purpose |
|-------|-----------|---------|---------|
| chat_message | Server -> Client | `{ conversation_id, content, sender }` | New message received |
| message_sent | Server -> Client | `{ message_id, status }` | Message delivery confirmed |
| read_receipt | Server -> Client | `{ conversation_id, user_id }` | Messages read by recipient |
| user_online | Server -> Client | `{ user_id }` | User came online |
| user_offline | Server -> Client | `{ user_id }` | User went offline |
| notification | Server -> Client | `{ type, data }` | New push notification |
| new_match | Server -> Client | `{ profile_id }` | New match created |
| ping | Client -> Server | `{}` | Keepalive |
| pong | Server -> Client | `{}` | Keepalive response |

## Error Handling Strategy

```javascript
// Standardized error codes
const ERROR_CODES = {
  VALIDATION_ERROR: 'VALIDATION_ERROR',     // Field validation failed
  AUTHENTICATION_ERROR: 'AUTH_ERROR',       // Invalid or expired token
  PERMISSION_ERROR: 'PERMISSION_ERROR',     // Not allowed to access resource
  NOT_FOUND: 'NOT_FOUND',                   // Resource does not exist
  RATE_LIMIT: 'RATE_LIMIT',                 // Too many requests
  SERVER_ERROR: 'SERVER_ERROR',             // Internal server error
  NETWORK_ERROR: 'NETWORK_ERROR',           // Network connectivity issue
};

// Response with error code
{
  "ok": false,
  "error_code": "VALIDATION_ERROR",
  "message": "Validation failed",
  "errors": {
    "email": ["Enter a valid email address"],
    "phone": ["Phone number is required"]
  }
}
```

## API Versioning

```javascript
// Version in URL path
GET /api/v1/profiles/
GET /api/v2/profiles/

// Or version in header
Accept: application/vnd.app.v1+json
```

**Versioning strategy:**
- Major breaking changes get a new version (v1 -> v2)
- Minor changes (adding fields) are backward compatible
- Old versions are supported for at least 6 months
- The mobile app checks the API version on startup

## Rate Limiting

| Endpoint Group | Rate Limit | Burst | Reason |
|---------------|------------|-------|--------|
| Authentication (OTP) | 3 requests/min | 5 | Prevent SMS abuse |
| Profile views | 100 requests/min | 150 | Normal browsing behavior |
| Chat messages | 30 requests/min | 50 | Prevent spam |
| Interest actions | 20 requests/min | 30 | Prevent bot behavior |
| Media uploads | 10 requests/min | 15 | Prevent storage abuse |

## Where To Go Next

- [Database Schema](./02-database-schema.md) -- The data layer behind these endpoints
- [API Client Architecture](../04-api-services/01-api-client-architecture.md) -- How the mobile app communicates with this API
- [Authentication Flow](../05-authentication/01-auth-flow-overview.md) -- Auth endpoint flow
