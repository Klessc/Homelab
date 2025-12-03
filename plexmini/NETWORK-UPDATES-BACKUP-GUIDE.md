# Network, Updates, and Backup Guide

## 🌐 Custom Network: "proxy"

### What Is It?
A Docker bridge network that connects all your containers together in an isolated network.

### Why Use It?

**1. Container Name Resolution**
```yaml
# Instead of this (using IP addresses):
Sonarr → Download Client: http://192.168.1.100:8082

# You can do this (using container names):
Sonarr → Download Client: http://gluetun:8082
```

**2. Network Isolation**
- Your media stack is isolated from other Docker containers
- Better security than the default bridge network
- Containers can't communicate with things outside the network unless you allow it

**3. Future-Proof for Reverse Proxy**
- Easy to add Nginx Proxy Manager or Traefik later
- Set up SSL certificates and domain names
- Access services like: https://radarr.yourdomain.com

**4. Cleaner Configuration**
- No need to remember IP addresses
- Service names work everywhere
- Makes configuration files more portable

### Network Configuration in docker-compose.yml

```yaml
networks:
  proxy:
    name: proxy
    driver: bridge
```

All services join this network with:
```yaml
services:
  sonarr:
    networks:
      - proxy
```

### Special Cases

**Plex**: Uses `network_mode: host`
- Required for local network discovery
- Can't be on custom network
- Other services can still reach it via your host IP

**qBittorrent**: Uses `network_mode: "service:gluetun"`
- Shares Gluetun's network for VPN protection
- Accessed through Gluetun on the proxy network
- This is intentional for the VPN killswitch

### Testing Network Connectivity

```bash
# Test if Sonarr can reach Radarr by name
docker exec sonarr ping -c 3 radarr

# Test if Radarr can reach qBittorrent (via gluetun)
docker exec radarr ping -c 3 gluetun

# Test web connectivity
docker exec sonarr wget -qO- http://radarr:7878
docker exec radarr wget -qO- http://gluetun:8082
```

### Adding More Services to the Network

If you add new containers later, just add them to the network:

```yaml
new-service:
  image: some/image
  networks:
    - proxy
  # ... rest of config
```

## 🔄 Automatic Updates: Watchtower

### What Is Watchtower?

Watchtower automatically updates your Docker containers by:
1. Checking for new image versions on Docker Hub
2. Pulling the new images
3. Stopping old containers
4. Starting new containers with same config
5. Removing old images (saves disk space)

### Why Use It?

- ✅ **Security**: Get security patches automatically
- ✅ **Features**: Always have latest features and bug fixes
- ✅ **Convenience**: No manual update commands needed
- ✅ **Notifications**: Get notified when updates happen
- ✅ **Scheduled**: Updates happen when you want (e.g., 4 AM)

### Configuration Options

#### Basic Schedule
```yaml
# Check for updates at 4 AM daily
- WATCHTOWER_SCHEDULE=0 0 4 * * *

# Check every Sunday at 2 AM
- WATCHTOWER_SCHEDULE=0 0 2 * * 0

# Check every 6 hours
- WATCHTOWER_SCHEDULE=0 0 */6 * * *
```

Cron format: `second minute hour day month weekday`

#### Cleanup Old Images
```yaml
- WATCHTOWER_CLEANUP=true  # Remove old images after update (recommended)
```

#### Monitor-Only Mode (No Auto-Update)
```yaml
- WATCHTOWER_MONITOR_ONLY=true  # Only notify, don't update
```

Useful if you want to review updates before applying them.

#### Email Notifications

Set up email alerts when updates occur:

```yaml
environment:
  - WATCHTOWER_NOTIFICATIONS=email
  - WATCHTOWER_NOTIFICATION_EMAIL_FROM=watchtower@yourdomain.com
  - WATCHTOWER_NOTIFICATION_EMAIL_TO=your-email@example.com
  - WATCHTOWER_NOTIFICATION_EMAIL_SERVER=smtp.gmail.com
  - WATCHTOWER_NOTIFICATION_EMAIL_SERVER_PORT=587
  - WATCHTOWER_NOTIFICATION_EMAIL_SERVER_USER=your-email@gmail.com
  - WATCHTOWER_NOTIFICATION_EMAIL_SERVER_PASSWORD=your-app-password
```

