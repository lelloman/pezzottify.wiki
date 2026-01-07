# Database Schema

Pezzottify uses SQLite for all data persistence. There are three database files:

- `catalog.db`: Music catalog metadata
- `user.db`: User data and sync events
- `server.db`: Server state and jobs

## Catalog Database (`catalog.db`)

### Artists

```sql
CREATE TABLE artists (
    id TEXT PRIMARY KEY,
    name TEXT NOT NULL,
    sort_name TEXT,
    genres TEXT,           -- JSON array
    start_year INTEGER,
    end_year INTEGER,
    created_at INTEGER,
    updated_at INTEGER
);

CREATE INDEX idx_artists_name ON artists(name);
CREATE INDEX idx_artists_sort_name ON artists(sort_name);
```

### Albums

```sql
CREATE TABLE albums (
    id TEXT PRIMARY KEY,
    title TEXT NOT NULL,
    original_title TEXT,
    release_year INTEGER,
    release_month INTEGER,
    release_day INTEGER,
    label TEXT,
    genres TEXT,           -- JSON array
    artist_id TEXT,        -- Primary artist
    cover_image_id TEXT,
    created_at INTEGER,
    updated_at INTEGER,
    FOREIGN KEY (artist_id) REFERENCES artists(id)
);

CREATE INDEX idx_albums_title ON albums(title);
CREATE INDEX idx_albums_artist ON albums(artist_id);
CREATE INDEX idx_albums_release ON albums(release_year, release_month, release_day);
```

### Tracks

```sql
CREATE TABLE tracks (
    id TEXT PRIMARY KEY,
    title TEXT NOT NULL,
    original_title TEXT,
    album_id TEXT NOT NULL,
    duration INTEGER,      -- In seconds
    track_number INTEGER,
    disc_number INTEGER,
    file_path TEXT,
    genres TEXT,           -- JSON array
    language TEXT,
    created_at INTEGER,
    updated_at INTEGER,
    FOREIGN KEY (album_id) REFERENCES albums(id)
);

CREATE INDEX idx_tracks_album ON tracks(album_id);
CREATE INDEX idx_tracks_title ON tracks(title);
```

### Artist-Albums (N:M)

```sql
CREATE TABLE artist_albums (
    artist_id TEXT NOT NULL,
    album_id TEXT NOT NULL,
    PRIMARY KEY (artist_id, album_id),
    FOREIGN KEY (artist_id) REFERENCES artists(id),
    FOREIGN KEY (album_id) REFERENCES albums(id)
);
```

### Artist-Tracks (N:M with roles)

```sql
CREATE TABLE artist_tracks (
    artist_id TEXT NOT NULL,
    track_id TEXT NOT NULL,
    role TEXT,             -- "performer", "composer", "featured", etc.
    PRIMARY KEY (artist_id, track_id, role),
    FOREIGN KEY (artist_id) REFERENCES artists(id),
    FOREIGN KEY (track_id) REFERENCES tracks(id)
);
```

### Images

```sql
CREATE TABLE images (
    id TEXT PRIMARY KEY,
    path TEXT NOT NULL,
    width INTEGER,
    height INTEGER,
    mime_type TEXT,
    created_at INTEGER
);

CREATE INDEX idx_images_path ON images(path);
```

### Item Popularity (Search Index)

```sql
CREATE TABLE item_popularity (
    item_id TEXT NOT NULL,
    item_type TEXT NOT NULL,  -- "track", "album", "artist"
    score REAL NOT NULL DEFAULT 0.0,
    listening_score REAL NOT NULL DEFAULT 0.0,
    impression_score REAL NOT NULL DEFAULT 0.0,
    spotify_score REAL NOT NULL DEFAULT 0.0,
    PRIMARY KEY (item_id, item_type)
);

CREATE INDEX idx_popularity_score ON item_popularity(score DESC);
```

### Item Impressions

```sql
CREATE TABLE item_impressions (
    item_id TEXT NOT NULL,
    item_type TEXT NOT NULL,
    date INTEGER NOT NULL,     -- YYYYMMDD format
    impression_count INTEGER NOT NULL DEFAULT 1,
    PRIMARY KEY (item_id, item_type, date)
);

CREATE INDEX idx_impressions_date ON item_impressions(date);
```

### Full-Text Search

```sql
CREATE VIRTUAL TABLE search_index USING fts5(
    content,
    content=artists,
    content=albums,
    content=tracks,
    tokenize='trigram'
);
```

## User Database (`user.db`)

### Users

```sql
CREATE TABLE users (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    handle TEXT UNIQUE NOT NULL,
    email TEXT,
    password_hash TEXT,        -- For local auth (if used)
    role TEXT NOT NULL DEFAULT 'regular',
    created_at INTEGER,
    updated_at INTEGER
);

CREATE INDEX idx_users_handle ON users(handle);
CREATE INDEX idx_users_email ON users(email);
```

### Devices

```sql
CREATE TABLE devices (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    user_id INTEGER NOT NULL,
    device_id TEXT NOT NULL,
    device_type TEXT NOT NULL,  -- "web", "android"
    device_name TEXT,
    os_info TEXT,
    last_used INTEGER,
    created_at INTEGER,
    FOREIGN KEY (user_id) REFERENCES users(id),
    UNIQUE(user_id, device_id)
);

CREATE INDEX idx_devices_user ON devices(user_id);
```

### Permissions

