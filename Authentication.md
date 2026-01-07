# Authentication

Pezzottify uses OpenID Connect (OIDC) for secure, standards-based authentication.

## OIDC Authentication Flow

1. **Initiation**: Client redirects user to OIDC provider
2. **Authentication**: User authenticates with the provider
3. **Callback**: Provider redirects back with authorization code
4. **Token Exchange**: Client exchanges code for tokens (ID token + refresh token)
5. **Session**: Server validates ID token and creates session cookie

## Client-Side OIDC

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

## Token Management

### ID Token
- Sent in `Authorization` header for API requests
- Validated by server against OIDC provider's JWKS
- Contains user identity claims (sub, email, name)

### Refresh Token
- Used to obtain new ID tokens when expired
- Stored securely by the client
- Automatically used on 401 responses

### Session Cookie
- HTTP-only cookie for WebSocket authentication
- Contains RSA-signed session token
- Set after OIDC authentication completes

## Server-Side Validation

```rust
// Token validation flow
1. Extract Authorization header
2. Validate JWT signature with RSA public key
3. Verify claims (issuer, audience, expiration)
4. Extract user identifier from claims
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
