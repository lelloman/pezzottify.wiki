# API Reference

The Pezzottify API is a REST API over HTTP with WebSocket support for real-time updates. All endpoints are prefixed with `/v1`.

## Authentication

The API supports two authentication methods:

### 1. OIDC (OpenID Connect) - Primary

Used by web and mobile applications. Tokens are sent in the `Authorization` header:

```
Authorization: Bearer <id_token>
```

### 2. Password-Based Auth - Simple

For environments without OIDC. Get a token via the challenge flow:

```
X-Auth-Token: <auth_token>
```

Or via Authorization header:
```
Authorization: Bearer <auth_token>
```

### Challenge Flow (Password Auth)

```bash
# Step 1: Get challenge (salt, etc.)
GET /v1/auth/challenge

# Step 2: Submit password response
POST /v1/auth/challenge
Content-Type: application/json

{
  "username": "admin",
  "response": "base64-encoded-argon2-response"
}

# Response includes auth token:
# {"token": "auth-token-value", "expires_in": 86400}
```

## Rate Limiting

All endpoints are subject to rate limiting. The limits are configurable per endpoint. Rate limit status is returned in response headers:

- `X-RateLimit-Limit`: Maximum requests allowed
- `X-RateLimit-Remaining`: Requests remaining
- `X-RateLimit-Reset`: Unix timestamp when the limit resets

## Caching

Static content (images, audio) uses HTTP caching. The cache duration is configurable via `--content-cache-age-sec`.

## Endpoints