**For Gmail**, you'll need an App Password:
1. Go to Google Account → Security
2. Enable 2-Step Verification
3. Generate App Password
4. Use that password instead of your regular password

#### Discord Notifications

Get updates in a Discord channel:

```yaml
environment:
  - WATCHTOWER_NOTIFICATIONS=shoutrrr
  - WATCHTOWER_NOTIFICATION_URL=discord://token@webhookid
```

To get your Discord webhook:
1. Discord Server Settings → Integrations → Webhooks
2. Create Webhook
3. Copy the webhook URL
4. Format: `discord://TOKEN@WEBHOOKID` (extract from URL)

#### Selective Updates (Recommended)

Only update containers you explicitly allow:

**In Watchtower:**
```yaml
environment:
  - WATCHTOWER_LABEL_ENABLE=true
```

**Then label containers you want to auto-update:**
```yaml
sonarr:
  image: lscr.io/linuxserver/sonarr:latest
  labels:
    - "com.centurylinklabs.watchtower.enable=true"
```

**Containers without the label won't be updated automatically.**

#### Exclude Specific Containers

To prevent a container from being updated:

```yaml
plex:
  image: lscr.io/linuxserver/plex:latest
  labels:
    - "com.centurylinklabs.watchtower.enable=false"
```

### Manual Updates (If Not Using Watchtower)

```bash
# Update all containers
docker-compose pull
docker-compose up -d

# Update specific container
docker-compose pull sonarr
docker-compose up -d sonarr

# View available updates without applying
docker-compose pull
docker images
```

### Watchtower Logs

```bash
# View what Watchtower is doing
docker logs -f watchtower

# See recent updates
docker logs --tail 100 watchtower
```

### Example Watchtower Notification

```
Watchtower Update Report

Updated Containers:
✅ sonarr: 4.0.0.748 → 4.0.0.749
✅ radarr: 5.2.6.8376 → 5.2.6.8400

Skipped Containers:
⏭️ plex: Already up to date
⏭️ qbittorrent: Excluded by label

Time: 2024-12-02 04:00:00
```

## 💾 Automated Backups: Duplicati

### What Is Duplicati?

Duplicati is a free, open-source backup solution that:
- Creates encrypted, compressed backups
- Supports incremental backups (only changes)
- Works with 20+ cloud providers and local storage
- Has a user-friendly web interface
- Schedules automatic backups
- Allows easy restores

### Why Use It?

**Protect Against**:
- 💥 Hardware failure (disk dies)
- 🔥 Accidental deletion
- 🐛 Container corruption
- ⚠️ Bad updates
- 🏚️ Complete system failure

**What It Backs Up** (ONLY configs, not media!):
- Plex database and settings
- Sonarr/Radarr/Prowlarr configurations
- qBittorrent/SABnzbd settings
- All indexers and custom formats
- Docker compose file
- Any custom scripts

**What It DOESN'T Back Up**:
- Media files (too large, easily replaceable)
- Download folders (temporary)
- Docker images (can be re-pulled)

### Initial Setup

1. **Start Duplicati**:
   ```bash
   docker-compose up -d duplicati
   ```

2. **Access Web UI**:
   - Go to: http://YOUR_IP:8200
   - Set a password (SAVE THIS!)

