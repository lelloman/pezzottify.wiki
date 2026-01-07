# Deployment

This guide covers deploying Pezzottify for production use.

## Production Requirements

### Hardware

- **CPU**: 2+ cores recommended
- **RAM**: 2GB minimum, 4GB+ recommended
- **Storage**: Enough for music collection + databases

### Software

- Docker and Docker Compose
- Reverse proxy (nginx, Traefik, Caddy)
- TLS certificate (Let's Encrypt recommended)
- OIDC provider (self-hosted or cloud)

## Docker Deployment

### Using Docker Compose

1. **Clone the repository**

```bash
git clone https://github.com/lelloman/pezzottify
cd pezzottify
```

2. **Configure OIDC**

Edit `web/.env.local` with your OIDC settings.

3. **Create data directories**

```bash
mkdir -p data/{catalog,media}
```

4. **Configure the server**

Edit `catalog-server/config.toml`:

```toml
[server]
host = "0.0.0.0"
port = 3001
metrics_port = 9091
logging_level = "path"

[paths]
db_dir = "./data"
media_path = "./data/media"

[jobs]
event_retention_days = 30
prune_interval_hours = 24
```

5. **Start containers**

```bash
docker compose up -d
```

### Production docker-compose.yml

```yaml
version: '3.8'

services:
  catalog-server:
    build: ./catalog-server
    ports:
      - "3001:3001"
      - "9091:9091"
    volumes:
      - ./data:/data
      - ./config.toml:/config.toml:ro
    environment:
      - RUST_LOG=info
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:3001/health"]
      interval: 30s
      timeout: 10s
      retries: 3

  web:
    build: ./web
    ports:
      - "3000:80"
    depends_on:
      - catalog-server
    restart: unless-stopped

volumes:
  data:
```

## Reverse Proxy Setup

### Nginx

```nginx
server {
    listen 80;
    server_name your-domain.com;
    return 301 https://your-domain.com$request_uri;
}

server {
    listen 443 ssl;
    server_name your-domain.com;

    ssl_certificate /etc/letsencrypt/live/your-domain.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/your-domain.com/privkey.pem;

    location / {
        proxy_pass http://localhost:3000;
    }

    location /v1/ {
        proxy_pass http://localhost:3001;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
    }

    location /metrics {
        proxy_pass http://localhost:9091;
    }
}
```

### Traefik

```yaml
# docker-compose.yml with Traefik
services:
  catalog-server:
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.pezzottify.rule=Host(`your-domain.com`)"
      - "traefik.http.services.pezzottify.loadbalancer.server.port=3001"

  web:
    labels:
      - "traefik.http.routers.pezzottify-web.rule=Host(`your-domain.com`) && PathPrefix(`/`)"

networks:
  default:
    external: true
    name: traefik_default
```

## TLS/HTTPS

### Let's Encrypt

```bash
# Using certbot
certbot certonly --standalone -d your-domain.com

# Or with nginx
certbot --nginx -d your-domain.com
```

### Auto-Renewal

```bash
# Add to crontab
0 0 * * * certbot renew --quiet
```

## OIDC Configuration

### Self-Hosted Authentik

1. Create application in Authentik
2. Set redirect URI to `https://your-domain/auth/callback`
3. Copy Client ID and Secret
4. Configure in web/.env.local:

```env
VITE_OIDC_AUTHORITY=https://auth.your-domain.com
VITE_OIDC_CLIENT_ID=your-client-id
VITE_OIDC_REDIRECT_URI=https://your-domain/auth/callback
```

### Cloud Provider (Auth0)

1. Create application in Auth0
2. Configure callback URLs
3. Copy Client ID and Secret
4. Configure as above

## Monitoring

### Prometheus Metrics

The server exposes metrics at `/metrics` on port 9091:

```yaml
scrape_configs:
  - job_name: 'pezzottify'
    static_configs:
      - targets: ['your-server:9091']
```

### Grafana Dashboard

Import the Pezzottify dashboard from the [homelab](https://github.com/lelloman/homelab) repository.

### Alerting

Configure alerts for:
- High error rates
- High latency
- Low disk space
- Failed job runs

## Backups

### Database Backup

```bash
# Backup catalog database
sqlite3 data/catalog.db ".backup backup_catalog.db"

# Backup user database
sqlite3 data/user.db ".backup backup_user.db"
```

### Automated Backups

```bash
# Add to crontab
0 2 * * * /path/to/backup.sh
```

### Restore from Backup

```bash
# Stop server
docker compose stop catalog-server

# Restore databases
sqlite3 data/catalog.db ".restore backup_catalog.db"
sqlite3 data/user.db ".restore backup_user.db"

# Start server
docker compose start catalog-server
```

## Performance Tuning

### Database

```toml
[database]
journal_mode = "wal"
busy_timeout = 10000
```

### File Descriptors

Increase system limits:

```bash
# /etc/security/limits.conf
* soft nofile 65536
* hard nofile 65536
```

### Memory

For large catalogs, increase SQLite cache:

```toml
[search]
cache_size = 50000
```

## Logging

### Configure Log Level

```toml
[server]
logging_level = "info"  # debug, info, warn, error
```

### Log Rotation

```bash
# /etc/logrotate.d/pezzottify
/data/*.log {
    daily
    rotate 7
    compress
    delaycompress
    notifempty
    create 0644 root root
}
```

## Scaling Considerations

### Horizontal Scaling

Pezzottify is designed for single-instance deployment. For horizontal scaling:

- Use a shared file system for media
- Externalize databases (not recommended with SQLite)
- Implement Redis for session storage
- Use load balancer with sticky sessions

### Vertical Scaling

- Add RAM for larger catalogs
- Use SSD storage for better I/O
- Add CPU cores for concurrent requests

## Security Hardening

### Network

- Use firewall to restrict access
- Only expose ports 80/443
- Disable SSH password authentication

### Application

- Keep dependencies updated
- Use strong OIDC credentials
- Enable rate limiting
- Monitor audit logs

### Regular Maintenance

- Review logs weekly
- Update regularly
- Rotate credentials
- Test backup restoration

## Troubleshooting

### Container Won't Start

```bash
# Check logs
docker compose logs catalog-server

# Verify configuration
docker compose config
```

### Can't Connect

1. Check reverse proxy configuration
2. Verify OIDC settings
3. Check firewall rules
4. Review server logs

### Slow Performance

1. Check resource usage: `docker stats`
2. Monitor disk I/O
3. Check database size
4. Review Prometheus metrics

## Production Checklist

- [ ] TLS configured and working
- [ ] OIDC provider configured
- [ ] Backups scheduled and tested
- [ ] Monitoring configured
- [ ] Alerts set up
- [ ] Log rotation configured
- [ ] Security hardening applied
- [ ] Documentation updated
- [ ] Team trained on运维 procedures

## Homelab Reference

For a complete production deployment with monitoring, see the [homelab](https://github.com/lelloman/homelab) repository which contains:

- Docker Compose with monitoring stack
- Prometheus configuration
- Grafana dashboards
- Alertmanager configuration
- Backup automation
- Ansible playbooks
