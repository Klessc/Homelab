# Trash Guides Compliant Setup - Complete Guide

## 🎯 Why Follow Trash Guides?

Following Trash Guides gives you:
- ✅ **Instant imports** - No waiting for files to copy
- ✅ **50% less disk space** - Hardlinks prevent file duplication
- ✅ **Atomic moves** - Files appear instantly in Plex
- ✅ **Safer setup** - Can delete torrents/usenet files without affecting media

## 📁 Step 1: Create Your Unified Data Structure

First, create your `/data` directory structure. **Everything must be under the same parent directory!**

```bash
# CHANGE THIS to your actual storage location
# Examples: /mnt/storage/data, /media/data, /home/user/data
DATA_DIR="/path/to/data"

# Create the structure
mkdir -p $DATA_DIR/{torrents/{movies,tv,incomplete},usenet/{movies,tv,incomplete},media/{movies,tv}}

# Set permissions
sudo chown -R $USER:$USER $DATA_DIR
sudo chmod -R 775 $DATA_DIR
```

Your structure will look like this:
```
/path/to/data/
├── torrents/           # All torrent downloads
│   ├── movies/         # Movie torrents
│   ├── tv/             # TV show torrents
│   └── incomplete/     # Incomplete torrents (optional)
├── usenet/             # All usenet downloads
│   ├── movies/         # Movie usenet files
│   ├── tv/             # TV show usenet files
│   └── incomplete/     # Incomplete usenet (optional)
└── media/              # Your organized media library
    ├── movies/         # Final movie files (for Plex)
    └── tv/             # Final TV files (for Plex)
```

## 🔧 Step 2: Update docker-compose.yml

Replace `/path/to/data` in the docker-compose-trash-guide.yml with your actual data directory:

```bash
# Example: If your data is at /mnt/storage/data
# Change this line in docker-compose.yml:
- /path/to/data:/data
# To:
- /mnt/storage/data:/data
```

**CRITICAL**: Use the SAME path for ALL containers! Every service must mount the same parent directory.

## 🚀 Step 3: Start Your Stack

```bash
docker-compose -f docker-compose-trash-guide.yml up -d
```

## ⚙️ Step 4: Configure Each Service

### 📺 PLEX Configuration

1. Access Plex: http://YOUR_IP:32400/web
2. Add Libraries:
   - **Movies**: 
     - Path: `/data/media/movies`
     - Type: Movies
   - **TV Shows**:
     - Path: `/data/media/tv`
     - Type: TV Shows

### 🔍 PROWLARR Configuration (Do This First!)

1. Access Prowlarr: http://YOUR_IP:9696
2. Add Indexers (Indexers > Add Indexer)
3. Add Applications:
   - **Sonarr**:
     - Prowlarr Server: `http://sonarr:8989`
     - API Key: (from Sonarr > Settings > General)
     - Sync Categories: TV
   - **Radarr**:
     - Prowlarr Server: `http://radarr:7878`
     - API Key: (from Radarr > Settings > General)
     - Sync Categories: Movies

### 🎬 RADARR Configuration

1. Access Radarr: http://YOUR_IP:7878

2. **Settings > Media Management**:
   ```
   ✅ Rename Movies
   ✅ Replace Illegal Characters
   ✅ Use Hardlinks instead of Copy
   ✅ Import Extra Files
   
   Root Folder: /data/media/movies
   
   Recycling Bin: /data/media/.recycle (optional)
   ```

3. **Settings > Download Clients**:
   
   **qBittorrent**:
   ```
   Name: qBittorrent
   Host: gluetun
   Port: 8082
   Username: admin
   Password: (your qBittorrent password)
   Category: radarr-movies
   
   ✅ Remove Completed
   ✅ Remove Failed
   
   Remote Path Mappings:
   Host: gluetun
   Remote Path: /data/torrents/
   Local Path: /data/torrents/
   ```
   
   **SABnzbd**:
   ```
   Name: SABnzbd
   Host: sabnzbd
   Port: 8080
   API Key: (from SABnzbd > Config > General)
   Category: radarr-movies
   
   ✅ Remove Completed
   ✅ Remove Failed
   
   Remote Path Mappings:
   Host: sabnzbd
   Remote Path: /data/usenet/
   Local Path: /data/usenet/
   ```

