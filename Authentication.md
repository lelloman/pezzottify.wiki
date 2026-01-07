# Authentication

Pezzottify supports two authentication mechanisms: OIDC (primary) and password-based auth (simple, local).

## OIDC Authentication (Primary)

OpenID Connect is the recommended authentication method for web and mobile apps.

### OIDC Authentication Flow

1. **Initiation**: Client redirects user to OIDC provider
2. **Authentication**: User authenticates with the provider
3. **Callback**: Provider redirects back with authorization code
4. **Token Exchange**: Client exchanges code for tokens (ID token + refresh token)
5. **Session**: Server validates ID token and creates session cookie

### Client-Side OIDC

Both web and Android clients implement client-side OIDC authentication:

```typescript
// Web OIDC flow
1. Client initiates OIDC with authorization code + PKCE
2. User authenticates with OIDC provider
3. Client receives authorization code, exchanges for tokens
4. Client stores tokens locally (localStorage for web)
5. Client sends ID token in Authorization header
6. On 401, client refreshes tokens and retries
```

### Token Management

#### ID Token
- Sent in `Authorization` header for API requests
- Validated by server against OIDC provider's JWKS
- Contains user identity claims (sub, email, name)

#### Refresh Token
- Used to obtain new ID tokens when expired
- Stored securely by the client
- Automatically used on 401 responses

#### Session Cookie
- HTTP-only cookie for WebSocket authentication
- Contains RSA-signed session token
- Set after OIDC authentication completes

## Password-Based Authentication (Simple Auth)

Pezzottify includes a simple password-based authentication system for environments where OIDC is not available.

### How It Works

1. **Admin creates user** via cli-auth tool
2. **Admin sets password** for the user
3. **User requests auth challenge** via `GET /v1/auth/challenge`
4. **User submits password response** via `POST /v1/auth/challenge`
5. **Server returns auth token** on success
6. **User uses auth token** in API requests

### Setting Up Password Auth

#### Create Users and Passwords

Use the `cli-auth` tool to manage users:

```bash
# Build the CLI tool
cargo build --release --bin cli-auth

# Start the interactive CLI
./target/release/cli-auth --db-dir /path/to/db-dir

# In the CLI:
> add-user admin                    # Create user
> add-login admin password123       # Set password
> add-role admin Admin              # Assign admin role

> add-user john                     # Create another user
> add-login john mypassword456      # Set password
> add-role john Regular             # Assign regular role
```

#### Password Auth Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/v1/auth/challenge` | Get authentication challenge (salt, etc.) |
| POST | `/v1/auth/challenge` | Submit password response, receive auth token |

#### Challenge Request

```bash
GET /v1/auth/challenge
```

Response:
```json
{
  "salt": "base64-encoded-salt",
  "iterations": 10000,
  "memory": 65536,
  "parallelism": 1
}
```

#### Submit Response

```bash
POST /v1/auth/challenge
Content-Type: application/json

{
  "username": "admin",
  "response": "base64-encoded-argon2-response"
}
```

Response (success):
```json
{
  "token": "auth-token-value",
  "expires_in": 86400
}
```

#### Using the Auth Token

Include the token in API requests:

```bash
# Via Authorization header
curl -H "Authorization: Bearer <token>" https://server/v1/content/albums

# Or via X-Auth-Token header
curl -H "X-Auth-Token: <token>" https://server/v1/content/albums
```

### CLI Auth Tool Commands

| Command | Description |
|---------|-------------|
| `add-user <handle>` | Create a new user |
| `show <handle>` | Show user information |
| `user-handles` | List all user handles |
| `add-login <handle> <password>` | Set initial password |
| `update-login <handle> <password>` | Change password |
| `delete-login <handle>` | Remove password authentication |
| `check-password <handle> <password>` | Verify password |
| `list-roles` | List available roles |
| `add-role <handle> <role>` | Add role to user |
| `remove-role <handle> <role>` | Remove role from user |

### Disabling Password Auth

For production environments using OIDC, password authentication can be disabled:

```toml
[oidc]
disable_password_auth = true
```

## Server-Side Validation

```rust
// Token validation flow
1. Extract Authorization header or X-Auth-Token header
2. Try OIDC token validation first
3. If OIDC fails, try simple auth token validation
4. Extract user identifier from validated token
5. Create or retrieve session
```

## Configuration

### Required OIDC Settings

| Setting | Description |
|---------|-------------|
| `VITE_OIDC_AUTHORITY` | OIDC provider URL |
| `VITE_OIDC_CLIENT_ID` | Client ID registered with provider |
| `VITE_OIDC_REDIRECT_URI` | Callback URL after auth |

### Optional Settings

| Setting | Default | Description |
|---------|---------|-------------|
| `VITE_OIDC_SCOPE` | `openid profile email offline_access` | OAuth scopes |
| `VITE_OIDC_REDIRECT_URI` | `{origin}/auth/callback` | Callback URL |

## Supported OIDC Providers

Pezzottify works with any OIDC-compliant provider including:

- Auth0
- Keycloak
- Google Identity Platform
- Azure Active Directory
- Authentik
- Any self-hosted OIDC server

## Session Management

### Session Lifetime
- Sessions persist until logout or token expiration
- Auth tokens are valid for 24 hours by default (configurable)
- Refresh tokens enable long-lived sessions
- Server tracks active sessions per user

### Device Tracking
- Each login creates a new device entry
- Maximum 50 devices per user
- Device info: type, name, OS, last used

### Logout
- Clears session on server
- Revokes tokens on OIDC provider (if supported)
- Removes device entry
