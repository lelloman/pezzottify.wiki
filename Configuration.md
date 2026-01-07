# Configuration

Pezzottify can be configured via command-line arguments, environment variables, and configuration files.

## Server Configuration

### Command-Line Arguments

```bash
cargo run -- --db-dir /path/to/db --media-path /path/to/media --port 3001
```

| Argument | Default | Description |
|----------|---------|-------------|
| `--config` | - | Path to TOML config file |
| `--db-dir` | - | Database directory |
| `--media-path` | db-dir | Media files directory |
| `--port` | 3001 | HTTP server port |
| `--metrics-port` | 9091 | Prometheus metrics port |
| `--logging-level` | path | Log level (off, path, method, debug) |
| `--content-cache-age-sec` | 3600 | Cache duration for static content |
| `--frontend-dir-path` | - | Serve static frontend files |
| `--downloader-url` | - | External downloader service URL |
| `--downloader-timeout-sec` | 300 | Downloader timeout |
| `--event-retention-days` | 30 | Days to retain sync events |
| `--prune-interval-hours` | 24 | Hours between pruning runs |

### Configuration File

Create `config.toml` in the catalog-server directory:

```toml
[server]
host = "0.0.0.0"
port = 3001
metrics_port = 9091
logging_level = "path"
content_cache_age_sec = 3600

[paths]
db_dir = "./data"
media_path = "./data/media"

[downloader]
url = "http://localhost:8080"
timeout_sec = 300

[jobs]
event_retention_days = 30
prune_interval_hours = 24

[rate_limits]
# Per-endpoint rate limits (requests per minute)
search = 60
stream = 120
default = 100
```

### Environment Variables

| Variable | Description |
|----------|-------------|
| `PEZZOTTIFY_DB_DIR` | Database directory |
| `PEZZOTTIFY_MEDIA_PATH` | Media files path |
| `PEZZOTTIFY_PORT` | Server port |
| `PEZZOTTIFY_OIDC_AUTHORITY` | OIDC provider URL |

## Web Frontend Configuration

Environment variables in `web/.env.local`:

| Variable | Required | Description |
|----------|----------|-------------|
| `VITE_OIDC_AUTHORITY` | Yes | OIDC provider URL |
| `VITE_OIDC_CLIENT_ID` | Yes | Client ID |
| `VITE_OIDC_REDIRECT_URI` | No | Callback URL |
| `VITE_OIDC_SCOPE` | No | OAuth scopes |

### Debug Configuration

Access via `window.config` in browser console:
- `blockHttpCache`: Block browser cache
- `disableContextMenu`: Disable right-click

## Android App Configuration

### OIDC Settings

Configure in app settings:
- Authority URL
- Client ID
- Redirect URI

### Build Configuration

Configure in `android/local.properties`:
```properties
sdk.dir=/path/to/android-sdk
```

## Rate Limiting

Configure per-endpoint rate limits in config.toml:

```toml
[rate_limits]
search = 60        # 60 requests per minute
stream = 120       # 120 requests per minute
default = 100      # Default for other endpoints
```

Rate limit status returned in response headers:
- `X-RateLimit-Limit`
- `X-RateLimit-Remaining`
- `X-RateLimit-Reset`

## HTTP Caching

Configure cache duration for static content:

```toml
[server]
content_cache_age_sec = 3600  # 1 hour
```

Cache headers:
- `Cache-Control: public, max-age=3600`
- `ETag` for conditional requests

## Database Settings

### SQLite pragmas

```toml
[database]
# SQLite journal mode (wal, delete, truncate)
journal_mode = "wal"

# Busy timeout (milliseconds)
busy_timeout = 5000
```

### Search Index Cache

Configure search database cache size:

```toml
[search]
cache_size = 10000  # Number of pages
```

## OIDC Provider Configuration

Configure your OIDC provider with:

1. **Client ID**: Registered application ID
2. **Client Secret** (if required)
3. **Redirect URI**: `https://your-server/auth/callback`
4. **Scopes**: `openid profile email offline_access`

### Supported Providers

- Auth0
- Keycloak
- Google Identity Platform
- Azure AD
- Authentik
- Any OIDC-compliant provider

## Production Settings

For production deployment, consider:

```toml
[server]
host = "127.0.0.1"      # Bind to localhost for reverse proxy
port = 3001
logging_level = "path"  # Reduce log verbosity

[security]
# HTTPS is handled by reverse proxy
```

Use a reverse proxy (nginx, Traefik, Caddy) for:
- TLS/HTTPS termination
- Rate limiting
- Caching
- Load balancing