4. **Quality Profiles** (Recommended from Trash Guides):
   - Settings > Profiles > Add
   - Name: HD-1080p
   - Upgrades Allowed: Yes
   - Upgrade Until: Bluray-1080p
   - Qualities: Bluray-1080p, WEB-1080p, WEBDL-1080p, Bluray-720p, HDTV-1080p

### 📺 SONARR Configuration

1. Access Sonarr: http://YOUR_IP:8989

2. **Settings > Media Management**:
   ```
   ✅ Rename Episodes
   ✅ Replace Illegal Characters
   ✅ Use Hardlinks instead of Copy
   ✅ Import Extra Files
   
   Root Folder: /data/media/tv
   
   Episode Naming:
   Standard Episode Format: {Series Title} - S{season:00}E{episode:00} - {Episode Title} {Quality Full}
   Daily Episode Format: {Series Title} - {Air-Date} - {Episode Title} {Quality Full}
   Anime Episode Format: {Series Title} - S{season:00}E{episode:00} - {Episode Title} {Quality Full}
   Series Folder Format: {Series Title} ({Series Year})
   Season Folder Format: Season {season:00}
   
   Recycling Bin: /data/media/.recycle (optional)
   ```

3. **Settings > Download Clients**:
   
   **qBittorrent**:
   ```
   Name: qBittorrent
   Host: gluetun
   Port: 8082
   Username: admin
   Password: (your qBittorrent password)
   Category: sonarr-tv
   
   ✅ Remove Completed
   ✅ Remove Failed
   
   Remote Path Mappings:
   Host: gluetun
   Remote Path: /data/torrents/
   Local Path: /data/torrents/
   ```
   
   **SABnzbd**:
   ```
   Name: SABnzbd
   Host: sabnzbd
   Port: 8080
   API Key: (from SABnzbd)
   Category: sonarr-tv
   
   ✅ Remove Completed
   ✅ Remove Failed
   
   Remote Path Mappings:
   Host: sabnzbd
   Remote Path: /data/usenet/
   Local Path: /data/usenet/
   ```

4. **Quality Profiles** (Recommended from Trash Guides):
   - Settings > Profiles > Add
   - Name: HD-1080p
   - Upgrades Allowed: Yes
   - Upgrade Until: Bluray-1080p
   - Qualities: Bluray-1080p, WEB-1080p, WEBDL-1080p, HDTV-1080p, Bluray-720p

### 💾 QBITTORRENT Configuration

1. Access qBittorrent: http://YOUR_IP:8082
2. Login: admin / adminadmin (CHANGE THIS IMMEDIATELY!)

3. **Settings > Downloads**:
   ```
   Default Save Path: /data/torrents
   Keep incomplete torrents in: /data/torrents/incomplete
   
   ✅ Run external program on torrent completion:
   (Leave empty unless you have custom scripts)
   ```

4. **Settings > Categories** (VERY IMPORTANT):
   - Add Category: `radarr-movies`
     - Save Path: `/data/torrents/movies`
   - Add Category: `sonarr-tv`
     - Save Path: `/data/torrents/tv`

5. **Settings > BitTorrent**:
   ```
   ✅ Enable DHT
   ✅ Enable PEX
   ✅ Enable Local Peer Discovery
   
   Seeding Limits:
   When ratio reaches: 2.0 (then pause)
   Or when seeding time reaches: 10080 minutes (7 days)
   ```

6. **Verify VPN is Working**:
   ```bash
   docker exec gluetun wget -qO- ifconfig.me
   # Should show your VPN IP, NOT your real IP!
   ```

### 📥 SABNZBD Configuration

1. Access SABnzbd: http://YOUR_IP:8080
2. Complete the Quick Setup Wizard
3. Add your Usenet provider (Settings > Servers)