```sql
CREATE TABLE permissions (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    user_id INTEGER NOT NULL,
    permission TEXT NOT NULL,
    expires_at INTEGER,        -- NULL = never expires
    uses_remaining INTEGER,    -- NULL = unlimited
    FOREIGN KEY (user_id) REFERENCES users(id),
    UNIQUE(user_id, permission)
);

CREATE INDEX idx_permissions_user ON permissions(user_id);
```

### Playlists

```sql
CREATE TABLE playlists (
    id TEXT PRIMARY KEY,
    user_id INTEGER NOT NULL,
    name TEXT NOT NULL,
    is_smart INTEGER DEFAULT 0,
    created_at INTEGER,
    updated_at INTEGER,
    FOREIGN KEY (user_id) REFERENCES users(id)
);

CREATE INDEX idx_playlists_user ON playlists(user_id);
```

### Playlist Tracks

```sql
CREATE TABLE playlist_tracks (
    playlist_id TEXT NOT NULL,
    track_id TEXT NOT NULL,
    position INTEGER NOT NULL,
    added_at INTEGER,
    PRIMARY KEY (playlist_id, track_id),
    FOREIGN KEY (playlist_id) REFERENCES playlists(id)
);

CREATE INDEX idx_playlist_tracks_playlist ON playlist_tracks(playlist_id);
```

### Liked Content

```sql
CREATE TABLE liked_content (
    user_id INTEGER NOT NULL,
    content_id TEXT NOT NULL,
    content_type TEXT NOT NULL,  -- "artist", "album", "track"
    liked_at INTEGER,
    PRIMARY KEY (user_id, content_id, content_type),
    FOREIGN KEY (user_id) REFERENCES users(id)
);

CREATE INDEX idx_liked_user ON liked_content(user_id);
```

### Listening Events

```sql
CREATE TABLE listening_events (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    user_id INTEGER NOT NULL,
    track_id TEXT NOT NULL,
    started_at INTEGER,
    duration INTEGER,
    completed INTEGER DEFAULT 0,
    FOREIGN KEY (user_id) REFERENCES users(id)
);

CREATE INDEX idx_listening_user ON listening_events(user_id);
CREATE INDEX idx_listening_track ON listening_events(track_id);
CREATE INDEX idx_listening_started ON listening_events(started_at);
```

### Search History

```sql
CREATE TABLE search_history (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    user_id INTEGER NOT NULL,
    query TEXT NOT NULL,
    results_count INTEGER,
    searched_at INTEGER,
    FOREIGN KEY (user_id) REFERENCES users(id)
);

CREATE INDEX idx_search_history_user ON search_history(user_id);
```

### Recently Viewed

```sql
CREATE TABLE recently_viewed (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    user_id INTEGER NOT NULL,
    content_id TEXT NOT NULL,
    content_type TEXT NOT NULL,
    viewed_at INTEGER,
    FOREIGN KEY (user_id) REFERENCES users(id),
    UNIQUE(user_id, content_id, content_type)
);

CREATE INDEX idx_recently_viewed_user ON recently_viewed(user_id);
```

### Sync Events (Append-Only)

```sql
CREATE TABLE sync_events (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    user_id INTEGER NOT NULL,
    sequence INTEGER NOT NULL,
    event_type TEXT NOT NULL,
    event_data TEXT NOT NULL,
    created_at INTEGER NOT NULL,
    FOREIGN KEY (user_id) REFERENCES users(id),
    UNIQUE(user_id, sequence)
);

CREATE INDEX idx_sync_events_user ON sync_events(user_id);
CREATE INDEX idx_sync_events_created ON sync_events(created_at);
```

### User Settings

```sql
CREATE TABLE user_settings (
    user_id INTEGER PRIMARY KEY,
    settings TEXT NOT NULL,     -- JSON object
    updated_at INTEGER,
    FOREIGN KEY (user_id) REFERENCES users(id)
);
```

## Server Database (`server.db`)

### Jobs

```sql
CREATE TABLE jobs (
    id TEXT PRIMARY KEY,
    name TEXT NOT NULL,
    description TEXT,
    schedule TEXT,              -- Cron expression
    last_run INTEGER,
    last_status TEXT,           -- "success", "failed", "running"
    last_error TEXT,
    created_at INTEGER,
    updated_at INTEGER
);

CREATE INDEX idx_jobs_schedule ON jobs(schedule);
```

### Job History

```sql
CREATE TABLE job_history (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    job_id TEXT NOT NULL,
    started_at INTEGER,
    completed_at INTEGER,
    status TEXT NOT NULL,
    error_message TEXT,
    output TEXT,
    FOREIGN KEY (job_id) REFERENCES jobs(id)
);

CREATE INDEX idx_job_history_job ON job_history(job_id);
CREATE INDEX idx_job_history_started ON job_history(started_at);
```

### Changelog Batches

```sql
CREATE TABLE changelog_batches (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    batch_id TEXT UNIQUE NOT NULL,
    created_at INTEGER,
    status TEXT DEFAULT 'pending',
    processed_count INTEGER DEFAULT 0
);

CREATE INDEX idx_changelog_batches_created ON changelog_batches(created_at);
```

### Audit Log

```sql
CREATE TABLE audit_log (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    timestamp INTEGER NOT NULL,
    user_id INTEGER,
    action TEXT NOT NULL,
    resource_type TEXT,
    resource_id TEXT,
    details TEXT,
    ip_address TEXT
);

CREATE INDEX idx_audit_log_timestamp ON audit_log(timestamp);
CREATE INDEX idx_audit_log_user ON audit_log(user_id);
```