3. **Create First Backup**:

   **Step 1: General Settings**
   - Name: "Media Server Configs"
   - Encryption: AES-256
   - Passphrase: (STRONG PASSWORD - SAVE IT SAFELY!)

   **Step 2: Destination**
   
   Choose one:
   
   **Option A: Local/NAS Backup**
   ```
   Destination: Local folder or drive
   Path: /backups
   ```
   
   **Option B: Google Drive**
   ```
   Destination: Google Drive
   Folder: /Backups/MediaServer
   (Will prompt for Google login)
   ```
   
   **Option C: AWS S3**
   ```
   Destination: S3 Compatible
   Bucket: your-backup-bucket
   Folder: mediaserver
   Access Key & Secret: (from AWS)
   ```
   
   Other supported: Dropbox, OneDrive, BackBlaze B2, SFTP, FTP, and more!

   **Step 3: Source Data**
   - Source: `/source`
   - Exclude these folders:
     ```
     */duplicati/*
     */cache/*
     */logs/*
     */tmp/*
     */transcodes/*
     */*.log
     ```

   **Step 4: Schedule**
   - Frequency: Daily
   - Time: 3:00 AM (before Watchtower at 4 AM)
   - Keep: 30 backups (1 month of history)

   **Step 5: Options (Advanced)**
   - Backup retention:
     - Keep all backups: 7 days
     - Keep one backup per day: 30 days
     - Keep one backup per week: 52 weeks
     - Keep one backup per month: 12 months
   - Upload volume size: 50 MB (for cloud backups)
   - Compression: Default

4. **Test Backup**:
   - Click "Run now" to start first backup
   - Monitor progress
   - Verify completion (should take 5-30 min depending on size)

### Backup Strategy

**Recommended Schedule**:
```
3:00 AM - Duplicati backup runs (before updates)
4:00 AM - Watchtower updates run (after backup)
```

This ensures you have a backup BEFORE any updates that might break things.

**Storage Requirements**:
- First backup: 2-10 GB (full backup of all configs)
- Daily incremental: 10-100 MB (only changes)
- 30 days of backups: 5-15 GB total

**Retention Policy**:
- Keep daily backups: 7 days
- Keep weekly backups: 1 month
- Keep monthly backups: 1 year

### Restoring from Backup

#### Full Restore (System Failure)

1. Reinstall Docker and Docker Compose
2. Recreate directory structure
3. Go to Duplicati: http://YOUR_IP:8200
4. Click "Restore"
5. Select backup destination (local/cloud)
6. Enter encryption password
7. Choose backup version (usually latest)
8. Select all files to restore
9. Restore to original location: `/source`
10. Restart all containers:
    ```bash
    docker-compose down
    docker-compose up -d
    ```

#### Restore Single Container (e.g., Plex Corruption)

1. Stop Plex: `docker-compose stop plex`
2. Delete corrupted config: `rm -rf ./plex/config/*`
3. Duplicati → Restore
4. Select only `plex/config/*` folder
5. Restore to: `/source/plex/config`
6. Restart Plex: `docker-compose start plex`

#### Restore to Different Location (Testing)

1. Duplicati → Restore
2. Select files/folders
3. Change restore path: `/source-test`
4. Verify files before using

### Backup Verification

**Monthly Verification** (Recommended):
1. Go to Duplicati
2. Click "Database" → "Verify files"
3. Runs integrity check on backups
4. Ensures backups aren't corrupted

**Test Restore** (Every 6 months):
1. Create test directory: `/tmp/restore-test`
2. Restore random files to test directory
3. Verify files are intact
4. Delete test directory

### Duplicati Configuration File

Your Duplicati config itself is in `./duplicati/config` - back THIS up separately!

**Manual backup of Duplicati config**:
```bash
# Backup Duplicati settings
cp -r ./duplicati/config ~/duplicati-config-backup-$(date +%Y%m%d)

# Or include in your regular tar backup
tar -czf backup-$(date +%Y%m%d).tar.gz ./duplicati
```

### Cloud Storage Recommendations

**Free Tiers**:
- Google Drive: 15 GB free
- Dropbox: 2 GB free
- OneDrive: 5 GB free
- BackBlaze B2: First 10 GB free

**Paid Options** (Cost-Effective):
- BackBlaze B2: $0.005/GB/month (~$1/month for 200 GB)
- Wasabi: $5.99/month for 1 TB
- AWS S3 Glacier: $0.004/GB/month (slow retrieval)

**Best for Media Configs**:
- **BackBlaze B2**: Cheap, reliable, fast
- **Google Drive**: Easy, familiar, included with Google account
- **Local + Cloud**: Duplicati supports multiple destinations!

