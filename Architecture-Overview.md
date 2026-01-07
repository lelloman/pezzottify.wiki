# Architecture Overview

## System Architecture

Pezzottify follows a client-server architecture with three main components:

```
┌─────────────┐     ┌─────────────┐
│   Android   │     │     Web     │
│     App     │     │  Frontend   │
└──────┬──────┘     └──────┬──────┘
       │                   │
       └─────────┬─────────┘
                 │ HTTP/WebSocket
                 ▼
        ┌────────────────┐
        │ Catalog Server │
        │     (Rust)     │
        └───────┬────────┘
                │
       ┌────────┴────────┐
       ▼                 ▼
┌─────────────┐   ┌─────────────┐
│   SQLite    │   │   Media     │
│  Databases  │   │   Files     │
└─────────────┘   └─────────────┘
```

## Components

### Catalog Server (Rust)

The backend server handles all business logic, data persistence, and API delivery.

**Core Modules:**
- `catalog_store/`: SQLite-backed catalog management with CRUD operations
- `user/`: Authentication, authorization, and session management
- `server/`: Axum HTTP server with middleware layers
- `search/`: Full-text search using SQLite FTS5
- `background_jobs/`: Scheduled task system
- `download_manager/`: Queue-based content acquisition
- `websocket/`: Real-time update support

**Key Technologies:**
- Rust with Axum web framework
- SQLite for data storage
- RSA-signed JWT tokens for authentication
- Prometheus metrics on port 9091

### Web Frontend (Vue 3)

The web client provides a full-featured music streaming interface.

**Key Technologies:**
- Vue 3 with Composition API
- Pinia for state management
- Vue Router for navigation
- Axios for HTTP requests
- Howler.js for audio playback
- OIDC client for authentication

**Store Modules:**
- `auth.js`: Authentication state
- `player.js`: Audio playback state
- `remote.js`: API communication
- `user.js`: User data and preferences
- `sync.js`: Multi-device synchronization
- `chat.js`: AI assistant state

### Android App (Kotlin)

A native Android application with Jetpack Compose UI.

**Key Technologies:**
- Kotlin with Jetpack Compose
- Hilt for dependency injection
- Room for local database
- Retrofit for API communication
- ExoPlayer (Media3) for audio playback

**Module Structure:**
- `domain/`: Business logic and use cases
- `data/`: Data sources and repositories
- `ui/`: Compose UI components
- `remoteapi/`: Server API client
- `player/`: Audio playback logic

## Data Flow

### Request Flow

1. Client sends HTTP request with authentication token
2. Server middleware validates token and permissions
3. Request reaches handler for processing
4. Data fetched from SQLite or filesystem
5. Response returned to client

### Sync Flow

1. Client connects via WebSocket
2. Server assigns sequence number
3. Client data changes trigger events
4. Server broadcasts events to connected clients
5. Clients apply updates locally

## Databases

### Catalog Database (`catalog.db`)
- Artists, albums, tracks, images
- Search index (FTS5)
- Item popularity scores

### User Database (`user.db`)
- Users, roles, permissions
- Devices
- Playlists and likes
- Listening history
- Sync events (append-only log)

### Server Database (`server.db`)
- Background job history
- Changelog batches
- Audit logs

## Media Storage

Media files are stored in a structured directory:

```
<media-path>/
├── albums/
│   └── <album-id>/
│       ├── 01-track.mp3
│       └── 02-track.flac
└── images/
    └── <image-id>
```

## Authentication Flow

```
┌─────────┐     ┌─────────────┐     ┌──────────────┐     ┌─────────────┐
│  Client │────►│ OIDC Provider│────►│    Client    │────►│   Server    │
└─────────┘     └─────────────┘     └──────────────┘     └─────────────┘
                                          │                    │
                                          ▼                    ▼
                                   Store tokens          Validate session
                                   locally               cookie
```

## Monitoring

The server exposes Prometheus metrics at `/metrics` on port 9091:

- HTTP request counts and latencies
- Authentication attempts
- Rate limit violations
- Database query performance
- Active sessions and memory usage

For the full monitoring stack, see the [homelab](https://github.com/lelloman/homelab) repository.
