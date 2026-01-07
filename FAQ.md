# FAQ

## General Questions

### What is Pezzottify?
Pezzottify is a self-hosted music streaming platform. It allows you to host your own music collection and stream it to web browsers and Android devices. It includes features like playlists, favorites, search, and real-time multi-device synchronization.

### How is it pronounced?
"Pez-zot-tify" - like "pez-zote-uh-fy". Named after a fictional character.

### Is Pezzottify free?
Yes, Pezzottify is open source and free to use under the Apache License 2.0.

## Installation & Setup

### What are the requirements?
- A server to host the backend (Docker recommended)
- Storage for your music files
- A domain name (recommended for OIDC authentication)
- For development: Rust toolchain, Node.js, and/or Android SDK

### Can I run it on a Raspberry Pi?
Yes, the catalog server compiles for ARM architectures. Docker images are available for `arm/v7` and `arm64`.

### How do I import my music?
Currently, music can be imported via the `import_catalog.py` script in the catalog-server directory. This script imports from a directory structure and creates entries in the SQLite catalog database.

### Do I need a database server?
No, Pezzottify uses SQLite for all data storage. No external database installation required.

## Authentication

### What is OIDC?
OIDC (OpenID Connect) is an authentication layer built on OAuth 2.0. It allows users to authenticate with an identity provider (like Auth0, Keycloak, or your own OIDC server) instead of storing passwords locally.

### Do I need an OIDC provider?
Yes, Pezzottify requires an OIDC provider for authentication. This is a security feature that avoids password management. You can use any OIDC-compliant provider.

### Can I use Google/Facebook/Apple for authentication?
Yes, if they support OIDC. You'll need to register an application with the provider and configure Pezzottify with the client credentials.

### How do session tokens work?
Sessions are managed via HTTP-only cookies with RSA-signed tokens. Tokens are validated on each request. When tokens expire, clients automatically refresh them using refresh tokens from the OIDC provider.

## Usage

### What audio formats are supported?
Any format supported by your browser or device (MP3, FLAC, WAV, OGG, AAC, etc.). The server streams the raw audio file without transcoding.

### How does search work?
Pezzottify uses SQLite FTS5 with trigram tokenization and Levenshtein distance for typo tolerance. Search queries match against artist names, album titles, and track titles.

### Can I share my server with friends?
Yes, you can create accounts for other users. Each user has their own playlists, likes, and listening history. Admin users can manage user accounts.

### How many devices can I use?
Users can log in from up to 50 devices. Each device is tracked separately with type, name, and last used timestamp.

### Does it work offline?
The Android app supports offline playback for cached content. Web app requires internet connection for streaming but caches some data locally.

## Synchronization

### How does multi-device sync work?
Changes (likes, playlists, settings) are stored in an append-only event log. Connected devices receive updates via WebSocket. Offline devices fetch missed events on reconnect.

### What data syncs?
- Liked/unliked content
- Playlists (create, rename, delete, track changes)
- User settings
- Permission changes (admin actions)

### What doesn't sync?
- Listening history (stored locally)
- Search history (stored locally)
- Cache data

## Troubleshooting

### Music won't play
1. Check that media files exist at the configured media path
2. Verify file permissions on the media directory
3. Check server logs for errors
4. Ensure the track has a valid audio file reference

### Search returns no results
1. Verify the search index was built (check server startup logs)
2. Try rebuilding the index: restart the server with `--reindex`
3. Check that content exists in the catalog

### WebSocket connection fails
1. Verify the WebSocket endpoint is reachable (no firewall blocking port 3001)
2. Check that the session cookie is being sent
3. Review browser console for connection errors

### App won't connect to server
1. Verify server is running
2. Check the API URL configuration in the app
3. Ensure CORS headers are configured correctly
4. Review network logs for failed requests

### Slow performance
1. Ensure adequate server resources (CPU, RAM)
2. Check that media files are on fast storage (SSD preferred)
3. Monitor database performance
4. Review Prometheus metrics for bottlenecks

## Security

### Is my music safe?
Pezzottify runs on your server with your data. No data is sent to external services unless you configure external integrations (like download manager).

### How do I secure my server?
- Use HTTPS in production
- Keep the server updated
- Use strong OIDC credentials
- Limit server access to trusted networks
- Regular backups of data directories

### Can I backup my data?
Yes, simply back up:
- The catalog database (`catalog.db`)
- The user database (`user.db`)
- The media directory containing audio and image files
