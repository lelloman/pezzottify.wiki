# Features

Pezzottify is a self-hosted music streaming platform with a focus on privacy, performance, and multi-device synchronization.

## Catalog Scale

Pezzottify is designed to handle **massive catalogs** - potentially the entire Spotify catalog as released by Anna's archive. This includes:

- **100M+ Artists**
- **500M+ Albums**
- **400M+ Tracks**
- **All metadata**: Genres, release dates, artist relationships, labels, and more

### Lazy Enrichment

The server uses a **lazy enrichment** model for efficiency:

1. **Base Data**: The catalog database contains all essential metadata from the start
2. **Search Index**: Built on-demand - items are indexed only when users search for them
3. **Popularity Scores**: Calculated progressively as users interact with content
4. **Screen Impressions**: When users browse artists/albums/tracks, the system:
   - Records impression data for popularity scoring
   - Triggers search index population for that content
   - Builds related metadata caches

This approach means:
- Fast initial startup (no massive index building)
- Scalable to any catalog size
- Performance improves as users explore the library

## Core Features

### Music Catalog
- **Artist Management**: Browse artists with metadata including genres, activity periods, and related artists
- **Album Organization**: Albums with multiple artists, release dates, labels, and cover art
- **Track Details**: Full track metadata including duration, track/disc numbers, and artist roles
- **Genre Tagging**: Organize content by genres for easier discovery
- **Audio Fingerprinting**: Content identification and similarity search (future)

### Audio Streaming
- **High-Quality Playback**: Stream audio in original quality (FLAC, MP3, etc.)
- **Efficient Range Requests**: HTTP byte-range streaming for instant seeking
- **Multi-Format Support**: Handles any audio format your browser/device supports
- **Continuous Playback**: Gapless playback within albums

### User Features
- **Playlists**: Create, edit, and manage custom playlists
- **Liked Content**: Favorite artists, albums, and tracks
- **Listening History**: Track your listening activity
- **Search History**: Quick access to past searches
- **Recently Viewed**: Jump back to content you browsed

### Search
- **Full-Text Search**: Search across artists, albums, and tracks simultaneously
- **Typo Tolerance**: Levenshtein distance matching for misspelled queries
- **Smart Ranking**: Results ordered by relevance and popularity
- **Filter Support**: Filter results by content type
- **Lazy Indexing**: Items indexed on-demand as users search

### Real-Time Synchronization
- **Multi-Device Sync**: Your likes, playlists, and settings sync across all devices
- **WebSocket Updates**: Instant updates when data changes on any device
- **Offline Support**: Catches up on missed changes when reconnecting
- **Conflict Resolution**: Server-authoritative event ordering

### AI Assistant
- **Natural Language Queries**: Search and manage your catalog using chat
- **Multi-Provider Support**: Works with Anthropic, OpenAI, Google, Ollama, and OpenRouter
- **Catalog Tools**: Assistant can search, browse, and manage your music
- **Context-Aware**: Understands your library and preferences

### Download Manager
- **Queue-Based Downloads**: Request content from external music providers
- **Progress Tracking**: Monitor download status and retry failed items
- **Audit Logging**: Full audit trail of download operations
- **Integrity Checking**: Automatic detection of missing or corrupted content

## Platform Support

### Web Frontend
- Modern Vue 3 application
- Responsive design for desktop and mobile browsers
- OIDC authentication
- Right-click context menus
- AI chat assistant

### Android App
- Native Kotlin application with Jetpack Compose
- ExoPlayer (Media3) for audio playback
- Offline support with background sync
- Memory pressure management
- AI assistant module (in development)

## Administration

### User Management
- Role-based access (Admin, Regular)
- Device tracking and limits (up to 50 devices per user)
- Permission management

### Catalog Management
- Full CRUD operations for artists, albums, tracks, and images
- Bulk import capabilities
- Integrity scanning and repair

### Monitoring
- Prometheus metrics endpoint
- Bandwidth and listening analytics
- Job history and status
- Audit logging

## Privacy & Security

### Self-Hosted
- Your music stays on your server
- No external streaming service dependencies
- Complete control over your data

### Authentication
- OIDC (OpenID Connect) integration
- Password-based authentication with Argon2 hashing
- Secure token-based sessions
- RSA-signed tokens
- Automatic token refresh

### Rate Limiting
- Per-endpoint rate limits
- Abuse prevention
- Configurable thresholds
