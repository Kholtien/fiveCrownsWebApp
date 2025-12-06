# Deployment Guide

## Overview

This guide covers deploying Five Crowns Score Tracker to a self-hosted Debian VM using Podman containers and a reverse proxy.

## Prerequisites

### On Your Development Machine

- Node.js 20+ installed
- Podman or Docker installed
- Git for version control

### On Your Debian VM

- Debian 11+ (or Ubuntu 20.04+)
- Podman or Docker installed
- Reverse proxy configured (nginx, Traefik, Caddy, etc.)
- SSH access with sudo privileges

## Deployment Architecture

```
Internet
    │
    ▼
[Reverse Proxy] (:443 HTTPS)
    │
    ├─ yourdomain.com/fivecrowns ──────┐
    │                                   │
    ▼                                   ▼
[Podman Container] (:3000)      [Other Apps]
    │
    └─ Volume: ./data (SQLite DB)
```

## Step 1: Prepare the Application

### Build Production Assets

On your development machine:

```bash
cd /home/colton/projects/fiveCrowns

# Install dependencies
npm install

# Build for production
npm run build

# Test production build locally
npm run preview
```

### Create Dockerfile

The Dockerfile should already exist in the project root. Verify it contains:

```dockerfile
FROM node:20-slim

WORKDIR /app

# Copy package files
COPY package*.json ./

# Install production dependencies only
RUN npm ci --only=production

# Copy built application
COPY build ./build
COPY package.json ./

# Create data directory for SQLite
RUN mkdir -p /app/data

# Run as non-root user
RUN useradd -m -u 1000 appuser && \
    chown -R appuser:appuser /app
USER appuser

# Expose port
EXPOSE 3000

# Set environment
ENV NODE_ENV=production
ENV PORT=3000
ENV DB_PATH=/app/data/fivecrowns.db

# Start the application
CMD ["node", "build"]
```

## Step 2: Build Container Image

### Build Locally

```bash
# Using Podman
podman build -t five-crowns-tracker:latest .

# Using Docker
docker build -t five-crowns-tracker:latest .
```

### Test Container Locally

```bash
# Create data directory
mkdir -p data

# Run container
podman run -d \
    --name five-crowns-test \
    -p 3000:3000 \
    -v $(pwd)/data:/app/data:Z \
    five-crowns-tracker:latest

# Check logs
podman logs -f five-crowns-test

# Test at http://localhost:3000
curl http://localhost:3000

# Stop and remove test container
podman stop five-crowns-test
podman rm five-crowns-test
```

## Step 3: Transfer to Server

### Option A: Save and Transfer Image

```bash
# Save image to tar file
podman save -o five-crowns-tracker.tar five-crowns-tracker:latest

# Transfer to server via SCP
scp five-crowns-tracker.tar user@your-server:/tmp/

# On server: Load image
ssh user@your-server
podman load -i /tmp/five-crowns-tracker.tar
rm /tmp/five-crowns-tracker.tar
```

### Option B: Build on Server

```bash
# Transfer source code
rsync -avz --exclude 'node_modules' --exclude 'data' \
    /home/colton/projects/fiveCrowns/ \
    user@your-server:/opt/fivecrowns/

# SSH to server
ssh user@your-server

# Build on server
cd /opt/fivecrowns
podman build -t five-crowns-tracker:latest .
```

## Step 4: Deploy Container on Server

### Create Directory Structure

```bash
# On your server
sudo mkdir -p /opt/fivecrowns/data
sudo chown -R $USER:$USER /opt/fivecrowns
```

### Create systemd Service (Recommended)

Create `/etc/systemd/system/five-crowns.service`:

```ini
[Unit]
Description=Five Crowns Score Tracker
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=your-username
Group=your-username
WorkingDirectory=/opt/fivecrowns

# Remove old container if exists
ExecStartPre=-/usr/bin/podman stop five-crowns
ExecStartPre=-/usr/bin/podman rm five-crowns

# Start container
ExecStart=/usr/bin/podman run \
    --name five-crowns \
    --rm \
    -p 127.0.0.1:3000:3000 \
    -v /opt/fivecrowns/data:/app/data:Z \
    -e NODE_ENV=production \
    -e PORT=3000 \
    five-crowns-tracker:latest

# Stop container
ExecStop=/usr/bin/podman stop five-crowns

Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```

### Enable and Start Service

```bash
# Reload systemd
sudo systemctl daemon-reload

# Enable service (start on boot)
sudo systemctl enable five-crowns

# Start service
sudo systemctl start five-crowns

# Check status
sudo systemctl status five-crowns

# View logs
sudo journalctl -u five-crowns -f
```

### Alternative: Run Container Directly

If you prefer not to use systemd:

```bash
podman run -d \
    --name five-crowns \
    --restart=always \
    -p 127.0.0.1:3000:3000 \
    -v /opt/fivecrowns/data:/app/data:Z \
    -e NODE_ENV=production \
    -e PORT=3000 \
    five-crowns-tracker:latest
```

## Step 5: Configure Reverse Proxy

### Nginx Configuration

Create `/etc/nginx/sites-available/fivecrowns`:

```nginx
server {
    listen 80;
    server_name fivecrowns.yourdomain.com;

    # Redirect to HTTPS
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl http2;
    server_name fivecrowns.yourdomain.com;

    # SSL certificates (use certbot/Let's Encrypt)
    ssl_certificate /etc/letsencrypt/live/fivecrowns.yourdomain.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/fivecrowns.yourdomain.com/privkey.pem;

    # Security headers
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-XSS-Protection "1; mode=block" always;

    # Proxy to container
    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;

        # Required for Socket.io
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";

        # Standard proxy headers
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # Timeouts
        proxy_connect_timeout 60s;
        proxy_send_timeout 60s;
        proxy_read_timeout 60s;
    }
}
```

