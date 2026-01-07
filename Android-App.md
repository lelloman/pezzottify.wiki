# Android App

The Pezzottify Android app is a native music streaming application built with modern Android development practices.

## Technology Stack

- **Language**: Kotlin
- **UI Framework**: Jetpack Compose with Material 3
- **Dependency Injection**: Hilt (Dagger)
- **Networking**: Retrofit + OkHttp
- **Local Storage**: Room Database
- **Asynchronous**: Kotlin Coroutines + Flow
- **Audio Playback**: ExoPlayer (Media3)
- **Architecture**: Clean Architecture with multi-module

## Features

- Browse music catalog (artists, albums, tracks)
- Audio playback with full controls
- Search with filters
- User authentication (OIDC)
- Playlist management
- Like/favorite content with sync
- Artist and album detail views
- Popular content discovery
- Listening history tracking
- Recently viewed content
- Search history
- Real-time sync via WebSocket
- Offline support with background sync
- AI assistant module (in development)

## Module Structure

```
android/
├── app/                    # Main application module
├── simple-ai-assistant/    # Reusable AI chat module (future)
├── domain/                 # Business logic layer
├── data/                   # Data sources
├── ui/                     # Compose UI components
├── remoteapi/              # API client
├── player/                 # Audio playback logic
├── localdata/              # Local database (Room)
├── logger/                 # Logging infrastructure
└── debuginterface/         # Debug tools
```

### Domain Layer

Contains business logic, use cases, and domain models:

**Use Cases:**
- Authentication: `PerformLogin`, `PerformLogout`, `IsLoggedIn`
- Content: `PerformSearch`, `GetPopularContent`, `InitializeApp`
- User data: `LogViewedContent`, `GetRecentlyViewed`, `LogSearchHistory`
- User content: `ToggleLike`, `GetLikedState`
- Settings: `UpdateExternalSearchSetting`

**Domain Models:**
- `Artist`, `Album`, `Track`
- `AuthState`, `PopularContent`
- `ViewedContent`, `LikedContent`, `ListeningEvent`

**Store Interfaces:**
- `RemoteApiClient`, `StaticsStore`, `AuthStore`
- `UserDataStore`, `UserContentStore`, `ConfigStore`
- `ListeningEventStore`, `UserSettingsStore`
- `SyncStateStore`, `PermissionsStore`

### Data Layer

**remoteapi/**
- Retrofit-based API client
- Response model mapping
- Configurable host URL

**localdata/**
- Room database
- Encrypted preferences
- Cache management

### UI Layer

**ui/**
- Compose screen composables
- Material 3 theming
- Navigation with Compose Navigation
- ViewModel state management

### Player Module

**player/**
- `PezzottifyPlayer`: Main player interface
- `PlatformPlayer`: ExoPlayer wrapper
- `ControlsAndStatePlayer`: Playback controls
- Audio focus handling
- Media session support

### Sync System

**domain/sync/**
- `SyncManager`: Orchestrates synchronizers
- `BaseSynchronizer`: Synchronizer base class
- `UserContentSynchronizer`: Likes, playlists
- `ListeningEventSynchronizer`: Listening events
- `UserSettingsSynchronizer`: Settings sync
- `StaticsSynchronizer`: Static data sync
- `SyncWebSocketHandler`: WebSocket connection

## Configuration

### OIDC Settings

Configure in app settings or via `HostUrlProvider`:
- OIDC Authority URL
- Client ID
- Redirect URI

### Build Configuration

```kotlin
// build.gradle.kts
android {
    defaultConfig {
        applicationId = "com.pezzottify"
        versionCode = 1
        versionName = "0.1.0"
    }
}
```

## Development

### Build Debug APK

```bash
cd android
./gradlew assembleDebug
```

### Run Tests

```bash
./gradlew test
```

### Run Integration Tests

```bash
./run-integration-tests.sh
```

Requires Docker (spins up test catalog-server)

### Build Release APK

```bash
./gradlew assembleRelease
```

## Architecture

The app follows Clean Architecture principles:

```
┌─────────────────────────────────┐
│           UI Layer              │
│   (Compose Screens, ViewModels) │
├─────────────────────────────────┤
│         Domain Layer            │
│    (Use Cases, Domain Models)   │
├─────────────────────────────────┤
│          Data Layer             │
│  (Repositories, Data Sources)   │
├─────────────────────────────────┤
│        Remote/Local Data        │
│    (API, Room, Preferences)     │
└─────────────────────────────────┘
```

Dependencies flow inward from outer layers to core domain layer.

## Authentication

The app uses OIDC for authentication:

1. User initiates login
2. Browser opens for OIDC provider
3. After auth, app receives tokens
4. Tokens stored in encrypted prefs
5. Used for API requests
6. Automatic refresh on expiry

## Audio Playback

ExoPlayer (Media3) handles audio playback:

```kotlin
// Play a track
player.play(trackUrl)

// Controls
player.pause()
player.seekTo(position)
player.setVolume(volume)
```

### Features

- Background playback
- Media notification
- Media session
- Audio focus handling
- Headset controls

## Sync

Real-time synchronization via WebSocket:

- Automatic connection on login
- Event-based updates
- Offline support with queue
- Background sync

## Known Limitations

- Album and artist image loading (in progress)
- Full player screen (in progress)
- Memory pressure handling (in progress)
- Offline logout queue (in progress)

See [CLAUDE.md](../pezzottify/CLAUDE.md#known-todos-and-future-work) for details.
