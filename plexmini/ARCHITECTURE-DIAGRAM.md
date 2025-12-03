# Media Server Stack Architecture

## 🏗️ Network Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────────┐
│                              HOST SYSTEM                                 │
│  ┌───────────────────────────────────────────────────────────────────┐  │
│  │                      DOCKER: proxy Network                         │  │
│  │                                                                     │  │
│  │  ┌──────────────┐     ┌──────────────┐     ┌──────────────┐     │  │
│  │  │   SONARR     │────▶│   PROWLARR   │◀────│   RADARR     │     │  │
│  │  │  :8989       │     │   :9696      │     │  :7878       │     │  │
│  │  └──────┬───────┘     └──────────────┘     └──────┬───────┘     │  │
│  │         │                                           │              │  │
│  │         │            ┌──────────────┐              │              │  │
│  │         │            │  OVERSEERR   │              │              │  │
│  │         │            │   :5055      │              │              │  │
│  │         │            └──────────────┘              │              │  │
│  │         │                                           │              │  │
│  │         ├───────────────────┬───────────────────────┤             │  │
│  │         │                   │                       │              │  │
│  │         ▼                   ▼                       ▼              │  │
│  │  ┌──────────────┐    ┌──────────────┐     ┌──────────────┐      │  │
│  │  │   GLUETUN    │    │   SABNZBD    │     │   BAZARR     │      │  │
│  │  │  (VPN)       │    │   :8080      │     │   :6767      │      │  │
│  │  │              │    └──────────────┘     └──────────────┘      │  │
│  │  │ ┌──────────┐ │                                                │  │
│  │  │ │qBittorrent│ │    ┌──────────────┐                          │  │
│  │  │ │  :8082    │ │    │ FLARESOLVERR │                          │  │
│  │  │ └──────────┘ │    │   :8191      │                          │  │
│  │  └──────────────┘    └──────────────┘                          │  │
│  │         │                                                         │  │
│  │         │              Management Services                       │  │
│  │         │                                                         │  │
│  │         │       ┌──────────────┐     ┌──────────────┐           │  │
│  │         │       │  WATCHTOWER  │     │   DUPLICATI  │           │  │
│  │         │       │  (Updates)   │     │  (Backups)   │           │  │
│  │         │       │              │     │   :8200      │           │  │
│  │         │       └──────────────┘     └──────────────┘           │  │
│  │         │                                                         │  │
│  └─────────┼─────────────────────────────────────────────────────────┘  │
│            │                                                           │
│   ┌────────┼────────────────────┐                                      │
│   │  PLEX MEDIA SERVER          │  (Uses host network)                 │
│   │  :32400                     │                                      │
│   └─────────────────────────────┘                                      │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐  │
│  │              UNIFIED DATA STRUCTURE: /data                       │  │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────────┐ │  │
│  │  │  torrents/  │  │   usenet/   │  │      media/             │ │  │
│  │  │  ├─movies/  │  │  ├─movies/  │  │      ├─movies/          │ │  │
│  │  │  ├─tv/      │  │  ├─tv/      │  │      └─tv/              │ │  │
│  │  │  └─incomplete│  │  └─incomplete│  │                         │ │  │
│  │  └─────────────┘  └─────────────┘  └─────────────────────────┘ │  │
│  └─────────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────────┘
```

## 🔄 Data Flow Diagram

### Request → Download → Import → Stream

```
┌─────────────────────────────────────────────────────────────────────────┐
│ STEP 1: User Makes Request                                              │
└─────────────────────────────────────────────────────────────────────────┘
                             │
                             ▼
                    ┌─────────────────┐
                    │   OVERSEERR     │
                    │  User requests  │
                    │  "Movie XYZ"    │
                    └────────┬────────┘
                             │
┌────────────────────────────┴────────────────────────────────────────────┐
│ STEP 2: Media Manager Searches                                          │
└──────────────────────────────────────────────────────────────────────────┘
                             │
                    ┌────────▼────────┐
                    │   RADARR/SONARR │
                    │  Searches for   │
                    │  content        │
                    └────────┬────────┘
                             │
                    ┌────────▼────────┐
                    │   PROWLARR      │
                    │  Queries all    │
                    │  indexers       │
                    └────────┬────────┘
                             │
                    Results found! ✓
                             │
┌────────────────────────────┴────────────────────────────────────────────┐
│ STEP 3: Download via VPN                                                │
└──────────────────────────────────────────────────────────────────────────┘
                             │
              ┌──────────────┴──────────────┐
              │                             │
              ▼                             ▼
    ┌──────────────────┐         ┌──────────────────┐
    │    GLUETUN       │         │    SABNZBD       │
    │  (VPN Gateway)   │         │  (Usenet)        │
    │   ┌──────────┐   │         │                  │
    │   │qBittorrent│  │         │                  │
    │   │(Torrent) │   │         │                  │
    │   └──────────┘   │         │                  │
    └────────┬─────────┘         └────────┬─────────┘
             │                             │
             │  Downloads to:              │  Downloads to:
             │  /data/torrents/movies/     │  /data/usenet/movies/
             │                             │
             └──────────────┬──────────────┘
                            │
