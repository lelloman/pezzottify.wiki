# Catalog Server

The Pezzottify catalog server is a high-performance Rust backend that handles music catalog management, authentication, audio streaming, and search.

## Overview

**Key Responsibilities:**
- Music catalog CRUD operations
- User authentication and authorization
- Audio file streaming with range requests
- Full-text search across catalog
- Real-time sync via WebSocket
- Background job scheduling
- Download manager coordination

## Running the Server

### Using Config File

```bash
cd catalog-server
cargo run -- --config ./config.toml
```

### Using CLI Arguments

```bash
cargo run -- --db-dir /path/to/db-dir --media-path /path/to/media --port 3001
```

## Command-Line Arguments

| Argument | Default | Description |
|----------|---------|-------------|
| `--config <PATH>` | - | Path to TOML config file |
| `--db-dir <PATH>` | - | Directory containing database files |
| `--media-path <PATH>` | db-dir | Path to media files |
| `--port <PORT>` | 3001 | Server port |
| `--metrics-port <PORT>` | 9091 | Prometheus metrics port |
| `--logging-level <LEVEL>` | path | Request logging level |
| `--content-cache-age-sec <SEC>` | 3600 | HTTP cache duration |
| `--frontend-dir-path <PATH>` | - | Serve static frontend files |
| `--downloader-url <URL>` | - | External downloader service URL |
| `--downloader-timeout-sec <SEC>` | 300 | Downloader request timeout |
| `--event-retention-days <DAYS>` | 30 | Sync event retention |
| `--prune-interval-hours <HOURS>` | 24 | Pruning job interval |

### Logging Levels

| Level | Description |
|-------|-------------|
| `off` | No request logging |
| `path` | Log request paths |
| `method` | Log method and path |
| `debug` | Log full request/response |

## Build Features

### Fast Build

```bash
cargo build --features fast
```

Skips expensive integrity checks for faster compilation.

### Slowdown Layer

```bash
cargo build --features slowdown
```

Adds a middleware layer that artificially slows requests for testing.

## Configuration File

Example `config.toml`:

```toml
[server]
host = "0.0.0.0"
port = 3001
metrics_port = 9091

[paths]
db_dir = "./data"
media_path = "./data/media"

[logging]
level = "path"
content_cache_age_sec = 3600

[downloader]
url = "http://localhost:8080"
timeout_sec = 300

[jobs]
event_retention_days = 30
prune_interval_hours = 24
```

## Architecture

### Core Modules

**catalog_store/**
- `SqliteCatalogStore`: Main catalog implementation
- `CatalogStore`: Abstract interface
- Transactional writes with validation

**user/**
- `SqliteUserStore`: User persistence
- `UserManager`: Authentication with Argon2
- `permissions.rs`: Role-based access
- `auth.rs`: Token-based auth with RSA signing

**server/**
- Axum HTTP server
- `session.rs`: Session management
- `stream_track.rs`: Audio streaming
- `search.rs`: Search API routes
- `http_layers/`: Middleware (logging, caching, rate limiting)

**search/**
- `Fts5LevenshteinSearchVault`: FTS5 with typo correction
- `streaming/`: Search pipeline with enrichment

**background_jobs/**
- `JobScheduler`: Task scheduling
- `PopularContentJob`: Popularity scoring
- `IntegrityWatchdogJob`: Catalog integrity
- `AuditLogCleanupJob`: Log cleanup

**download_manager/**
- `DownloadManager`: Content acquisition
- `QueueProcessor`: Background downloads
- `AuditLogger`: Audit trail

## API Endpoints

See [API Reference](API-Reference) for complete endpoint documentation.

## Monitoring

The server exposes Prometheus metrics at `/metrics` on the metrics port (default 9091).

### Available Metrics

- HTTP request counts and latencies
- Authentication attempts (success/failure)
- Rate limit violations
- Database query performance
- Active sessions
- Memory usage
- Job run counts and durations

## Testing

```bash
cd catalog-server
cargo test
```

### Run Specific Test

```bash
cargo test <test_name>
```

## Additional Binaries

### CLI Auth Tool

```bash
cargo run --bin cli-auth -- --help
```

## Docker

### Build Docker Image

```bash
cd pezzottify
./build-docker.sh catalog-server
```

### Run with Docker Compose

```bash
docker compose up --build catalog-server
```

The build script automatically detects git hash and version info for the image.
