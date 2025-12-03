# Enhanced Stack - Quick Reference

## 🚀 Essential Commands

### Starting and Managing Stack
```bash
# Start all services
docker-compose -f docker-compose-enhanced.yml up -d

# Stop all services
docker-compose down

# Restart everything
docker-compose restart

# Restart specific service
docker-compose restart sonarr

# View running containers
docker-compose ps

# Check resource usage
docker stats
```

### Viewing Logs
```bash
# Follow logs for all containers
docker-compose logs -f

# Specific container logs
docker-compose logs -f sonarr
docker-compose logs -f watchtower
docker-compose logs -f duplicati

# Last 100 lines
docker-compose logs --tail=100 radarr

# Logs since 1 hour ago
docker-compose logs --since 1h
```

## 🌐 Network Commands

### Check Network Status
```bash
# List all Docker networks
docker network ls

# Inspect proxy network
docker network inspect proxy

# See which containers are on proxy network
docker network inspect proxy | grep Name
```

### Test Container Connectivity
```bash
# Test if Sonarr can reach Radarr
docker exec sonarr ping -c 3 radarr

# Test if Radarr can reach qBittorrent (via gluetun)
docker exec radarr ping -c 3 gluetun

# Test web connectivity
docker exec sonarr wget -qO- http://radarr:7878/api/v3/system/status
docker exec radarr curl -s http://gluetun:8082

# DNS resolution test
docker exec sonarr nslookup radarr
```

### Network Troubleshooting
```bash
# Recreate network
docker-compose down
docker network rm proxy
docker network create proxy
docker-compose up -d

# Force container to rejoin network
docker-compose stop sonarr
docker-compose up -d sonarr
```

## 🔄 Watchtower Commands

### Check Watchtower Status
```bash
# View Watchtower logs
docker logs watchtower

# Follow Watchtower activity
docker logs -f watchtower

# Last 50 lines
docker logs --tail=50 watchtower

# Check what would be updated (if monitor-only mode)
docker exec watchtower /watchtower --run-once --monitor-only
```

### Manual Update Triggers
```bash
# Force Watchtower to run now
docker exec watchtower /watchtower --run-once

# Update specific container manually
docker-compose pull sonarr
docker-compose up -d sonarr

# Update all containers manually
docker-compose pull
docker-compose up -d
```

### Watchtower Configuration Changes
```bash
# Edit watchtower environment variables
nano docker-compose-enhanced.yml
# (Edit the watchtower section)

# Restart watchtower to apply changes
docker-compose restart watchtower
```

### Check Container Update Status
```bash
# See if newer images are available
docker-compose pull --dry-run

# Compare local vs remote image digests
docker inspect --format='{{.RepoDigests}}' lscr.io/linuxserver/sonarr:latest
```

## 💾 Duplicati Commands

### Access Duplicati
```bash
# Open web UI
http://YOUR_IP:8200

# View Duplicati logs
docker logs duplicati

# Follow backup activity
docker logs -f duplicati
```

### Manual Backup Operations
```bash
# Trigger backup manually (via web UI)
# Or use Duplicati CLI:

# Run backup now
docker exec duplicati duplicati-cli backup

# List backups
docker exec duplicati duplicati-cli list-backups

# Verify backup integrity
docker exec duplicati duplicati-cli verify
```

### Backup Management
```bash
# Check backup size
du -sh /path/to/backups/*

# List recent backups
ls -lht /path/to/backups/ | head -10

# Check config folders size (what gets backed up)
du -sh ./plex ./sonarr ./radarr ./prowlarr ./qbittorrent ./sabnzbd
```

### Quick Restore
```bash
# Full restore via web UI is recommended
# For emergency config restore:

# 1. Stop all services
docker-compose down

# 2. Restore from Duplicati backup or tar
tar -xzf backup-20241202.tar.gz -C ./

# 3. Fix permissions
sudo chown -R $USER:$USER ./*

# 4. Restart services
docker-compose up -d
```

## 🔐 VPN Status Checks

### Verify VPN Connection
```bash
# Check qBittorrent is using VPN IP (not your real IP)
docker exec gluetun wget -qO- ifconfig.me

# Check VPN connection status
docker logs gluetun | grep "ip address"

# Check gluetun is running
docker ps | grep gluetun

# Test external connectivity through VPN
docker exec gluetun ping -c 3 google.com
```