Enable the site:

```bash
sudo ln -s /etc/nginx/sites-available/fivecrowns /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
```

### Caddy Configuration

Add to your `Caddyfile`:

```caddy
fivecrowns.yourdomain.com {
    reverse_proxy localhost:3000

    # Caddy handles HTTPS automatically
}
```

Reload Caddy:

```bash
sudo systemctl reload caddy
```

### Traefik Configuration

If using Traefik with container labels:

```bash
podman run -d \
    --name five-crowns \
    --restart=always \
    -p 127.0.0.1:3000:3000 \
    -v /opt/fivecrowns/data:/app/data:Z \
    --label "traefik.enable=true" \
    --label "traefik.http.routers.fivecrowns.rule=Host(\`fivecrowns.yourdomain.com\`)" \
    --label "traefik.http.routers.fivecrowns.entrypoints=websecure" \
    --label "traefik.http.routers.fivecrowns.tls.certresolver=myresolver" \
    --label "traefik.http.services.fivecrowns.loadbalancer.server.port=3000" \
    five-crowns-tracker:latest
```

## Step 6: Verify Deployment

### Check Container Status

```bash
# Podman
podman ps
podman logs five-crowns

# Systemd service
sudo systemctl status five-crowns
```

### Test Locally on Server

```bash
curl http://localhost:3000
```

### Test Through Reverse Proxy

```bash
curl https://fivecrowns.yourdomain.com
```

### Test in Browser

Navigate to `https://fivecrowns.yourdomain.com` and verify:
- [ ] Page loads correctly
- [ ] Can create a game
- [ ] Can join a game with passphrase
- [ ] Scores update in real-time across tabs
- [ ] Mobile view works properly

## Maintenance

### View Logs

```bash
# Systemd service logs
sudo journalctl -u five-crowns -f

# Container logs directly
podman logs -f five-crowns
```

### Update Application

```bash
# 1. Build new image (on dev machine or server)
podman build -t five-crowns-tracker:latest .

# 2. Restart service (systemd handles container recreation)
sudo systemctl restart five-crowns

# Or manually
podman stop five-crowns
podman rm five-crowns
# Run new container with same command
```

### Backup Database

```bash
# Manual backup
cp /opt/fivecrowns/data/fivecrowns.db \
   /opt/fivecrowns/data/backups/fivecrowns-$(date +%Y%m%d).db

# Automated daily backup (cron)
# Add to crontab: crontab -e
0 2 * * * cp /opt/fivecrowns/data/fivecrowns.db /opt/fivecrowns/data/backups/fivecrowns-$(date +\%Y\%m\%d).db
```

### Restore Database

```bash
# Stop service
sudo systemctl stop five-crowns

# Restore backup
cp /opt/fivecrowns/data/backups/fivecrowns-20231201.db \
   /opt/fivecrowns/data/fivecrowns.db

# Start service
sudo systemctl start five-crowns
```

### Monitor Resource Usage

```bash
# Container stats
podman stats five-crowns

# System resources
htop
df -h /opt/fivecrowns/data
```

## Troubleshooting

### Container Won't Start

```bash
# Check logs
sudo journalctl -u five-crowns -n 50

# Verify image exists
podman images | grep five-crowns

# Check port availability
sudo netstat -tlnp | grep 3000
```

### Database Permission Issues

```bash
# Fix permissions
sudo chown -R $USER:$USER /opt/fivecrowns/data
chmod 644 /opt/fivecrowns/data/fivecrowns.db
```

### Socket.io Not Connecting

- Verify reverse proxy WebSocket configuration
- Check firewall rules (allow port 443/80)
- Verify `Upgrade` and `Connection` headers in proxy config
- Check browser console for connection errors

### High Memory Usage

```bash
# Restart container to clear memory
sudo systemctl restart five-crowns

# Check for memory leaks in logs
```

## Security Checklist

- [ ] Run container as non-root user
- [ ] Use HTTPS with valid certificate
- [ ] Keep Node.js and dependencies updated
- [ ] Regular database backups
- [ ] Firewall configured (only allow 80/443, SSH)
- [ ] Disable SSH password authentication (use keys)
- [ ] Monitor logs for suspicious activity
- [ ] Consider fail2ban for brute force protection

## Performance Tuning

### For Heavy Usage

If you expect many concurrent games:

```bash
# Increase container resources
podman run -d \
    --memory=512m \
    --cpus=1.0 \
    # ... other flags
```

### Nginx Optimization

Add to nginx config:

```nginx
# Enable gzip compression
gzip on;
gzip_types text/plain text/css application/json application/javascript;

# Browser caching for static assets
location ~* \.(js|css|png|jpg|jpeg|gif|ico)$ {
    expires 1y;
    add_header Cache-Control "public, immutable";
}
```

## Monitoring

### Simple Health Check

```bash
# Add to cron for periodic checks
*/5 * * * * curl -f http://localhost:3000 || systemctl restart five-crowns
```

### Log Rotation

Systemd handles this automatically, but verify:

```bash
# Check journal size
sudo journalctl --disk-usage

# Limit journal size
sudo journalctl --vacuum-size=100M
```

## Scaling Considerations

This single-container deployment is sufficient for:
- Up to 50 concurrent games
- 100+ active players
- Typical family/friend group usage

If you need more capacity, consider:
- Replace SQLite with PostgreSQL
- Add Redis for Socket.io scaling
- Deploy multiple containers behind load balancer