### Multi-Destination Backups (Recommended)

Back up to BOTH local and cloud for maximum safety:

1. Create first backup to local: `/backups`
2. Create second backup to cloud: Google Drive
3. Same source, different destinations
4. If local drive fails, you have cloud
5. If cloud account issues, you have local

**In Duplicati**:
- Create Backup #1: Local (/backups)
- Create Backup #2: Google Drive
- Both scheduled for 3 AM daily

## 🔒 Security Considerations

### Backup Security
- ✅ Always encrypt Duplicati backups
- ✅ Use strong encryption password
- ✅ Store encryption password in password manager
- ✅ Test restore process regularly
- ⚠️ Never commit encryption password to git

### Network Security
- ✅ Custom network isolates services
- ✅ VPN protects download traffic
- ✅ Authentication enabled on all services
- ⚠️ Don't expose services directly to internet

### Update Security
- ✅ Watchtower provides security patches
- ✅ Backups protect against bad updates
- ✅ Can rollback if update breaks something
- ⚠️ Test critical updates in monitor-only mode first

## 📊 Monitoring Your Stack

### Check Everything Is Running
```bash
docker-compose ps
```

Should show:
- All containers: "Up X minutes/hours"
- No "Restarting" or "Exited" status

### Check Recent Updates
```bash
docker logs --tail 50 watchtower
```

### Check Latest Backup
```bash
docker logs --tail 50 duplicati
```

Or visit Duplicati web UI: http://YOUR_IP:8200

### Check Network Connectivity
```bash
docker network inspect proxy
```

Shows all containers on the network.

### Resource Usage
```bash
docker stats
```

Shows CPU, memory, network usage for all containers.

## 🚨 Disaster Recovery Plan

**If Everything Breaks**:

1. **Stop all containers**:
   ```bash
   docker-compose down
   ```

2. **Restore from backup**:
   - Access Duplicati (might need to reinstall)
   - Restore all configs to original location
   - Restore docker-compose file

3. **Restart stack**:
   ```bash
   docker-compose up -d
   ```

4. **Verify services**:
   - Check each service web UI
   - Test downloads
   - Check Plex library

5. **If still broken**:
   - Restore from older backup version
   - Check Duplicati for multiple restore points
   - Restore pre-update backup (before Watchtower ran)

## 📋 Maintenance Checklist

**Weekly**:
- [ ] Check Duplicati backup status
- [ ] Review Watchtower update logs
- [ ] Verify all containers running

**Monthly**:
- [ ] Run Duplicati backup verification
- [ ] Check disk space usage
- [ ] Clean up Docker: `docker system prune`
- [ ] Review and update compose file if needed

**Every 6 Months**:
- [ ] Test full restore from backup
- [ ] Update Duplicati retention policy
- [ ] Review Watchtower schedule
- [ ] Check for docker-compose.yml updates

## 💡 Pro Tips

1. **Backup Before Major Changes**
   ```bash
   # Manual backup before big update
   docker exec duplicati duplicati.commandline-tool backup --backup-id=1 --run-now
   ```

2. **Exclude Plex from Auto-Update**
   - Plex updates can be disruptive during playback
   - Use label to exclude from Watchtower
   - Update Plex manually when convenient

3. **Monitor Backup Size**
   - If backups get huge (>20 GB), check for log files
   - Add more exclusions to Duplicati
   - Plex cache can grow large - exclude it

4. **Notifications Are Your Friend**
   - Set up Discord/Email notifications for both:
     - Watchtower (updates)
     - Duplicati (backup success/failure)
   - You'll know immediately if something breaks

5. **Version Pinning (Advanced)**
   Instead of `:latest`, pin versions:
   ```yaml
   sonarr:
     image: lscr.io/linuxserver/sonarr:4.0.0.748
   ```
   This prevents auto-updates. Update manually by changing version number.

---

**Questions?** Check the main SETUP-GUIDE.md or QUICK-REFERENCE.md for more details!