### VPN Troubleshooting
```bash
# Restart VPN
docker-compose restart gluetun

# Check VPN credentials
docker exec gluetun printenv | grep VPN

# View VPN connection logs
docker logs --tail=100 gluetun

# Change VPN server region (edit compose file)
nano docker-compose-enhanced.yml
# Change SERVER_REGIONS value
docker-compose up -d gluetun
```

## 📊 Service URLs (Quick Access)

| Service | URL | Notes |
|---------|-----|-------|
| **Media Management** |
| Plex | http://YOUR_IP:32400/web | Main media server |
| Sonarr | http://YOUR_IP:8989 | TV show automation |
| Radarr | http://YOUR_IP:7878 | Movie automation |
| Prowlarr | http://YOUR_IP:9696 | Indexer manager |
| Overseerr | http://YOUR_IP:5055 | Request interface |
| Bazarr | http://YOUR_IP:6767 | Subtitle manager |
| **Download Clients** |
| qBittorrent | http://YOUR_IP:8082 | Torrent client (via VPN) |
| SABnzbd | http://YOUR_IP:8080 | Usenet client |
| **Management Tools** |
| Duplicati | http://YOUR_IP:8200 | Backup management |
| FlareSolverr | http://YOUR_IP:8191 | (API only) |

## 🔍 Health Checks

### Quick System Check
```bash
# All containers running?
docker-compose ps | grep -v "Up"

# Disk space OK?
df -h | grep -E "/$|/data"

# Any containers restarting?
docker ps --filter "status=restarting"

# Check container health
docker inspect --format='{{.State.Health.Status}}' plex
```

### Service-Specific Health Checks
```bash
# Sonarr health
curl -s http://localhost:8989/api/v3/health | jq

# Radarr health
curl -s http://localhost:7878/api/v3/health | jq

# qBittorrent status (check via gluetun)
curl -s http://localhost:8082/api/v2/app/version

# Plex status
curl -s http://localhost:32400/identity
```

## 🧹 Maintenance Commands

### Clean Up Docker
```bash
# Remove unused images (frees space)
docker image prune -a

# Remove unused volumes
docker volume prune

# Remove unused networks
docker network prune

# Full cleanup (careful!)
docker system prune -a --volumes

# See what would be removed (dry run)
docker system df
```

### Update All Services
```bash
# Pull latest images
docker-compose pull

# Recreate containers with new images
docker-compose up -d

# Clean up old images
docker image prune -a
```

### Backup Commands
```bash
# Quick manual backup
tar -czf backup-$(date +%Y%m%d-%H%M).tar.gz \
  ./plex ./sonarr ./radarr ./prowlarr \
  ./sabnzbd ./qbittorrent ./gluetun \
  ./overseerr ./bazarr ./duplicati \
  docker-compose-enhanced.yml

# Backup to external drive
rsync -av ./ /mnt/external-backup/media-server/

# Restore from backup
tar -xzf backup-20241202-0300.tar.gz -C ./
docker-compose up -d
```

## 🚨 Emergency Commands

### If Everything Is Broken
```bash
# 1. Stop all containers
docker-compose down

# 2. Check Docker daemon
sudo systemctl status docker
sudo systemctl restart docker

# 3. Recreate network
docker network rm proxy
docker network create proxy

# 4. Restart with fresh containers
docker-compose up -d --force-recreate

# 5. Check logs
docker-compose logs -f
```

### If Specific Service Won't Start
```bash
# Force recreate single container
docker-compose up -d --force-recreate sonarr

# Remove container completely and recreate
docker-compose stop sonarr
docker rm sonarr
docker-compose up -d sonarr

# Clear container cache and restart
docker-compose stop sonarr
docker system prune
docker-compose up -d sonarr
```

### Restore from Backup
```bash
# Stop services
docker-compose down

# Restore configs from Duplicati
# (Use Duplicati web UI: http://YOUR_IP:8200)

# Or restore from tar
tar -xzf backup-YYYYMMDD.tar.gz -C ./

# Fix permissions
sudo chown -R $USER:$USER ./*

# Start services
docker-compose up -d

# Verify everything works
docker-compose ps
```

## 📱 Monitoring & Notifications

### Check Notification Status
```bash
# Check if Watchtower sent notifications
docker logs watchtower | grep -i notification

# Test Duplicati notifications
# (Configure in Duplicati web UI → Settings → Reporting)

# Check for failed backups
docker logs duplicati | grep -i error
docker logs duplicati | grep -i failed
```

