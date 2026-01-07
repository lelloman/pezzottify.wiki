# WebSocket & Real-Time Sync

Pezzottify keeps user data synchronized across all connected devices using WebSocket connections and an append-only event log.

## Connection

### Connect to WebSocket

```javascript
const ws = new WebSocket('wss://your-server/v1/ws');
```

### Authentication

WebSocket connections authenticate via the session cookie set during OIDC login. Ensure the cookie is sent with the connection request.

### Connection Events

| Event | Description |
|-------|-------------|
| `open` | WebSocket connection established |
| `message` | Sync event received |
| `close` | Connection closed |
| `error` | Connection error |

## Sync Events

### Event Types

| Type | Description |
|------|-------------|
| `connected` | Connection established, includes sequence number |
| `content_liked` | User liked content |
| `content_unliked` | User unliked content |
| `setting_changed` | User preference changed |
| `playlist_created` | New playlist created |
| `playlist_renamed` | Playlist name changed |
| `playlist_deleted` | Playlist removed |
| `playlist_tracks_updated` | Tracks added/removed/reordered |
| `permission_granted` | Permission added (admin) |
| `permission_revoked` | Permission removed (admin) |
| `permissions_reset` | All permissions reset (admin) |

### Message Format

```json
{
  "type": "event_type",
  "sequence": 123,
  "timestamp": "2024-01-01T00:00:00Z",
  "data": {
    // Event-specific data
  }
}
```

## How Sync Works

1. **Initial Connection**
   - Client connects via WebSocket
   - Server assigns a sequence number
   - Client receives all events from sequence 0

2. **Data Changes**
   - Any device makes a change (like, playlist, setting)
   - Server records the event in the append-only log
   - Server broadcasts the event to all connected clients

3. **Reconnection**
   - Client disconnects (network issue, app closed)
   - Client reconnects later
   - Client requests events since last known sequence
   - Server sends missed events
   - Client applies all events to local state

## Event Log

The event log is an append-only table:

```sql
CREATE TABLE sync_events (
    id INTEGER PRIMARY KEY,
    user_id INTEGER NOT NULL,
    sequence INTEGER NOT NULL,
    event_type TEXT NOT NULL,
    event_data TEXT NOT NULL,
    created_at INTEGER NOT NULL
);
```

### Event Log Properties
- **Sequence numbers**: Monotonically increasing per user
- **Retention**: Configurable (default: 30 days)
- **Pruning**: Old events removed by background job

## Synced Data

### What Syncs
- Liked/unliked artists, albums, tracks
- Playlists (create, rename, delete, track changes)
- User settings
- Permission changes (admin actions)

### What Doesn't Sync
- Listening history (stored locally per device)
- Search history (stored locally)
- Cache data
- Playback state (handled separately)

## Client Implementation

### Handling Events

```javascript
ws.onmessage = (event) => {
    const msg = JSON.parse(event.data);

    switch (msg.type) {
        case 'connected':
            console.log('Connected with sequence:', msg.sequence);
            break;
        case 'content_liked':
            updateLikeStatus(msg.data);
            break;
        case 'playlist_updated':
            updatePlaylist(msg.data);
            break;
        // Handle other event types...
    }
};
```

### Handling Reconnection

```javascript
let lastSequence = 0;

ws.onclose = () => {
    // Attempt reconnection
    setTimeout(connect, 1000);
};

function connect() {
    const ws = new WebSocket('wss://server/v1/ws');

    ws.onopen = () => {
        // Request missed events
        ws.send(JSON.stringify({
            type: 'sync',
            last_sequence: lastSequence
        }));
    };
}
```

## Performance Considerations

- **Connection limits**: Each user can have multiple connections
- **Event size**: Keep event data minimal
- **Burst handling**: Multiple rapid changes are broadcast individually
- **Offline handling**: Events are stored for later delivery
