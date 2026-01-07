# Web Frontend

The Pezzottify web frontend is a modern Vue 3 application for streaming music from your server.

## Technology Stack

- **Framework**: Vue 3 with Composition API
- **Build Tool**: Vite
- **State Management**: Pinia
- **Routing**: Vue Router
- **HTTP Client**: Axios
- **Audio**: Howler.js
- **Authentication**: oidc-client-ts

## Features

- Music catalog browsing (artists, albums, tracks)
- Audio playback with full controls
- Full-text search
- Playlists and favorites
- Real-time sync via WebSocket
- AI chat assistant
- Responsive design
- Dark mode support

## Project Structure

```
web/
├── src/
│   ├── components/
│   │   ├── chat/           # AI chat components
│   │   ├── common/         # Reusable UI components
│   │   ├── content/        # Content display
│   │   ├── icons/          # Icon components
│   │   └── search/         # Search components
│   ├── router/             # Vue Router configuration
│   ├── services/
│   │   ├── api.js          # API communication
│   │   ├── oidc.js         # OIDC authentication
│   │   ├── websocket.js    # WebSocket connection
│   │   └── llm/            # LLM providers
│   ├── store/
│   │   ├── auth.js         # Authentication state
│   │   ├── player.js       # Audio playback state
│   │   ├── remote.js       # API communication
│   │   ├── sync.js         # Real-time sync state
│   │   └── user.js         # User data
│   └── views/
│       ├── HomeView.vue
│       ├── LoginView.vue
│       └── AdminView.vue
├── public/
├── package.json
└── vite.config.js
```

## Configuration

### Environment Variables

Copy `.env.example` to `.env.local`:

```bash
cp .env.example .env.local
```

| Variable | Required | Description |
|----------|----------|-------------|
| `VITE_OIDC_AUTHORITY` | Yes | OIDC provider URL |
| `VITE_OIDC_CLIENT_ID` | Yes | Client ID |
| `VITE_OIDC_REDIRECT_URI` | No | Callback URL |
| `VITE_OIDC_SCOPE` | No | OAuth scopes |

### Debug Configuration

Access debug settings via `window.config`:
- `blockHttpCache`: Block browser cache for development
- `disableContextMenu`: Disable right-click menus

## Development

### Install Dependencies

```bash
cd web
npm install
```

### Start Development Server

```bash
npm run dev
```

Access at http://localhost:5173

### Build for Production

```bash
npm run build
```

Output in `dist/` directory.

### Preview Production Build

```bash
npm run preview
```

### Lint and Format

```bash
npm run lint      # Run ESLint
npm run format    # Format with Prettier
```

## Authentication Flow

1. User clicks "Sign in"
2. Browser redirects to OIDC provider
3. After auth, provider redirects to `/auth/callback`
4. App exchanges code for tokens
5. Tokens stored in localStorage
6. Tokens used for API requests
7. Automatic refresh on 401

## State Management

### Pinia Stores

| Store | Purpose |
|-------|---------|
| `authStore` | Authentication state and OIDC |
| `playerStore` | Audio playback (Howler.js) |
| `remoteStore` | API communication (Axios) |
| `userStore` | User playlists and likes |
| `syncStore` | WebSocket sync events |
| `chatStore` | AI assistant state |

### Store Initialization

Stores are initialized before the router to ensure authentication state is ready.

## Audio Playback

Audio is managed via Howler.js:

```javascript
// Play a track
playerStore.play(trackUrl);

// Control playback
playerStore.pause();
playerStore.resume();
playerStore.seek(position);
```

### Playback State

- `isPlaying`: Boolean
- `currentTrack`: Track object
- `currentTime`: Current position (seconds)
- `duration`: Track duration (seconds)
- `volume`: Volume level (0-1)

## WebSocket Integration

The sync store manages WebSocket connection:

```javascript
// Connect
syncStore.connect();

// Listen for events
syncStore.on('content_liked', (data) => {
    // Handle like event
});
```

## AI Chat Assistant

The web includes an AI chat assistant with multi-provider support:

- Anthropic
- OpenAI
- Google
- Ollama
- OpenRouter

Configure via the chat settings panel.

## Routing

All content routes require authentication:

```javascript
const routes = [
    { path: '/search/:query?', component: SearchView },
    { path: '/album/:albumId', component: AlbumView },
    { path: '/artist/:artistId', component: ArtistView },
    { path: '/playlist/:playlistId', component: PlaylistView },
    { path: '/settings', component: SettingsView },
    { path: '/admin/:path*', component: AdminView, meta: { admin: true } }
];
```

## Component Library

### Common Components

- Buttons, inputs, dialogs
- Context menus (right-click)
- Loading states
- Error displays

### Content Components

- Artist cards and detail views
- Album cards and detail views
- Track lists with play controls
- Playlist displays

### Search Components

- Search bar with autocomplete
- Filter controls
- Result lists
- Empty states

## Known Limitations

See [CLAUDE.md](../pezzottify/CLAUDE.md#known-todos-and-future-work) for ongoing work.
