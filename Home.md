# Pezzottify

A self-hosted music streaming platform with a Rust backend, Vue 3 web frontend, and Android app.

## Quick Links

- [Getting Started](Getting-Started) - Installation and setup
- [Features](Features) - Complete feature list
- [Architecture](Architecture-Overview) - System architecture
- [API Reference](API-Reference) - REST API documentation
- [FAQ](FAQ) - Common questions

## What is Pezzottify?

Pezzottify is a self-hosted music streaming platform that puts your privacy first. Stream your personal music collection from your own server to any device - web browser or Android.

## Components

| Component | Description | Tech Stack |
|-----------|-------------|------------|
| **catalog-server** | Backend API server | Rust, Axum, SQLite |
| **web** | Web frontend | Vue 3, Vite, Pinia |
| **android** | Mobile app | Kotlin, Jetpack Compose |

## Key Features

- Stream music from your personal collection
- User authentication with OIDC
- Role-based permissions (Admin, Regular)
- Playlists and liked content
- Full-text search across artists, albums, and tracks
- Real-time sync across devices via WebSocket
- AI assistant with multi-provider LLM support
- Download manager for content acquisition
- Monitoring with Prometheus metrics

## Architecture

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

## License

Apache License 2.0 - See the [LICENSE](LICENSE) file for details.
