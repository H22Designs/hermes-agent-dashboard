# Production Deployment Guide

## Systemd Service (Linux)

For running the dashboard as a system service that starts on boot.

### 1. Create the service file

```bash
sudo tee /etc/systemd/system/hermes-dashboard.service << 'EOF'
[Unit]
Description=Hermes Agent Dashboard
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=root
WorkingDirectory=/root
ExecStart=/usr/local/bin/hermes dashboard --host 0.0.0.0 --port 9119
Restart=on-failure
RestartSec=10
Environment=HOME=/root
Environment=PATH=/usr/local/bin:/usr/bin:/bin

# Security hardening
NoNewPrivileges=true
ProtectSystem=strict
ReadWritePaths=/root/.hermes
PrivateTmp=true

[Install]
WantedBy=multi-user.target
EOF
```

If using a virtual environment:

```bash
ExecStart=/root/hermes-agent/venv/bin/hermes dashboard --host 0.0.0.0 --port 9119
```

### 2. Enable and start

```bash
sudo systemctl daemon-reload
sudo systemctl enable hermes-dashboard
sudo systemctl start hermes-dashboard
sudo systemctl status hermes-dashboard
```

### 3. View logs

```bash
sudo journalctl -u hermes-dashboard -f
```

## Nginx Reverse Proxy

For serving the dashboard with HTTPS and a domain name.

### 1. Install certbot and get a certificate

```bash
sudo apt install certbot python3-certbot-nginx
sudo certbot --nginx -d dashboard.example.com
```

### 2. Nginx configuration

```nginx
# /etc/nginx/sites-available/hermes-dashboard
server {
    listen 80;
    server_name dashboard.example.com;
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl http2;
    server_name dashboard.example.com;

    # SSL (managed by certbot)
    ssl_certificate /etc/letsencrypt/live/dashboard.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/dashboard.example.com/privkey.pem;

    # Security headers
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-XSS-Protection "1; mode=block" always;
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;

    # Rate limiting
    limit_req_zone $binary_remote_addr zone=api:10m rate=30r/s;

    location / {
        proxy_pass http://127.0.0.1:9119;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # WebSocket support (for future use)
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";

        # SSE support (for agent event streaming)
        proxy_buffering off;
        proxy_cache off;
        proxy_read_timeout 3600s;
    }

    # API rate limiting
    location /api/ {
        limit_req zone=api burst=50 nodelay;

        proxy_pass http://127.0.0.1:9119;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # SSE support — critical for agent streaming
        proxy_buffering off;
        proxy_cache off;
        proxy_read_timeout 3600s;
    }

    # Block sensitive paths
    location ~ /\. {
        deny all;
    }
}
```

### 3. Enable the site

```bash
sudo ln -s /etc/nginx/sites-available/hermes-dashboard /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
```

## Docker

### Dockerfile

```dockerfile
FROM python:3.12-slim

RUN apt-get update && apt-get install -y \
    nodejs npm git curl \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app

# Install hermes-agent
RUN pip install hermes-agent

# Or from source:
# COPY . .
# RUN pip install -e .

EXPOSE 9119

VOLUME /root/.hermes

CMD ["hermes", "dashboard", "--host", "0.0.0.0", "--port", "9119"]
```

### Build and Run

```bash
docker build -t hermes-dashboard .
docker run -d \
  --name hermes-dashboard \
  -p 9119:9119 \
  -v ~/.hermes:/root/.hermes \
  --restart unless-stopped \
  hermes-dashboard
```

### Docker Compose

```yaml
# docker-compose.yml
version: '3.8'

services:
  dashboard:
    build: .
    ports:
      - "9119:9119"
    volumes:
      - hermes-data:/root/.hermes
    restart: unless-stopped
    environment:
      - TZ=America/Chicago

volumes:
  hermes-data:
```

```bash
docker compose up -d
```

## Security Considerations

### Firewall

Only expose port 9119 to trusted networks:

```bash
# UFW (Ubuntu)
sudo ufw allow from 192.168.1.0/24 to any port 9119
sudo ufw deny 9119

# iptables
iptables -A INPUT -p tcp --dport 9119 -s 192.168.1.0/24 -j ACCEPT
iptables -A INPUT -p tcp --dport 9119 -j DROP
```

### Authentication

The dashboard uses a session token generated at startup. For production deployments:

1. **Always use HTTPS** — the session token is sent in requests
2. **Restrict network access** — don't expose to the internet without auth
3. **Use nginx basic auth** as an additional layer:

```nginx
location / {
    auth_basic "Hermes Dashboard";
    auth_basic_user_file /etc/nginx/.htpasswd;
    proxy_pass http://127.0.0.1:9119;
}
```

```bash
sudo apt install apache2-utils
sudo htpasswd -c /etc/nginx/.htpasswd admin
```

### File Permissions

```bash
chmod 700 ~/.hermes
chmod 600 ~/.hermes/config.yaml
chmod 600 ~/.hermes/.env
chmod 600 ~/.hermes/sessions/*.db 2>/dev/null
```

## Monitoring

### Health Check

```bash
#!/bin/bash
# /usr/local/bin/hermes-health-check.sh
STATUS=$(curl -sf http://127.0.0.1:9119/api/status | python3 -c "import sys,json; print(json.load(sys.stdin).get('status',''))")
if [ "$STATUS" != "ok" ]; then
    echo "Hermes dashboard unhealthy: $STATUS"
    systemctl restart hermes-dashboard
fi
```

Add to crontab:
```
*/5 * * * * /usr/local/bin/hermes-health-check.sh
```

### Log Rotation

The built-in logging rotates automatically (`max_size_mb: 5`, `backup_count: 3`). For systemd journal:

```bash
# /etc/systemd/journald.conf.d/hermes.conf
[Journal]
SystemMaxUse=100M
```

## Backup

### What to Back Up

```bash
# Essential
~/.hermes/config.yaml
~/.hermes/.env
~/.hermes/sessions/

# Optional (can be regenerated)
~/.hermes/skills/
~/.hermes/memory_store.db
```

### Automated Backup Script

```bash
#!/bin/bash
BACKUP_DIR="/backup/hermes/$(date +%Y%m%d)"
mkdir -p "$BACKUP_DIR"

cp ~/.hermes/config.yaml "$BACKUP_DIR/"
cp ~/.hermes/.env "$BACKUP_DIR/"
cp -r ~/.hermes/sessions/ "$BACKUP_DIR/sessions/"

# Compress
tar czf "$BACKUP_DIR.tar.gz" "$BACKUP_DIR"
rm -rf "$BACKUP_DIR"

echo "Backup saved to $BACKUP_DIR.tar.gz"
```

## Performance Tuning

### For High-Volume Deployments

```yaml
# config.yaml
agent:
  max_turns: 120
  gateway_timeout: 3600

logging:
  level: WARNING     # Reduce log verbosity

compression:
  enabled: true
  threshold: 0.4     # Compress earlier
  target_ratio: 0.15 # More aggressive compression
```

### Resource Limits

```yaml
terminal:
  container_cpu: 2
  container_memory: 10240
  container_disk: 102400
```