┌───────────────────────────┴─────────────────────────────────────────────┐
│ STEP 4: Import with Hardlinks (INSTANT!)                                │
└──────────────────────────────────────────────────────────────────────────┘
                            │
                   ┌────────▼────────┐
                   │   RADARR/SONARR │
                   │  Creates hardlink│
                   │  from download   │
                   │  to media folder │
                   └────────┬────────┘
                            │
                File appears in:
                /data/media/movies/Movie (2024)/Movie.2024.mkv
                (Hardlink = instant, zero space!)
                            │
┌───────────────────────────┴─────────────────────────────────────────────┐
│ STEP 5: Organize & Subtitle                                             │
└──────────────────────────────────────────────────────────────────────────┘
                            │
                   ┌────────▼────────┐
                   │     BAZARR      │
                   │  Downloads .srt │
                   │  subtitles      │
                   └────────┬────────┘
                            │
┌───────────────────────────┴─────────────────────────────────────────────┐
│ STEP 6: Stream!                                                         │
└──────────────────────────────────────────────────────────────────────────┘
                            │
                   ┌────────▼────────┐
                   │      PLEX       │
                   │  Scans library  │
                   │  Streams to user│
                   └─────────────────┘
                            │
                            ▼
                    📺 User watches!
```

## 🛡️ Backup & Update Flow

```
┌─────────────────────────────────────────────────────────────────────────┐
│ DAILY AUTOMATED MAINTENANCE                                             │
└──────────────────────────────────────────────────────────────────────────┘

3:00 AM                             4:00 AM
   │                                   │
   ▼                                   ▼
┌──────────────┐                  ┌──────────────┐
│  DUPLICATI   │                  │  WATCHTOWER  │
│              │                  │              │
│  Backs up:   │                  │  Checks for: │
│  ✓ Plex DB   │                  │  ✓ New images│
│  ✓ Sonarr cfg│                  │  ✓ Pulls them│
│  ✓ Radarr cfg│                  │  ✓ Updates   │
│  ✓ All configs│                 │    containers│
│              │                  │              │
│  Stores:     │                  │  Notifies:   │
│  ✓ Local     │                  │  ✓ Discord   │
│  ✓ Cloud     │                  │  ✓ Email     │
│  ✓ Encrypted │                  │              │
└──────────────┘                  └──────────────┘
       │                                 │
       │                                 │
       ▼                                 ▼
  Backup complete!                 Updates complete!
  (Before updates)                 (After backup)
       │                                 │
       └────────────┬────────────────────┘
                    │
                    ▼
          5:00 AM - System ready!
    (Backed up + Updated + Secure)
```

## 🔐 Security Layers

```
┌─────────────────────────────────────────────────────────────────────────┐
│                        SECURITY ARCHITECTURE                             │
└──────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────┐
│ Layer 1: Network Isolation                                              │
│  ┌───────────────────────────────────────────────────────────────────┐ │
│  │  Docker Network: "proxy"                                          │ │
│  │  ✓ Isolated from host network                                     │ │
│  │  ✓ Services communicate by name only                              │ │
│  │  ✓ No direct internet exposure                                    │ │
│  └───────────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────────────┐
│ Layer 2: VPN Protection (Gluetun)                                       │
│  ┌───────────────────────────────────────────────────────────────────┐ │
│  │  All torrent traffic routed through VPN                          │ │
│  │  ✓ Real IP hidden                                                 │ │
│  │  ✓ Encrypted connection                                           │ │
│  │  ✓ Killswitch (if VPN drops, no traffic)                         │ │
│  └───────────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────────────┐
│ Layer 3: Service Authentication                                         │
│  ┌───────────────────────────────────────────────────────────────────┐ │
│  │  Each service has login/API key                                   │ │
│  │  ✓ Sonarr/Radarr: API keys                                        │ │
│  │  ✓ qBittorrent: Username/password                                 │ │
│  │  ✓ Overseerr: Plex authentication                                 │ │
│  └───────────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────────────┐
│ Layer 4: Encrypted Backups                                              │
│  ┌───────────────────────────────────────────────────────────────────┐ │
│  │  Duplicati: AES-256 encryption                                    │ │
│  │  ✓ Configs encrypted before upload                                │ │
│  │  ✓ Cloud storage can't read data                                  │ │
│  │  ✓ Password required to restore                                   │ │
│  └───────────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────────────┐
│ Layer 5: Automatic Updates                                              │
│  ┌───────────────────────────────────────────────────────────────────┐ │
│  │  Watchtower: Security patches applied                             │ │
│  │  ✓ Vulnerabilities patched quickly                                │ │
│  │  ✓ Always up-to-date containers                                   │ │
│  │  ✓ Zero-day exploits minimized                                    │ │
│  └───────────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────────────┘
```

## 📊 Port Reference Table

| Service | Internal Port | External Port | Access URL | Network |
|---------|--------------|---------------|------------|---------|
| Plex | 32400 | 32400 | http://IP:32400/web | host |
| Sonarr | 8989 | 8989 | http://IP:8989 | proxy |
| Radarr | 7878 | 7878 | http://IP:7878 | proxy |
| Prowlarr | 9696 | 9696 | http://IP:9696 | proxy |
| SABnzbd | 8080 | 8080 | http://IP:8080 | proxy |
| qBittorrent | 8082 | 8082 | http://IP:8082 | gluetun |
| Overseerr | 5055 | 5055 | http://IP:5055 | proxy |
| Bazarr | 6767 | 6767 | http://IP:6767 | proxy |
| FlareSolverr | 8191 | 8191 | (API only) | proxy |
| Duplicati | 8200 | 8200 | http://IP:8200 | proxy |
| Watchtower | - | - | (No UI) | proxy |

**Note**: qBittorrent is accessible via Gluetun's ports since it uses `network_mode: service:gluetun`

## 🔄 Container Communication Paths

### How Containers Talk to Each Other

```
Sonarr wants to reach qBittorrent:
  Sonarr → proxy network → gluetun:8082 → qBittorrent ✓