### Authentication (`/v1/auth/*`)

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/v1/auth/session` | Get current session info | Yes |
| POST | `/v1/auth/login` | Initiate OIDC login flow | No |
| GET | `/v1/auth/logout` | Log out current session | Yes |
| GET | `/v1/auth/challenge` | Get auth challenge (password auth) | No |
| POST | `/v1/auth/challenge` | Submit password response | No |

### Content (`/v1/content/*`)

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/v1/content/album/{id}` | Get album by ID | AccessCatalog |
| GET | `/v1/content/album/{id}/resolved` | Get album with resolved references | AccessCatalog |
| GET | `/v1/content/artist/{id}` | Get artist by ID | AccessCatalog |
| GET | `/v1/content/artist/{id}/discography` | Get artist's albums | AccessCatalog |
| GET | `/v1/content/track/{id}` | Get track by ID | AccessCatalog |
| GET | `/v1/content/track/{id}/resolved` | Get track with resolved references | AccessCatalog |
| GET | `/v1/content/image/{id}` | Get image by ID | AccessCatalog |
| GET | `/v1/content/stream/{id}` | Stream audio file | AccessCatalog |
| GET | `/v1/content/whatsnew` | Get new releases | AccessCatalog |
| GET | `/v1/content/popular` | Get popular content | AccessCatalog |
| POST | `/v1/content/search` | Full-text search | AccessCatalog |

### User (`/v1/user/*`)

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/v1/user/liked/{content_type}` | Get liked content | LikeContent |
| PUT | `/v1/user/liked/{content_type}/{id}` | Like content | LikeContent |
| DELETE | `/v1/user/liked/{content_type}/{id}` | Unlike content | LikeContent |
| GET | `/v1/user/playlists` | Get user's playlists | AccessCatalog |
| GET | `/v1/user/playlist/{id}` | Get specific playlist | AccessCatalog |
| POST | `/v1/user/playlist` | Create playlist | OwnPlaylists |
| PUT | `/v1/user/playlist/{id}` | Update playlist | OwnPlaylists |
| DELETE | `/v1/user/playlist/{id}` | Delete playlist | OwnPlaylists |
| PUT | `/v1/user/playlist/{id}/add` | Add tracks to playlist | OwnPlaylists |
| PUT | `/v1/user/playlist/{id}/remove` | Remove tracks from playlist | OwnPlaylists |
| GET | `/v1/user/settings` | Get user settings | AccessCatalog |
| PUT | `/v1/user/settings` | Update user settings | AccessCatalog |
| POST | `/v1/user/listening` | Record listening event | AccessCatalog |
| GET | `/v1/user/listening/summary` | Get listening summary | AccessCatalog |
| GET | `/v1/user/listening/history` | Get listening history | AccessCatalog |
| GET | `/v1/user/listening/events` | Get listening events | AccessCatalog |

### Admin (`/v1/admin/*`)

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/v1/admin/users` | List all users | ManagePermissions |
| POST | `/v1/admin/users` | Create user | ManagePermissions |
| GET | `/v1/admin/users/{handle}` | Get user by handle | ManagePermissions |
| DELETE | `/v1/admin/users/{handle}` | Delete user | ManagePermissions |
| PUT | `/v1/admin/users/{handle}/password` | Set user password | ManagePermissions |
| DELETE | `/v1/admin/users/{handle}/password` | Delete user password | ManagePermissions |
| GET | `/v1/admin/roles` | List all roles | ManagePermissions |
| POST | `/v1/admin/roles` | Create role | ManagePermissions |
| PUT | `/v1/admin/roles/{name}` | Update role | ManagePermissions |
| DELETE | `/v1/admin/roles/{name}` | Delete role | ManagePermissions |
| PUT | `/v1/admin/users/{handle}/role` | Assign user role | ManagePermissions |
| PUT | `/v1/admin/users/{handle}/permissions` | Set user permissions | ManagePermissions |
| GET | `/v1/admin/jobs` | List background jobs | ServerAdmin |
| GET | `/v1/admin/jobs/{id}` | Get job status | ServerAdmin |
| POST | `/v1/admin/jobs/{id}` | Trigger job run | ServerAdmin |
| GET | `/v1/admin/jobs/{id}/history` | Get job history | ServerAdmin |
| POST | `/v1/admin/changelog/batch` | Create changelog batch | EditCatalog |
| GET | `/v1/admin/changelog/batches` | List changelog batches | EditCatalog |
| GET | `/v1/admin/analytics/bandwidth` | Get bandwidth stats | ViewAnalytics |
| GET | `/v1/admin/analytics/listening` | Get listening stats | ViewAnalytics |
| GET | `/v1/admin/analytics/online-users` | Get online user count | ViewAnalytics |
| POST | `/v1/admin/catalog/artist` | Create artist | EditCatalog |
| PUT | `/v1/admin/catalog/artist/{id}` | Update artist | EditCatalog |
| DELETE | `/v1/admin/catalog/artist/{id}` | Delete artist | EditCatalog |
| POST | `/v1/admin/catalog/album` | Create album | EditCatalog |
| PUT | `/v1/admin/catalog/album/{id}` | Update album | EditCatalog |
| DELETE | `/v1/admin/catalog/album/{id}` | Delete album | EditCatalog |
| POST | `/v1/admin/catalog/track` | Create track | EditCatalog |
| PUT | `/v1/admin/catalog/track/{id}` | Update track | EditCatalog |
| DELETE | `/v1/admin/catalog/track/{id}` | Delete track | EditCatalog |
| POST | `/v1/admin/catalog/image` | Create image | EditCatalog |
| PUT | `/v1/admin/catalog/image/{id}` | Update image | EditCatalog |
| DELETE | `/v1/admin/catalog/image/{id}` | Delete image | EditCatalog |
| POST | `/v1/admin/server/reboot` | Reboot server | ServerAdmin |

### Sync (`/v1/sync/*`)

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/v1/sync/state` | Get full sync state | AccessCatalog |
| GET | `/v1/sync/events` | Get sync events since sequence | AccessCatalog |
| GET | `/v1/sync/events/{sequence}` | Get events from sequence | AccessCatalog |

### Download Manager (`/v1/download/*`)

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/v1/download/limits` | Get user's download limits | RequestContent |
| GET | `/v1/download/my-requests` | Get user's queued requests | RequestContent |
| POST | `/v1/download/request/album` | Request album download | RequestContent |
| POST | `/v1/download/request/discography` | Request artist discography | RequestContent |
| GET | `/v1/download/admin/stats` | Get queue statistics | ViewAnalytics |
| GET | `/v1/download/admin/failed` | Get failed downloads | ViewAnalytics |
| GET | `/v1/download/admin/activity` | Get recent activity | ViewAnalytics |
| GET | `/v1/download/admin/requests` | Get all queued requests | ViewAnalytics |
| POST | `/v1/download/admin/retry/{id}` | Retry failed download | EditCatalog |
| GET | `/v1/download/admin/audit` | Query audit log | ViewAnalytics |
| GET | `/v1/download/admin/audit/item/{id}` | Get item audit log | ViewAnalytics |
| GET | `/v1/download/admin/audit/user/{user_id}` | Get user audit log | ViewAnalytics |

### WebSocket

#### Real-Time Updates (`/v1/ws`)

Connect via WebSocket for real-time sync events.

**Authentication**: Session cookie (HTTP-only) or auth token in query param: `?token=<auth_token>`

**Message Types**:

| Type | Description |
|------|-------------|
| `connected` | Connection established, contains sequence number |
| `content_liked` | Content was liked |
| `content_unliked` | Content was unliked |
| `setting_changed` | User setting was changed |
| `playlist_created` | New playlist created |
| `playlist_renamed` | Playlist was renamed |
| `playlist_deleted` | Playlist was deleted |
| `playlist_tracks_updated` | Playlist tracks changed |
| `permission_granted` | Permission was granted |
| `permission_revoked` | Permission was revoked |
| `permissions_reset` | All permissions were reset |

#### MCP Server (`/v1/mcp`)

Connect via WebSocket for Model Context Protocol access.

**Available Tools**:

| Tool | Description |
|------|-------------|
| `catalog.search` | Search the music catalog |
| `catalog.get` | Get catalog item by ID |
| `catalog.mutate` | Create/update catalog items |
| `users.query` | Query user information |
| `users.mutate` | Modify users |
| `analytics.query` | Query analytics data |
| `downloads.query` | Query download queue |
| `downloads.action` | Modify download queue |
| `server.query` | Query server status |
| `jobs.query` | Query background jobs |
| `jobs.action` | Trigger jobs |
| `debug.sql` | Execute SQL queries |
| `debug.inspect` | Inspect server state |

**Available Resources**:

| Resource | Description |
|----------|-------------|
| `logs://` | Server logs |
| `jobs://` | Background job information |
| `config://` | Server configuration |
| `changelog://` | Catalog changelog |

## Response Formats

### Success Responses

Most endpoints return JSON objects:

```json
{
  "data": { ... },
  "meta": { ... }
}
```

### Error Responses

Errors return standard HTTP status codes with JSON body:

```json
{
  "error": {
    "code": "ERROR_CODE",
    "message": "Human-readable message"
  }
}
```

### Common Error Codes

| Code | HTTP Status | Description |
|------|-------------|-------------|
| UNAUTHORIZED | 401 | Authentication required or invalid |
| FORBIDDEN | 403 | Permission denied |
| NOT_FOUND | 404 | Resource not found |
| VALIDATION_ERROR | 400 | Invalid request body |
| RATE_LIMITED | 429 | Too many requests |
| INTERNAL_ERROR | 500 | Server error |

## WebSocket Connection

### Connecting

```javascript
const ws = new WebSocket('wss://your-server/v1/ws');
```

For password auth, include token in query string:
```javascript
const ws = new WebSocket('wss://your-server/v1/ws?token=<auth_token>');
```

### Authentication

WebSocket connections authenticate via:
1. Session cookie (set during OIDC login), OR
2. Auth token in query parameter (?token=<auth_token>)

### Message Format

```json
{
  "type": "event_type",
  "sequence": 123,
  "data": { ... }
}
```

### Reconnection

On reconnect, request missed events:

```javascript
// After reconnecting
ws.send(JSON.stringify({
  type: 'sync',
  last_sequence: 123
}));
```
