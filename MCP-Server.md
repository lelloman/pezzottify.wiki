# MCP Server

Pezzottify includes a Model Context Protocol (MCP) server that enables LLM applications to interact with your music catalog.

## What is MCP?

MCP (Model Context Protocol) is a standard protocol that allows AI assistants to access tools and resources in a structured way. The Pezzottify MCP server exposes your music catalog as tools that LLMs can use.

## Connecting to MCP

Connect via WebSocket to `/v1/mcp`:

```javascript
const mcp = new WebSocket('wss://your-server/v1/mcp');
```

## Available Tools

### Catalog Tools

| Tool | Description | Parameters |
|------|-------------|------------|
| `catalog.search` | Search the music catalog | `{ "query": "string", "limit": number }` |
| `catalog.get` | Get catalog item by ID | `{ "id": "string", "type": "artist\|album\|track" }` |
| `catalog.mutate` | Create or update catalog items | `{ "type": "artist\|album\|track", "data": object }` |

### User Management Tools

| Tool | Description | Parameters |
|------|-------------|------------|
| `users.query` | Query user information | `{ "filter": object }` |
| `users.mutate` | Create or modify users | `{ "action": "create\|update\|delete", "data": object }` |

### Analytics Tools

| Tool | Description | Parameters |
|------|-------------|------------|
| `analytics.query` | Query listening analytics | `{ "metric": "string", "period": "string" }` |

### Download Manager Tools

| Tool | Description | Parameters |
|------|-------------|------------|
| `downloads.query` | Query download queue | `{ "status": "pending\|failed\|completed" }` |
| `downloads.action` | Modify download queue | `{ "action": "retry\|cancel", "id": "string" }` |

### Server Tools

| Tool | Description | Parameters |
|------|-------------|------------|
| `server.query` | Query server status | `{ "metric": "string" }` |
| `jobs.query` | Query background jobs | `{ "job_id": "string" }` |
| `jobs.action` | Trigger background jobs | `{ "job_id": "string" }` |

### Debug Tools

| Tool | Description | Parameters |
|------|-------------|------------|
| `debug.sql` | Execute SQL queries | `{ "query": "string" }` |
| `debug.inspect` | Inspect server state | `{ "component": "string" }` |

## Available Resources

MCP resources provide read-only access to server data:

| Resource | Description |
|----------|-------------|
| `logs://` | Server logs (last N entries) |
| `jobs://` | Background job information |
| `config://` | Server configuration (sanitized) |
| `changelog://` | Catalog changelog entries |

## Usage Example

### Search for Music

```json
{
  "tool": "catalog.search",
  "arguments": {
    "query": "jazz piano",
    "limit": 10
  }
}
```

Response:
```json
{
  "data": {
    "artists": [...],
    "albums": [...],
    "tracks": [...]
  }
}
```

### Get Artist Details

```json
{
  "tool": "catalog.get",
  "arguments": {
    "id": "spotify:artist:123456",
    "type": "artist"
  }
}
```

### Query Analytics

```json
{
  "tool": "analytics.query",
  "arguments": {
    "metric": "listening_time",
    "period": "7d"
  }
}
```

## LLM Integration

The MCP server is designed for use with AI assistants. Example integrations:

### Anthropic Claude

Configure Claude to use the Pezzottify MCP server for music-related queries.

### OpenAI GPT-4

Use function calling to integrate Pezzottify tools with GPT-4.

### Ollama

Run local LLMs with Pezzottify MCP integration for privacy-focused AI assistance.

## Security Considerations

- MCP access requires authentication (same as API)
- Some tools require elevated permissions (admin)
- SQL queries are logged for audit
- Resource access is read-only by default

## Configuration

No additional configuration required. MCP is enabled by default when the server starts.