Radarr wants to reach SABnzbd:
  Radarr → proxy network → sabnzbd:8080 ✓

Prowlarr wants to reach Sonarr:
  Prowlarr → proxy network → sonarr:8989 ✓

Bazarr wants to reach Radarr:
  Bazarr → proxy network → radarr:7878 ✓

FlareSolverr wants to reach Prowlarr:
  FlareSolverr → proxy network → prowlarr:9696 ✓

Watchtower manages all containers:
  Watchtower → Docker socket → All containers ✓

Duplicati backs up configs:
  Duplicati → Host filesystem → Config folders ✓
```

## 📁 Volume Mapping Visual

```
HOST SYSTEM                    CONTAINERS
═══════════════                ══════════════

/path/to/configs/              
├─ plex/config/      ──────▶   /config (plex)
├─ sonarr/config/    ──────▶   /config (sonarr)
├─ radarr/config/    ──────▶   /config (radarr)
├─ prowlarr/config/  ──────▶   /config (prowlarr)
├─ sabnzbd/config/   ──────▶   /config (sabnzbd)
├─ qbittorrent/config/ ─────▶  /config (qbittorrent)
├─ gluetun/          ──────▶   /gluetun (gluetun)
├─ overseerr/config/ ──────▶   /config (overseerr)
├─ bazarr/config/    ──────▶   /config (bazarr)
└─ duplicati/config/ ──────▶   /config (duplicati)

/path/to/data/                  ALL containers mount /data
├─ torrents/         ──────▶   /data/torrents/
│  ├─ movies/        ──────▶   /data/torrents/movies/
│  ├─ tv/            ──────▶   /data/torrents/tv/
│  └─ incomplete/    ──────▶   /data/torrents/incomplete/
├─ usenet/           ──────▶   /data/usenet/
│  ├─ movies/        ──────▶   /data/usenet/movies/
│  ├─ tv/            ──────▶   /data/usenet/tv/
│  └─ incomplete/    ──────▶   /data/usenet/incomplete/
└─ media/            ──────▶   /data/media/
   ├─ movies/        ──────▶   /data/media/movies/
   └─ tv/            ──────▶   /data/media/tv/

/path/to/backups/    ──────▶   /backups (duplicati)

/var/run/docker.sock ──────▶   /var/run/docker.sock (watchtower)
```

## 🎯 Key Architectural Benefits

### 1. **Unified Data Structure**
- All containers see same `/data` directory
- Enables hardlinks (instant moves, no duplication)
- Consistent paths everywhere

### 2. **Network Isolation**
- `proxy` network keeps services secure
- Services communicate by name, not IP
- Ready for reverse proxy addition

### 3. **VPN Protection**
- qBittorrent traffic always encrypted
- Killswitch prevents leaks
- Rest of services use normal internet

### 4. **Automated Maintenance**
- Backups run before updates (safe)
- Updates happen automatically (secure)
- Notifications keep you informed

### 5. **Disaster Recovery**
- Duplicati: Encrypted backups to cloud/local
- Watchtower: Roll back if update breaks
- Hardlinks: Delete downloads without affecting media

---

**This architecture provides**: Security, Efficiency, Automation, and Resilience! 🚀
