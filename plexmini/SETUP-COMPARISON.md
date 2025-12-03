# Setup Comparison: Standard vs Trash Guides

## 📊 Quick Comparison

| Feature | Standard Setup | Trash Guides Setup |
|---------|---------------|-------------------|
| **Import Speed** | Slow (copies files) | Instant (hardlinks) |
| **Disk Space** | 2x (duplicate files) | 1x (no duplication) |
| **Complexity** | Simpler paths | Unified structure |
| **Storage Efficiency** | ❌ 50% wasted | ✅ 100% efficient |
| **Recommended** | Small libraries | **HIGHLY RECOMMENDED** |

## 🔄 Path Structure Differences

### Standard Setup (Original)
```yaml
volumes:
  # Separate paths - could be different filesystems
  - /path/to/tv:/tv
  - /path/to/movies:/movies
  - /path/to/downloads:/downloads
```

**File Locations**:
```
/path/to/downloads/Movie.mkv     ← Downloaded here
/path/to/movies/Movie.mkv        ← Copied here (slow, duplicates space)
```

**Import Process**:
1. Download completes in `/downloads/`
2. Radarr **COPIES** file to `/movies/` (takes time, uses double space)
3. You now have 2 copies of the same file

### Trash Guides Setup (Recommended)
```yaml
volumes:
  # Single unified path - same filesystem
  - /path/to/data:/data
```

**File Locations**:
```
/data/
├── torrents/movies/Movie.mkv    ← Downloaded here
└── media/movies/Movie.mkv       ← Hardlinked here (instant, no extra space)
```

**Import Process**:
1. Download completes in `/data/torrents/movies/`
2. Radarr creates **HARDLINK** to `/data/media/movies/` (instant, zero extra space)
3. You have 1 file with 2 paths pointing to it

## 💾 Real-World Example

Let's say you download a 50 GB movie:

### Standard Setup
```
Download: 50 GB in /downloads/
Import:   50 GB copied to /movies/ (takes 5-10 minutes)
Total:    100 GB disk space used
```
After import, you can delete from `/downloads/` to reclaim 50 GB.

### Trash Guides Setup
```
Download: 50 GB in /data/torrents/movies/
Import:   0 GB (hardlink created instantly in /data/media/movies/)
Total:    50 GB disk space used
```
File exists in both locations but only takes up 50 GB. When you delete the torrent, the file stays in media folder.

## 🎯 When to Use Each Setup

### Use Standard Setup If:
- ❌ You have very small library (< 100 GB)
- ❌ Your downloads and media are on different drives/filesystems
- ❌ You're just testing and don't care about efficiency

### Use Trash Guides Setup If:
- ✅ You have a large or growing library
- ✅ You want instant imports
- ✅ You want to save disk space (50% savings!)
- ✅ Your downloads and media can be on the same filesystem
- ✅ **You want the recommended best practice** ⭐

## 🔧 Migration: Standard → Trash Guides

If you started with the standard setup and want to migrate:

### Step 1: Backup Everything
```bash
# Backup your configs
tar -czf backup-configs-$(date +%Y%m%d).tar.gz ./plex ./sonarr ./radarr

# Backup your current media locations
# (optional - your media files will stay where they are)
```

### Step 2: Create New Unified Structure
```bash
# Create the /data structure
DATA_DIR="/path/to/data"
mkdir -p $DATA_DIR/{torrents/{movies,tv,incomplete},usenet/{movies,tv,incomplete},media/{movies,tv}}

# Set permissions
sudo chown -R $USER:$USER $DATA_DIR
sudo chmod -R 775 $DATA_DIR
```

### Step 3: Stop All Containers
```bash
docker-compose down
```

### Step 4: Move Your Media (Optional)

**Option A: Move Everything to New Structure**
```bash
# Move existing media
mv /path/to/movies/* /path/to/data/media/movies/
mv /path/to/tv/* /path/to/data/media/tv/

# Move existing downloads (if you want to keep them)
mv /path/to/downloads/* /path/to/data/torrents/
```

**Option B: Symlink (Temporary Bridge)**
```bash
# Keep existing media where it is, symlink to new structure
ln -s /path/to/movies /path/to/data/media/movies
ln -s /path/to/tv /path/to/data/media/tv
```