4. **Settings > Folders**:
   ```
   Temporary Download Folder: /data/usenet/incomplete
   Completed Download Folder: /data/usenet
   ```

5. **Settings > Categories** (VERY IMPORTANT):
   - Category: `radarr-movies`
     - Folder/Path: `movies`
     - Priority: Normal
   - Category: `sonarr-tv`
     - Folder/Path: `tv`
     - Priority: Normal

6. **Settings > Switches**:
   ```
   ✅ Direct Unpack
   ✅ Pause on Post-processing
   ❌ Check before download (unless you have quota limits)
   ```

### 🎭 OVERSEERR Configuration

1. Access Overseerr: http://YOUR_IP:5055
2. Sign in with Plex
3. **Add Sonarr**:
   ```
   Hostname/IP: sonarr
   Port: 8989
   API Key: (from Sonarr)
   
   Quality Profile: HD-1080p
   Root Folder: /data/media/tv
   ```

4. **Add Radarr**:
   ```
   Hostname/IP: radarr
   Port: 7878
   API Key: (from Radarr)
   
   Quality Profile: HD-1080p
   Root Folder: /data/media/movies
   ```

### 📝 BAZARR Configuration

1. Access Bazarr: http://YOUR_IP:6767

2. **Settings > Languages**:
   - Add your preferred subtitle languages

3. **Settings > Sonarr**:
   ```
   ✅ Enabled
   Hostname/IP: sonarr
   Port: 8989
   API Key: (from Sonarr)
   ```

4. **Settings > Radarr**:
   ```
   ✅ Enabled
   Hostname/IP: radarr
   Port: 7878
   API Key: (from Radarr)
   ```

5. **Settings > Providers**:
   - Add subtitle providers (OpenSubtitles, Subscene, etc.)

## ✅ Step 5: Verify Hardlinks Are Working

After adding your first movie/show, verify hardlinks are working:

```bash
# Check inode numbers - they should match!
ls -li /path/to/data/torrents/movies/Movie.2024.mkv
ls -li /path/to/data/media/movies/Movie\ \(2024\)/Movie.2024.mkv

# If the numbers at the start are THE SAME, hardlinks are working! 🎉
# If they're different, you have a problem with your setup.
```

Example output (inode 12345678 is the same):
```
12345678 -rw-r--r-- 2 user user 8.5G Dec 02 10:00 /data/torrents/movies/Movie.2024.mkv
12345678 -rw-r--r-- 2 user user 8.5G Dec 02 10:00 /data/media/movies/Movie (2024)/Movie.2024.mkv
```

## 🎯 Understanding The Workflow

Here's how it works with hardlinks:

1. **Download**: qBittorrent downloads to `/data/torrents/movies/`
2. **Complete**: qBittorrent notifies Radarr
3. **Import**: Radarr creates a hardlink from `/data/torrents/movies/` to `/data/media/movies/`
   - This is **instant** (no copying!)
   - Takes **zero extra space** (same file, two paths)
4. **Organize**: Radarr renames and organizes the hardlinked file
5. **Scan**: Plex detects the new file in `/data/media/movies/`
6. **Seed**: qBittorrent continues seeding from `/data/torrents/movies/`
7. **Delete**: When seeding is done, qBittorrent deletes its copy
   - The file stays in `/data/media/movies/` (hardlink still exists)
   - Only when ALL hardlinks are deleted does the file actually delete

## ⚠️ Common Mistakes That Break Hardlinks

❌ **Different filesystems/mounts**:
```yaml
volumes:
  - /mnt/drive1:/movies  # Different mount
  - /mnt/drive2:/downloads  # Different mount
# Hardlinks CAN'T work across filesystems!
```

✅ **Same filesystem**:
```yaml
volumes:
  - /mnt/storage/data:/data  # Same mount
# Everything under /data - hardlinks work!
```

❌ **Using Copy instead of Hardlinks**:
- Make sure "Use Hardlinks instead of Copy" is enabled in Sonarr/Radarr

