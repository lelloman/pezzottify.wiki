# Troubleshooting

## Common Issues

### Server Won't Start

#### "Database is locked" error
This occurs when the database file is already open by another process.
- Ensure no other instance of the server is running
- Check for orphaned lock files and remove them
- Wait a few seconds and retry

#### "Missing required configuration" error
The server requires certain configuration options.
- Verify `config.toml` exists in the catalog-server directory
- Check that all required paths (db-dir, media-path) are set
- Review the config example for required fields

#### Port already in use
Another process is using the configured port (default 3001).
- Change the port with `--port <new-port>`
- Stop the conflicting process
- Check for processes using the port: `lsof -i :3001`

### Audio Playback Issues

#### Tracks won't play
1. Verify the media file exists at the expected path
2. Check file permissions: the server process needs read access
3. Check server logs for file path errors
4. Verify the track's `file_path` field in the database

#### Audio stuttering or buffering
1. Check network bandwidth if streaming remotely
2. Verify server has adequate CPU resources
3. Check storage I/O performance
4. Consider using a CDN for remote access

#### Seeking doesn't work
HTTP range requests must be supported by the web server/config. Verify:
- Server is configured to handle Range headers
- Media files are not being transcoded
- No proxy interfering with range requests

### Database Issues

#### Corrupted catalog database
If the SQLite database becomes corrupted:
1. Stop the server
2. Make a backup of the current database
3. Try SQLite recovery: `sqlite3 catalog.db .recover`
4. If recovery fails, restore from backup
5. Consider running `PRAGMA integrity_check`

#### Slow database queries
1. Check that indexes exist and are being used
2. Run `EXPLAIN QUERY PLAN` on slow queries
3. Consider vacuuming the database: `VACUUM;`
4. Monitor query performance with Prometheus metrics

### Search Problems

#### Search returns no results
1. Verify the FTS5 search index exists
2. Check server startup logs for index build errors
3. Try rebuilding the index by restarting with `--reindex`
4. Verify content exists in the catalog tables

#### Search is slow
1. The search index may need rebuilding
2. Check database file size (consider VACUUM)
3. Monitor query performance
4. Consider increasing the search database cache

### Authentication Issues

#### OIDC login fails
1. Verify OIDC provider configuration (authority URL, client ID, secret)
2. Check that the redirect URI matches exactly
3. Review browser console for OAuth errors
4. Verify the OIDC provider is accessible

#### Session expired immediately
1. Check token expiration settings in OIDC provider
2. Verify server clock is synchronized
3. Check for timezone mismatches
4. Review session cookie settings

#### Can't connect via WebSocket
1. Verify WebSocket endpoint is accessible
2. Check for firewall blocking WebSocket connections
3. Ensure session cookie is being sent with the connection
4. Review connection timeout settings

### Client Issues

#### Web app shows "Connection Failed"
1. Verify server is running and accessible
2. Check API URL configuration
3. Review browser developer console for errors
4. Verify CORS settings allow your origin

#### Android app won't sync
1. Check network connectivity
2. Verify server URL in app settings
3. Try logging out and logging back in
4. Check for sync errors in app logs

#### Changes not appearing on other devices
1. Ensure devices are connected (WebSocket connected)
2. Check that changes were saved successfully
3. Try manually refreshing the sync state
4. Review the event log for missed events

### Performance Issues

#### High memory usage
1. Monitor with Prometheus metrics
2. Check for memory leaks in long-running processes
3. Adjust SQLite cache size
4. Consider increasing server memory

#### Slow response times
1. Check CPU utilization
2. Monitor database query times
3. Verify storage performance
4. Check for network latency issues

#### High disk usage
1. Monitor audit log size
2. Clean up old event logs
3. Consider pruning old listening events
4. Review media cache settings

## Recovery Procedures

### Reset User Password
Since Pezzottify uses OIDC, passwords are managed by the identity provider. Contact your OIDC administrator or use the provider's password reset flow.

### Rebuild Search Index
```bash
# Stop the server
# Remove the search database
rm catalog-server/search.db
# Restart the server (will rebuild index automatically)
```

### Reset All User Data
```bash
# Stop the server
# Remove user databases
rm catalog-server/user.db
rm catalog-server/server.db
# Restart the server (will create empty databases)
```

### Restore from Backup
```bash
# Stop the server
# Backup current databases
mv catalog-server/catalog.db catalog.db.backup
mv catalog-server/user.db user.db.backup
# Restore from backup
mv backup/catalog.db catalog-server/catalog.db
mv backup/user.db catalog-server/user.db
# Restart the server
```

## Getting Help

### Check Logs
Server logs contain detailed error information:
```bash
# View server logs
docker compose logs catalog-server

# Or for direct execution
cargo run -- --log-level debug
```

### Enable Debug Mode
Add debug logging:
```bash
cargo run -- --logging-level debug
```

### Report Issues
When reporting issues, include:
- Operating system and version
- Pezzottify version (git commit or release)
- Steps to reproduce
- Expected vs actual behavior
- Relevant log entries
- Configuration (redact secrets)