### Step 5: Update docker-compose.yml
Replace your old docker-compose.yml with docker-compose-trash-guide.yml and update the /data path.

### Step 6: Start with New Config
```bash
docker-compose -f docker-compose-trash-guide.yml up -d
```

### Step 7: Reconfigure Services
Follow the TRASH-GUIDES-SETUP.md to reconfigure:
- Plex library paths
- Radarr/Sonarr root folders
- qBittorrent/SABnzbd categories and paths
- Enable hardlinks in Radarr/Sonarr

### Step 8: Test Hardlinks
Add a test movie/show and verify hardlinks are working:
```bash
ls -li /path/to/data/torrents/movies/*.mkv
ls -li /path/to/data/media/movies/*/*.mkv
# Inode numbers should match
```

### Step 9: Clean Up Old Downloads
Once verified everything works, you can clean up old download files that have been imported:
```bash
# Be careful! Make sure imports are complete first
rm -rf /old/path/to/downloads/*
```

## ❓ FAQ: Which Setup Should I Use?

**Q: I'm just starting fresh. Which should I use?**  
A: **Trash Guides setup**, 100%. It's the industry standard and will save you time and space.

**Q: I already have the standard setup with a large library. Should I migrate?**  
A: If disk space is a concern or you're tired of slow imports, **yes**. Follow the migration guide above.

**Q: My downloads are on SSD and media on HDD. Can I use hardlinks?**  
A: **No**, hardlinks only work on the same filesystem. You'd need to either:
1. Move everything to one drive
2. Use the standard setup with copies
3. Use a storage pool (mergerfs, ZFS, etc.) to combine drives

**Q: What if I use Docker on Windows or unRAID?**  
A: The Trash Guides setup works great on unRAID! For Windows, paths will be different but the concept is the same.

**Q: Can I use both torrents and usenet with Trash Guides?**  
A: **Yes!** That's why the structure has both `/data/torrents/` and `/data/usenet/`. Both work with hardlinks.

**Q: Does this work with Sonarr/Radarr v4?**  
A: **Yes!** This setup works with all versions of Sonarr/Radarr.

## 📈 Performance Benefits: Real Numbers

Based on community reports:

### Import Times
- **Standard Setup**: 3-5 minutes for a 10 GB file
- **Trash Guides**: < 1 second for any size file ⚡

### Disk Space Usage
- **Standard Setup**: 100 TB library + 50 TB downloads = 150 TB
- **Trash Guides**: 100 TB total (same files, no duplication) 💾

### Network Bandwidth
Both setups are identical - hardlinks don't affect your download/upload speeds.

## 🎓 Additional Learning Resources

Want to dive deeper?

1. **Trash Guides Official Documentation**:
   - https://trash-guides.info/
   - Best practices for quality, naming, and more

2. **Hardlinks Explained**:
   - https://trash-guides.info/Hardlinks/Hardlinks-and-Instant-Moves/
   - Technical deep-dive into how hardlinks work

3. **Docker-Specific Setup**:
   - https://trash-guides.info/Hardlinks/How-to-setup-for/Docker/
   - Official Docker configuration guide

4. **ServarrWiki**:
   - https://wiki.servarr.com/
   - Comprehensive wiki for all *arr apps

5. **TRaSH Custom Formats**:
   - https://trash-guides.info/Radarr/Radarr-collection-of-custom-formats/
   - Quality profiles and custom formats

## ✅ Final Recommendation

**Use the Trash Guides setup (`docker-compose-trash-guide.yml`) unless you have a specific reason not to.**

The benefits are too significant to ignore:
- ⚡ Instant imports
- 💾 50% disk space savings
- 🎯 Industry standard
- 📚 Well-documented
- 🔧 Easy to maintain

The only extra complexity is the initial folder structure setup, which takes 5 minutes. After that, it's actually simpler because everything is under one `/data` directory!

---

**Need Help?** Check out:
- The included TRASH-GUIDES-SETUP.md for detailed configuration
- The QUICK-REFERENCE.md for troubleshooting commands
- r/sonarr, r/radarr, r/usenet communities