❌ **Wrong paths**:
- Download client path must match *arr app path
- Both must be under `/data`

## 🔧 Troubleshooting

### Imports are slow/copying instead of instant

**Check 1**: Verify all containers use same /data mount
```bash
docker exec sonarr ls /data/torrents
docker exec radarr ls /data/torrents
docker exec qbittorrent ls /data/torrents
# All should show the same files
```

**Check 2**: Verify hardlinks are enabled
- Radarr: Settings > Media Management > Use Hardlinks instead of Copy ✅
- Sonarr: Settings > Media Management > Use Hardlinks instead of Copy ✅

**Check 3**: Check if paths are on same filesystem
```bash
df -h /path/to/data
# Should show one filesystem for the entire /data directory
```

### Files not importing

**Check 1**: Category configuration
- qBittorrent categories must match Radarr/Sonarr settings
- Category paths must be under `/data/torrents/`

**Check 2**: Permissions
```bash
ls -la /path/to/data/torrents/movies/
# Files should be owned by PUID:PGID
```

**Check 3**: Remote Path Mappings
- In Sonarr/Radarr Download Clients settings
- Host: gluetun (for qBittorrent) or sabnzbd
- Remote Path: /data/torrents/ or /data/usenet/
- Local Path: /data/torrents/ or /data/usenet/

### Space not being saved

**Check 1**: Verify hardlinks exist
```bash
ls -li /path/to/data/torrents/movies/*.mkv
ls -li /path/to/data/media/movies/*/*.mkv
# Inode numbers should match
```

**Check 2**: Check hardlink count
```bash
stat /path/to/data/media/movies/Movie\ \(2024\)/Movie.2024.mkv
# "Links: 2" or higher means hardlinks exist
```

## 📊 Disk Space Comparison

**Without Hardlinks (Old Way)**:
```
/data/torrents/movies/Movie.mkv   = 10 GB
/data/media/movies/Movie.mkv      = 10 GB (copied)
Total: 20 GB used 😢
```

**With Hardlinks (Trash Guides Way)**:
```
/data/torrents/movies/Movie.mkv   = 10 GB
/data/media/movies/Movie.mkv      = 0 GB (hardlink)
Total: 10 GB used 🎉
```

## 🌟 Advanced Tips

### Custom Formats (Trash Guides Quality)

Radarr/Sonarr v3+ supports custom formats. Import Trash Guides profiles:

1. **Radarr**: Settings > Profiles > Import
   - Get from: https://trash-guides.info/Radarr/Radarr-collection-of-custom-formats/
2. **Sonarr**: Settings > Profiles > Import
   - Get from: https://trash-guides.info/Sonarr/Sonarr-collection-of-custom-formats/

### Optimal qBittorrent Settings

```
Connection Limits:
- Global connections: 500
- Per torrent connections: 100
- Upload slots: 4

Speed Limits:
- Upload: 80% of your max (leave headroom)
- Download: Unlimited

Queue Settings:
- Maximum active downloads: 5
- Maximum active uploads: 10
```

## 📚 Additional Resources

- **Trash Guides Main**: https://trash-guides.info/
- **Hardlinks Guide**: https://trash-guides.info/Hardlinks/Hardlinks-and-Instant-Moves/
- **Docker Setup**: https://trash-guides.info/Hardlinks/How-to-setup-for/Docker/
- **Custom Formats**: https://trash-guides.info/Radarr/Radarr-collection-of-custom-formats/
- **Quality Profiles**: https://trash-guides.info/Radarr/radarr-setup-quality-profiles/

## 🎉 You're Done!

Your setup now follows Trash Guides best practices:
- ✅ Hardlinks working (instant imports, half the space)
- ✅ Atomic moves (no waiting for copies)
- ✅ Consistent paths across all containers
- ✅ Optimal configuration for quality and efficiency

Test it out by adding a movie in Radarr or a TV show in Sonarr and watch the magic happen! 🚀