### Monitor Resource Usage
```bash
# Real-time stats
docker stats

# Container-specific CPU/RAM
docker stats sonarr radarr plex --no-stream

# Check disk usage
df -h
du -sh /path/to/data/*

# Check inode usage (can cause issues)
df -i
```

## 🔑 API Key Locations

### Extract API Keys from Containers
```bash
# Sonarr API Key
docker exec sonarr cat /config/config.xml | grep -oP '<ApiKey>\K[^<]+'

# Radarr API Key
docker exec radarr cat /config/config.xml | grep -oP '<ApiKey>\K[^<]+'

# Prowlarr API Key
docker exec prowlarr cat /config/config.xml | grep -oP '<ApiKey>\K[^<]+'

# SABnzbd API Key
docker exec sabnzbd cat /config/sabnzbd.ini | grep "api_key"

# Or get all at once
echo "Sonarr:  $(docker exec sonarr cat /config/config.xml | grep -oP '<ApiKey>\K[^<]+')"
echo "Radarr:  $(docker exec radarr cat /config/config.xml | grep -oP '<ApiKey>\K[^<]+')"
echo "Prowlarr: $(docker exec prowlarr cat /config/config.xml | grep -oP '<ApiKey>\K[^<]+')"
```

## 🎯 Quick Troubleshooting

### Container Won't Start
```bash
# Check logs for errors
docker-compose logs [container_name]

# Common issues:
# - Port already in use
sudo netstat -tulpn | grep [PORT]

# - Permission denied
sudo chown -R $USER:$USER ./[service]/config

# - Volume path doesn't exist
mkdir -p /path/to/data/{torrents,usenet,media}

# - Network issue
docker network inspect proxy
```

### Can't Connect to Service
```bash
# Is container running?
docker-compose ps [service_name]

# Is port open?
curl http://localhost:[PORT]

# Is firewall blocking?
sudo ufw status
sudo ufw allow [PORT]

# Try from another container
docker exec sonarr curl http://radarr:7878
```

### Hardlinks Not Working
```bash
# Check if files are hardlinked (same inode number)
ls -li /path/to/data/torrents/movies/*.mkv
ls -li /path/to/data/media/movies/*/*.mkv

# Check mount points
df -h /path/to/data

# Verify same filesystem
stat /path/to/data/torrents
stat /path/to/data/media
```

## 📋 Daily/Weekly Tasks

### Daily Check (2 minutes)
```bash
# All services up?
docker-compose ps

# Backups completed?
docker logs --since 24h duplicati | grep -i "success\|complete"

# Updates applied?
docker logs --since 24h watchtower | grep -i "updated"
```

### Weekly Maintenance (10 minutes)
```bash
# Check disk space
df -h

# Review logs for errors
docker-compose logs --since 7d | grep -i error

# Clean up Docker
docker system prune

# Verify hardlinks working
ls -li /path/to/data/torrents/movies/ | head -5
ls -li /path/to/data/media/movies/ | head -5
```

### Monthly Tasks (30 minutes)
```bash
# Test backup restore
# (Restore test file from Duplicati UI)

# Verify backup integrity
# (Duplicati UI → Database → Verify Files)

# Update docker-compose if needed
curl -L https://github.com/docker/compose/releases/latest/download/docker-compose-$(uname -s)-$(uname -m) -o /usr/local/bin/docker-compose

# Review and optimize quality profiles
# (Sonarr/Radarr → Settings → Profiles)
```

## 💡 Pro Tips

### Alias Shortcuts
Add to `~/.bashrc`:
```bash
alias dcup='docker-compose -f docker-compose-enhanced.yml up -d'
alias dcdown='docker-compose down'
alias dcrestart='docker-compose restart'
alias dclogs='docker-compose logs -f'
alias dcps='docker-compose ps'
alias dcpull='docker-compose pull && docker-compose up -d'
```

### Quick Status Script
Create `status.sh`:
```bash
#!/bin/bash
echo "=== Docker Containers ==="
docker-compose ps

echo -e "\n=== Disk Usage ==="
df -h | grep -E "/$|/data"

echo -e "\n=== Last Backup ==="
docker logs --tail 5 duplicati | grep "Backup completed"

echo -e "\n=== Last Update ==="
docker logs --tail 5 watchtower | grep "Updated"

echo -e "\n=== VPN Status ==="
docker exec gluetun wget -qO- -T 5 ifconfig.me 2>/dev/null || echo "VPN check failed"
```

Make executable: `chmod +x status.sh`
Run: `./status.sh`

---

**Quick Help**: Problems? Check logs first: `docker-compose logs -f [service]`
