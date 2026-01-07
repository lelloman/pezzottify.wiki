# Background Jobs

Pezzottify runs scheduled background jobs for maintenance and data processing tasks.

## Available Jobs

### PopularContentJob

Computes popularity scores for catalog items.

**Schedule**: Every 6 hours

**What it does**:
1. Aggregates listening events from the last 30 days
2. Aggregates impression data from the last 365 days
3. Looks up Spotify popularity scores
4. Computes composite popularity scores
5. Updates the search index

**Configuration**:
- `lookback_days`: Days to look back for listening data (default: 30)
- `albums_limit`: Number of top albums to track (default: 1000)
- `artists_limit`: Number of top artists to track (default: 500)

### IntegrityWatchdogJob

Scans the catalog for missing or corrupted content.

**Schedule**: Every 24 hours

**What it does**:
1. Scans all tracks for missing audio files
2. Checks album cover images
3. Reports missing items to download manager (if configured)
4. Logs integrity violations

### AuditLogCleanupJob

Cleans up old audit log entries.

**Schedule**: Every 24 hours

**What it does**:
1. Deletes audit entries older than retention period
2. Default retention: 90 days
3. Configurable via `--event-retention-days`

### Job Scheduler

The job scheduler manages job execution:

- **Interval-based**: Jobs run at configured intervals
- **Manual trigger**: Admins can trigger jobs manually
- **History tracking**: All job runs are logged
- **Status monitoring**: Current status available via API

## Job Management API

### List Jobs

```bash
GET /v1/admin/jobs
```

Response:
```json
{
  "data": [
    {
      "id": "popular_content",
      "name": "Popular Content Job",
      "description": "Computes popularity scores",
      "schedule": "0 */6 * * *",
      "last_run": "2024-01-01T00:00:00Z",
      "status": "completed"
    }
  ]
}
```

### Get Job Status

```bash
GET /v1/admin/jobs/{id}
```

### Trigger Job Manually

```bash
POST /v1/admin/jobs/{id}
```

### Get Job History

```bash
GET /v1/admin/jobs/{id}/history
```

## Configuration

### Job Settings

| Setting | Default | Description |
|---------|---------|-------------|
| `--prune-interval-hours` | 24 | Hours between pruning runs |
| `--event-retention-days` | 30 | Days to retain sync events |

### Schedule Format

Jobs use cron expressions for scheduling:

```
┌───────────── minute (0 - 59)
│ ┌───────────── hour (0 - 23)
│ │ ┌───────────── day of month (1 - 31)
│ │ │ ┌───────────── month (1 - 12)
│ │ │ │ ┌───────────── day of week (0 - 6) (Sunday = 0)
│ │ │ │ │
* * * * *
```

### Example Schedules

| Schedule | Description |
|----------|-------------|
| `0 */6 * * *` | Every 6 hours |
| `0 0 * * *` | Every day at midnight |
| `0 0 * * 0` | Every Sunday at midnight |
| `*/15 * * * *` | Every 15 minutes |

## Monitoring

### Prometheus Metrics

The following metrics are exported:

- `job_runs_total{job}`: Total number of job runs
- `job_duration_seconds{job}`: Job execution duration
- `job_failures_total{job}`: Number of failed runs

### Job History

Each job run is logged with:
- Start and end time
- Duration
- Success/failure status
- Error messages (if failed)

## Troubleshooting

### Job Not Running
1. Check scheduler is running: `GET /v1/admin/jobs`
2. Verify job configuration
3. Check server logs for errors

### Job Failing
1. Check job history for error details
2. Verify database connectivity
3. Check disk space and permissions
4. Review server logs

### Long-Running Jobs
1. Monitor job duration metrics
2. Check for database performance issues
3. Consider increasing job interval
