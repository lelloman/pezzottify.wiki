# Search

Pezzottify provides full-text search across artists, albums, and tracks using SQLite FTS5.

## Search Features

- **Unified Search**: Search all content types at once
- **Typo Tolerance**: Levenshtein distance for misspellings
- **Smart Ranking**: Results ordered by relevance and popularity
- **Fast Indexing**: Built at server startup from catalog

## Search API

### Search Request

```bash
POST /v1/content/search
Content-Type: application/json

{
  "query": "artist or album or track name",
  "limit": 20,
  "offset": 0
}
```

### Search Response

```json
{
  "data": {
    "artists": [...],
    "albums": [...],
    "tracks": [...]
  },
  "meta": {
    "total": 50,
    "limit": 20,
    "offset": 0
  }
}
```

## Search Index

The search index is built using SQLite FTS5 with:

- **Trigram Tokenization**: Better substring matching
- **Levenshtein Table**: Typo tolerance (edit distance ≤ 2)
- **Popularity Boost**: Frequently played content ranks higher

### Index Structure

```sql
-- Virtual table for full-text search
CREATE VIRTUAL TABLE search_index USING fts5(
    content,
    content=artists,
    content=albums,
    content=tracks,
    tokenize='trigram'
);

-- Levenshtein distance table for fuzzy matching
CREATE VIRTUAL TABLE search_lev USING fts5levdist(content);
```

## Ranking Algorithm

Results are ranked using a composite score:

1. **Text Match Score**: How well the query matches the content
2. **Popularity Boost**: Based on listening data (configurable weight)
3. **Freshness**: Newer content gets slight boost

### Popularity Scoring

The search uses a composite popularity system:

| Data Source | Weight | Description |
|-------------|--------|-------------|
| Listening Data | 70% | Actual play counts from users |
| Impression Data | 25% | Page views and browsing |
| Spotify Popularity | 5% | External popularity metric |

When data sources are missing, weights are redistributed proportionally.

## Performance

### Index Building
- Built automatically at server startup
- Can be triggered manually via job scheduler
- Typical build time: ~1 second per 10,000 items

### Query Optimization
- Prepared statements for repeated queries
- Connection pooling for concurrent requests
- Configurable cache size for search database

## Troubleshooting

### No Results
1. Verify the search index was built
2. Check that content exists in the catalog
3. Try rebuilding the index: restart server with `--reindex`

### Slow Searches
1. Consider increasing search database cache
2. Monitor query performance
3. Check for database fragmentation (run VACUUM)
