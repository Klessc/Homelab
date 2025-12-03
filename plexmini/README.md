# 🎬 Complete Plex Media Server Stack - Documentation Index

## 📦 What You've Got

This is a complete, production-ready Docker stack for a Plex media server with:
- ✅ **Trash Guides compliant** (hardlinks for instant imports, 50% disk space savings)
- ✅ **Custom isolated network** (better security and organization)
- ✅ **Automatic updates** via Watchtower (stay secure and up-to-date)
- ✅ **Automated encrypted backups** via Duplicati (disaster recovery ready)
- ✅ **VPN protection** for torrents (privacy and security)
- ✅ **Full automation** (request → download → import → stream)

## 🚀 Quick Start (TL;DR)

1. **Read**: `TRASH-GUIDES-SETUP.md` (most important!)
2. **Edit**: `docker-compose-enhanced.yml` (change paths, VPN, PUID/PGID, timezone)
3. **Create folders**: Follow the folder structure in setup guide
4. **Start**: `docker-compose -f docker-compose-enhanced.yml up -d`
5. **Configure**: Follow setup guide for each service

## 📚 Documentation Files Guide

### 🎯 START HERE

**1. [docker-compose-enhanced.yml](computer:///mnt/user-data/outputs/docker-compose-enhanced.yml)** ⭐
- **What**: Your main Docker Compose file (USE THIS ONE!)
- **When**: This is what you'll actually use to start your stack
- **Key Features**:
  - Trash Guides compliant unified `/data` structure
  - Custom `proxy` network for all services
  - Watchtower for automatic updates
  - Duplicati for automated backups
  - All services properly configured

**2. [TRASH-GUIDES-SETUP.md](computer:///mnt/user-data/outputs/TRASH-GUIDES-SETUP.md)** ⭐⭐⭐
- **What**: THE MOST IMPORTANT GUIDE - Step-by-step setup instructions
- **When**: Read this FIRST before starting anything
- **Covers**:
  - Creating the unified `/data` folder structure
  - Configuring each service (Plex, Sonarr, Radarr, etc.)
  - Setting up hardlinks properly
  - Verifying everything works
  - Detailed configuration for download clients

### 🔧 Reference Guides

**3. [NETWORK-UPDATES-BACKUP-GUIDE.md](computer:///mnt/user-data/outputs/NETWORK-UPDATES-BACKUP-GUIDE.md)**
- **What**: Complete guide for the proxy network, Watchtower, and Duplicati
- **When**: After basic setup, when configuring backups and updates
- **Covers**:
  - How the custom network works
  - Configuring Watchtower schedules and notifications
  - Setting up Duplicati backups (local and cloud)
  - Disaster recovery procedures

**4. [ENHANCED-QUICK-REFERENCE.md](computer:///mnt/user-data/outputs/ENHANCED-QUICK-REFERENCE.md)**
- **What**: Command cheat sheet for daily operations
- **When**: Keep this handy for quick troubleshooting
- **Covers**:
  - Docker commands
  - Network testing
  - Watchtower and Duplicati commands
  - Troubleshooting steps
  - Maintenance tasks

**5. [ARCHITECTURE-DIAGRAM.md](computer:///mnt/user-data/outputs/ARCHITECTURE-DIAGRAM.md)**
- **What**: Visual diagrams of the entire system
- **When**: To understand how everything connects
- **Covers**:
  - Network architecture diagram
  - Data flow visualization
  - Security layers
  - Port reference table

### 📖 Educational/Comparison Guides

**6. [SETUP-COMPARISON.md](computer:///mnt/user-data/outputs/SETUP-COMPARISON.md)**
- **What**: Comparison between standard and Trash Guides setups
- **When**: If you want to understand WHY Trash Guides is better
- **Covers**:
  - Performance differences
  - Disk space savings
  - Migration guide from standard setup
  - When to use each approach

**7. [SETUP-GUIDE.md](computer:///mnt/user-data/outputs/SETUP-GUIDE.md)**
- **What**: General setup guide (older, less detailed)
- **When**: Optional reading; TRASH-GUIDES-SETUP.md is better
- **Note**: Use the Trash Guides setup guide instead

**8. [QUICK-REFERENCE.md](computer:///mnt/user-data/outputs/QUICK-REFERENCE.md)**
- **What**: Basic command reference (older version)
- **When**: Optional; ENHANCED-QUICK-REFERENCE.md is more complete
- **Note**: Use the enhanced version instead

### 📄 Alternative Compose Files (For Reference Only)

**9. [docker-compose.yml](computer:///mnt/user-data/outputs/docker-compose.yml)**
- **What**: Original standard setup (NOT RECOMMENDED)
- **Why not**: No hardlinks, wastes disk space, slow imports
- **Use instead**: docker-compose-enhanced.yml

**10. [docker-compose-trash-guide.yml](computer:///mnt/user-data/outputs/docker-compose-trash-guide.yml)**
- **What**: Trash Guides setup WITHOUT network, Watchtower, Duplicati
- **Why not**: Missing important features
- **Use instead**: docker-compose-enhanced.yml

## 🎯 Recommended Reading Order

### For First-Time Setup:
1. **TRASH-GUIDES-SETUP.md** - Read completely before starting
2. Edit **docker-compose-enhanced.yml** with your settings
3. **ARCHITECTURE-DIAGRAM.md** - Understand the system
4. **NETWORK-UPDATES-BACKUP-GUIDE.md** - Configure backups/updates
5. **ENHANCED-QUICK-REFERENCE.md** - Bookmark for daily use

### For Understanding Why:
1. **SETUP-COMPARISON.md** - Why Trash Guides matters
2. **ARCHITECTURE-DIAGRAM.md** - How it all works together

### For Troubleshooting:
1. **ENHANCED-QUICK-REFERENCE.md** - Common commands
2. **NETWORK-UPDATES-BACKUP-GUIDE.md** - Network and backup issues
3. **TRASH-GUIDES-SETUP.md** - Configuration verification

## ⚙️ What You Need to Change

Before starting, you MUST customize these in `docker-compose-enhanced.yml`:

### Required Changes:
1. ✏️ **PUID and PGID** (all services)
   - Run `id -u` and `id -g` on your system
   - Replace `1000` with your actual IDs

2. ✏️ **Timezone** (all services)
   - Replace `America/New_York` with your timezone
   - List available: `timedatectl list-timezones`

3. ✏️ **Volume Paths** (all services)
   - Replace `/path/to/data` with your actual data directory
   - Must be the SAME path for all services (for hardlinks!)
   - Example: `/mnt/storage/data`

4. ✏️ **VPN Configuration** (gluetun service)
   - `VPN_SERVICE_PROVIDER`: Your VPN (nordvpn, pia, mullvad, etc.)
   - `OPENVPN_USER`: Your VPN username
   - `OPENVPN_PASSWORD`: Your VPN password
   - `SERVER_REGIONS`: Preferred server location
   - `FIREWALL_OUTBOUND_SUBNETS`: Your local network (usually 192.168.1.0/24)

5. ✏️ **Backup Destination** (duplicati service)
   - `/path/to/backup/destination:/backups` - Where to store backups
   - Or configure cloud storage in Duplicati web UI

### Optional Changes:
- Watchtower schedule (default: 4 AM daily)
- Watchtower notifications (email, Discord)
- Port numbers (if you have conflicts)
- Service selections (comment out services you don't need)

## 🏗️ Folder Structure You Need to Create

Before starting containers, create this structure:

```bash
# Your config directory (usually where docker-compose.yml is)
./
├── plex/config/
├── sonarr/config/
├── radarr/config/
├── prowlarr/config/
├── sabnzbd/config/
├── qbittorrent/config/
├── gluetun/
├── overseerr/config/
├── bazarr/config/
├── duplicati/config/
└── docker-compose-enhanced.yml

# Your unified data directory (change path as needed)
/path/to/data/
├── torrents/
│   ├── movies/
│   ├── tv/
│   └── incomplete/
├── usenet/
│   ├── movies/
│   ├── tv/
│   └── incomplete/
└── media/
    ├── movies/
    └── tv/
```

Quick create command:
```bash
# Create config dirs
mkdir -p ./{plex,sonarr,radarr,prowlarr,sabnzbd,qbittorrent,gluetun,overseerr,bazarr,duplicati}/config

# Create data structure
DATA_DIR="/path/to/data"  # CHANGE THIS!
mkdir -p $DATA_DIR/{torrents/{movies,tv,incomplete},usenet/{movies,tv,incomplete},media/{movies,tv}}
chmod -R 775 $DATA_DIR
```

## 🎬 Complete Setup Workflow

### Phase 1: Preparation (15 minutes)
1. Read TRASH-GUIDES-SETUP.md
2. Create folder structure (above)
3. Edit docker-compose-enhanced.yml
4. Get VPN credentials ready

### Phase 2: Start Stack (5 minutes)
```bash
# Start everything
docker-compose -f docker-compose-enhanced.yml up -d

# Verify all running
docker-compose ps

# Check logs
docker-compose logs -f
```

### Phase 3: Configure Services (1-2 hours)
Follow TRASH-GUIDES-SETUP.md in this order:
1. Plex (add libraries)
2. Prowlarr (add indexers and apps) **DO THIS FIRST!**
3. qBittorrent (change password, set categories)
4. SABnzbd (add usenet provider, set categories)
5. Sonarr (quality profiles, download clients)
6. Radarr (quality profiles, download clients)
7. Overseerr (connect to Sonarr/Radarr)
8. Bazarr (add providers, connect to *arr apps)
9. Duplicati (create first backup)

### Phase 4: Test & Verify (30 minutes)
1. Add a test movie in Radarr
2. Verify it downloads
3. Check hardlinks: `ls -li /path/to/data/torrents/movies/*.mkv`
4. Verify appears in Plex
5. Check VPN: `docker exec gluetun wget -qO- ifconfig.me`
6. Run Duplicati backup manually
7. Test Watchtower notifications (if configured)

### Phase 5: Ongoing (Automated!)
- 3:00 AM daily: Duplicati backs up configs
- 4:00 AM daily: Watchtower updates containers
- Continuous: Sonarr/Radarr monitor and download
- Continuous: Plex serves media

## 🔐 Security Checklist

- [ ] Changed qBittorrent password (default: admin/adminadmin)
- [ ] Set strong Duplicati encryption password
- [ ] Enabled authentication on Sonarr/Radarr/Prowlarr
- [ ] Verified VPN is working (IP check)
- [ ] Configured backup notifications
- [ ] Configured update notifications
- [ ] All services on proxy network
- [ ] Firewall configured (if applicable)

## 🎯 Key Benefits of This Setup

✅ **50% Disk Space Savings** - Hardlinks prevent file duplication
✅ **Instant Imports** - No waiting for copies, files appear immediately
✅ **Automated Updates** - Watchtower keeps everything secure
✅ **Disaster Recovery** - Duplicati encrypted backups
✅ **Privacy** - VPN for all torrent traffic
✅ **Isolated** - Custom network for better security
✅ **Production Ready** - Follows industry best practices (Trash Guides)

## 🆘 Getting Help

**If something doesn't work:**
1. Check logs: `docker-compose logs -f [service]`
2. See ENHANCED-QUICK-REFERENCE.md for troubleshooting
3. Check NETWORK-UPDATES-BACKUP-GUIDE.md for network issues
4. Verify hardlinks: Read TRASH-GUIDES-SETUP.md verification section

**Resources:**
- Trash Guides: https://trash-guides.info/
- Servarr Wiki: https://wiki.servarr.com/
- r/Plex: https://reddit.com/r/plex
- r/Sonarr: https://reddit.com/r/sonarr
- r/Radarr: https://reddit.com/r/radarr

## 📊 What's Included

### Core Services:
- **Plex** - Media streaming server
- **Sonarr** - TV show automation
- **Radarr** - Movie automation
- **Prowlarr** - Indexer management
- **qBittorrent** - Torrents (via VPN)
- **SABnzbd** - Usenet
- **Gluetun** - VPN client with killswitch

### Bonus Services:
- **Overseerr** - User request interface
- **Bazarr** - Automatic subtitles
- **FlareSolverr** - Cloudflare bypass

### Management Services:
- **Watchtower** - Automatic updates
- **Duplicati** - Encrypted backups

### Infrastructure:
- **Proxy Network** - Isolated container communication
- **Unified /data** - Hardlink support
- **Automated Schedule** - Backups before updates

## 🎉 Final Notes

This is a **complete, production-ready setup** that follows best practices:
- ✅ Trash Guides compliant
- ✅ Secure (VPN, network isolation)
- ✅ Automated (updates, backups)
- ✅ Efficient (hardlinks, space savings)
- ✅ Reliable (disaster recovery ready)

**Start with TRASH-GUIDES-SETUP.md and you'll be streaming in a few hours!**

Good luck with your new media server! 🚀🎬🍿

---

**Quick Links:**
- [Start Here: Trash Guides Setup](computer:///mnt/user-data/outputs/TRASH-GUIDES-SETUP.md)
- [Main Compose File](computer:///mnt/user-data/outputs/docker-compose-enhanced.yml)
- [Quick Reference](computer:///mnt/user-data/outputs/ENHANCED-QUICK-REFERENCE.md)
