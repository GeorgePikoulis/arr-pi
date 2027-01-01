# pi-arr — system inventory
 
Reference snapshot of the media server as built. Last updated: 2027-01-01 (December 2026
notes; host and Docker versions below are still as read on 2026-10-05).
Secrets (VPN keys, app passwords/API keys) are intentionally **not** stored here — they
live in the gluetun environment and each app's config volume.
 
---
 
## Host
 
| Item | Value |
|------|-------|
| Device | Raspberry Pi 5, 8 GB RAM, active cooling + official M.2 HAT+ |
| Storage | Single NVMe — Micron MTFDKCD512QGN-1BN1AABLA, ~477 GiB. Holds OS **and** all data. No second disk. **QLC NAND, DRAM-less (HMB)** (Micron 2500-family, 232-layer QLC) — value drive: write speed/endurance degrade as it fills (pSLC cache shrinks), so keep extra free headroom. |
| OS | Raspberry Pi OS Lite (**trixie** / Debian 13, 64-bit / aarch64), point release **13.7**. Kernel `linux-image-rpi-2712` **1:6.18.50-1+rpt1**, running `6.18.50+rpt-rpi-2712` (verified 2026-10-05). NB: this row has gone stale unnoticed twice — it once read *Bookworm, kernel 6.12.75*, and 13.6 / 6.18.39 outlived the 2026-09-14 and 09-21 `apt upgrade` runs that replaced them. Verify against `uname -r`, `/etc/debian_version` and `dpkg-query -W` rather than trusting it. |
| Hostname | `pi-arr` |
| Primary user | `george` (UID 1000, GID 1000) |
| Boot | NVMe-first (`BOOT_ORDER=0xf461` — verified intact 2026-10-05). Release channel **`default`** (`FIRMWARE_RELEASE_STATUS="default"` in `/etc/default/rpi-eeprom-update`); `rpi-eeprom-update.service` enabled. Package `rpi-eeprom` **28.33-1**. **Running bootloader: the 2026-05-26 build** (`CURRENT: Tue May 26 15:01:25 UTC 2026` — the image promoted to `default` on 2026-05-27). The package's `default` image is newer (**2026-09-25**) and is **not applied** — pending a decision; as of 2026-10-05 no published release note describes it. Package version ≠ running bootloader: read `CURRENT` from `sudo rpi-eeprom-update`, not the package version (see Host OS & package updates → Bootloader). Pi 5 uses **A/B EEPROM updates**: the new image is written to the *uncommitted* partition and committed only once fully written and verified, so an interrupted or power-lost bootloader update cannot brick the boot path (Pi 5 / CM5 only — no such protection on a Pi 4). |
| Timezone | Europe/Athens (host clock was found on `Europe/London` 2026-06-19 and corrected with `timedatectl set-timezone Europe/Athens`; UTC instant was always correct, only display/stamping was off) |
 
### Networking
| Item | Value |
|------|-------|
| Home LAN | 10.0.69.0/24, gateway `10.0.69.1` (see **Home router** below). The Pi reached other devices on this subnet in December 2026; its own address here isn't recorded yet |
| Office LAN (before the move) | 10.0.1.0/24 — Pi was at **10.0.1.59** |
| Tailscale (host-level) | **100.115.36.108** — location-independent; use this for all access |
 
---
 
## Home network devices
 
Not part of this box, but it depends on the router, and the TV box is controlled from it.
 
### Home router — GL.iNet GL-MT6000 (Flint 2)
- Firmware **4.11.4**, in **router** mode; LAN `10.0.69.1/24` (all read over SSH 2026-12-16).
- **Don't click the mesh option to browse it.** It switches the router from main router to mesh
  node straight away. In December 2026 that took down the WAN and remote access, and it needed a
  visit home to switch back (see ISSUES.md #5). Tailscale on the router was found disabled
  afterwards and had to be re-enabled in the GUI.
- **Way back in when the router's own Tailscale is down:** go through the Pi. SSH to the Pi over
  Tailscale and from there to the router, or tunnel the web GUI with
  `ssh -L 8443:10.0.69.1:443 george@100.115.36.108` and open `https://localhost:8443`.
- **Tailscale is GL.iNet's bundled 1.92.5**, deliberately not updated by hand: a manual update can
  clash with GL's GUI or firmware upgrades, and a failed one would cut remote access.
- **Scheduled daily 03:00 reboot: disabled 2026-12-16.** It was what kept dropping the TV box.
- 5 GHz runs at 160 MHz on DFS channels, so after any restart it stays silent for about 65 s
  while it checks for radar.
 
### Xiaomi TV box (Google TV) — `10.0.69.228`
- **Wi-Fi drops (diagnosed 2026-12-16):** after the router's 03:00 reboot the other devices
  rejoined, but the box did not until it was reconnected by hand. Disabling that reboot removes
  the trigger; a power cut or firmware update could still cause it. It stays on 5 GHz for
  Jellyfin and YouTube bandwidth. Fallback if it recurs: move 5 GHz to channels 36–48 at 80 MHz
  (no DFS, so no radar wait).
- **ADB (set up 2026-12-18):** MiTV Adb debugging and Wireless debugging are on, and `pi-arr` is
  paired (`adb` is installed on the Pi). Turning on the MiTV toggle reboots the box.
- **Connect from the Pi:** `adb connect 10.0.69.228:<port>`, with the port shown on the TV's
  Wireless debugging screen. The port changes on every reboot or toggle. The fixed port **5555 is
  not verified**; it would be needed, with a DHCP reservation, for Home Assistant control later.
- **Check playback:** `adb shell dumpsys media_session | grep -E "package=|state=PlaybackState"`
  (`state=PLAYING(3)` means playing).
- Leave **OEM unlocking** off; ADB doesn't need it. Never forward an ADB port to the WAN.
 
---
 
## Host-level installs (apt / scripts)
 
- **Docker Engine** — installed via the get.docker.com convenience script, then kept current
  from the `download.docker.com` trixie repo. `george` added to the `docker` group.
  Versions as of 2026-10-05 (read back with `dpkg-query -W`): `docker-ce` / `docker-ce-cli` /
  `docker-ce-rootless-extras` **5:29.8.2**, `containerd.io` **2.3.6**, `docker-compose-plugin`
  **5.6.0**, `docker-buildx-plugin` **0.37.1**, `docker-model-plugin` **1.2.6**.
- **Tailscale** — installed on the host (not containerized).
- **restic + rclone** — host binaries for the off-box config backup (see **Backups** below).
  Deliberately not containerized, so the backup survives a wedged Docker daemon.
- **msmtp** (1.8.28) — host SMTP sender for the low-disk-space CRITICAL alert (see
  **Low-disk-space alert** below). Host-level on purpose, so it can mail even when Docker is
  wedged. `msmtp-mta` installed too (provides a `sendmail` symlink). AppArmor profile **declined**
  at install (the module is disabled on this host anyway — `/sys/module/apparmor/parameters/enabled`
  = `N`); avoided so a confinement rule can't silently block the alert path.
- (Pi firmware/EEPROM tooling is part of Pi OS; `rpi-imager` was used only on a separate
  bootstrap drive during install and is not part of the running server.)
---
 
## Host OS & package updates (apt)
 
Staged upgrade procedure, established 2026-09-07 (trixie 13.5 → 13.6; 92 packages including
Docker, kernel and bootloader). Run everything inside `tmux`; stay clear of the 04:00 backup
window and the 06:30 WUD scan. Capture a baseline first (`df -h /`, `uname -r`, `docker version`,
`sudo rpi-eeprom-config`, last backup's journal, all Kuma monitors green). **Afterwards, read the
versions back and update the Host and Docker rows** (`uname -r`, `cat /etc/debian_version`,
`dpkg-query -W` on the kernel, `rpi-eeprom` and the Docker packages) — the 2026-09-14 and 09-21
`apt upgrade -y` runs went unrecorded and left this file a kernel, a point release, a bootloader
package and several Docker packages behind until 2026-10-05. `/var/log/apt/history.log*` is the
ground truth for when a run happened and who ran it.
 
Split into three separate `apt install --only-upgrade <explicit list>` passes, verifying between
each. Explicit lists mean **no `apt-mark hold` state** to set and later forget to clear.
 
1. **Tailscale first.** `tailscaled` restarts, so run from `tmux` (or the LAN IP) or the SSH
   session dies mid-dpkg. Expect **Kuma to flap**: all nine HTTP monitors probe
   `100.115.36.108`, so `tailscale0` bouncing can fire alert emails — correct behaviour, not a
   fault; use a Kuma maintenance window to suppress. Doing this first re-establishes the remote
   path while nothing else is in flux. Verify `tailscale ip -4` is still `100.115.36.108` and
   reconnect over Tailscale before going further.
2. **Docker second.** `docker-ce`'s postinst restarts `dockerd`, which stops and restarts
   **every** container in daemon-chosen order — `depends_on: service_healthy` is Compose-only
   and is **not** honoured on a daemon restart. **Stop the media / monitoring / dashboard / upsnap
   stacks first** (SQLite everywhere: the arr apps, Kuma, Seerr, UpSnap's PocketBase — `upsnap`
   added to this list 2026-10-05; the procedure predates it); leave Portainer running, it's how
   you bring them back. Upgrade whichever of the seven Docker packages are upgradable, in one
   explicit pass (`docker-ce`, `docker-ce-cli`, `docker-ce-rootless-extras`, `containerd.io`,
   `docker-buildx-plugin`, `docker-compose-plugin`, `docker-model-plugin`) — not every release
   touches all seven (2026-10-05 was five). Bring **media up at stack level** so gluetun is
   ordered first, then monitoring, then dashboard, then upsnap. Kill-switch check without reintroducing the
   deleted `curlimages/curl` image: `docker logs gluetun | tail -30` — gluetun prints its
   assigned public IP on connect.
3. **Everything else last** (`apt upgrade`), incl. kernel and `rpi-eeprom`. Stop the stacks
   again first: containers stopped *deliberately* stay stopped across a reboot despite
   `restart: unless-stopped` — that's what gives controlled Compose bring-up instead of
   auto-start in daemon order. Read `apt upgrade -s` before running; if anything is "kept back",
   inspect `apt full-upgrade -s` and read the removal list before reaching for it.
**Bootloader / EEPROM — installing the package is not updating the bootloader.** The
`rpi-eeprom` package carries the images; whether one is written to the EEPROM is a separate
event. Observed on this box:
- **2026-09-07** write-up: installing `rpi-eeprom` *staged* the image and the next boot flashed
  it, with `sudo rpi-eeprom-update -r` to cancel the staged update before rebooting.
- **2026-10-05 — that did not repeat.** Installing `rpi-eeprom` 28.33-1 and rebooting left
  `CURRENT` on the 2026-05-26 build, although the package's `default` image is 2026-09-25 and
  `rpi-eeprom-update.service` is enabled. Run by hand, `sudo rpi-eeprom-update` reported
  `update available` and prompted `Install the update now? [y/N]`, warning that the EEPROM
  would be written **immediately** — not staged for the next boot. The default N wrote nothing.
- **Mechanism not pinned down yet** — why the 09-07 behaviour didn't repeat. Start with
  `systemctl cat rpi-eeprom-update.service` (what it runs at boot) before relying on either.
  Until then the y/N prompt *is* the decision point: find the image's date in the release notes
  first (on `default`, look for a "Promote … to the default release" entry) and don't answer y
  for an image no note describes. `-r` cancels a *staged* update; it is not a safety net for
  the immediate-write prompt.
- `sudo rpi-eeprom-update` is **interactive** when an update is available — run it on its own,
  not inside a pasted multi-line block, where a following line could land on the prompt.

`rpi-eeprom-update` **migrates the existing config by default**, so `BOOT_ORDER` carries over;
`-d` is the flag that would replace it with stock defaults — don't use it. Post-reboot checks:
`uname -r`, `sudo rpi-eeprom-config` (BOOT_ORDER still `0xf461`), `sudo rpi-eeprom-update`
(`CURRENT` is the bootloader actually running — after a package-only install it will *not*
read up to date), `findmnt /` (still on NVMe). See also Host → Boot for the Pi 5 A/B protection.
 
**Reading `apt update` output — two benign lines.** `Err:`/`Ign:` on a `Packages.diff/Index`
("Need N compressed bytes, but limit is M") is apt's pdiff size guard: the accumulated diffs
would exceed the whole index, so apt abandons pdiff and fetches the full `Packages` file in the
same run — you'll see the matching `Get:` at exactly the "original is" byte count. A *real*
index failure ends with "Some index files failed to download"; the absence of that line is the
tell. And `Notice: … changed its 'Version' value from 'x' to 'y'` is a Debian point release,
not a suite change.
 
**Docker version notes banked (2026-09-07, 29.6.1 → 29.8.0):** 29.8.0 fixes health checks being
delayed too long when the start interval exceeds the start period — relevant because the
`pi-arr gluetun (VPN)` Kuma monitor reads `State.Health.Status`, so watch that monitor for a few
minutes after a Docker upgrade rather than glancing once. 29.8.0 also reserves the network names
"container" and "container:"; that looks alarming next to `network_mode: service:gluetun` (which
resolves to `container:gluetun`) but is the opposite — it blocks creating a *network named*
`container`, the string that would collide with that syntax. No effect on this stack.
 
---
 
## Portainer (own compose file, not a Portainer stack)
 
| Field | Value |
|-------|-------|
| Image | `portainer/portainer-ce:latest` |
| Run | Docker Compose, `/opt/portainer/docker-compose.yml` (moved from a bare `docker run` on 2026-07-07; folder re-confirmed 2026-12-14) |
| Container name | `portainer`, pinned because the backup script stops it by that name |
| Network | `network_mode: bridge` (the default Docker bridge, as before the move) |
| Ports | 8000 (agent tunnel), 9443 (HTTPS UI) |
| Volume | `portainer_data:/data` + `/var/run/docker.sock`. The volume is `external: true`, so Compose reuses the existing one instead of creating an empty one |
| Restart | always |
| Logging | json-file, 10 MB × 3, set in the compose file |
 
**Update (over SSH, not from Portainer's own UI):**
 
```bash
cd /opt/portainer
sudo docker compose pull
sudo docker compose up -d
sudo docker image prune -f
```
 
Then `sudo docker compose ps` should show it Up, and the version is at the bottom left of the UI.
 
---
 
## Stack: `media`
 
All download/indexer apps share gluetun's network namespace
(`network_mode: "service:gluetun"`) and exit through AirVPN. Jellyfin and Jellyseerr are
user-facing and stay **off** the VPN.
 
### gluetun (VPN + kill switch)
- Image: `qmcgaw/gluetun:latest`
- `cap_add: NET_ADMIN`, `devices: /dev/net/tun`
- Env:
  - `VPN_SERVICE_PROVIDER=airvpn`, `VPN_TYPE=wireguard`
  - `WIREGUARD_PRIVATE_KEY` / `WIREGUARD_PRESHARED_KEY` / `WIREGUARD_ADDRESSES` (from AirVPN Config Generator)
  - `SERVER_COUNTRIES=Netherlands,Bulgaria,Belgium,Romania,Switzerland` (2026-06-19: widened
    from `Netherlands` so AirVPN can rotate exits without faulting the VPN monitor; current
    observed exit still Lelystad, NL — `213.152.186.116`. NB: as of 2026-06-22 the VPN monitor
    no longer asserts exit country — it's a liveness check (gluetun container health), decoupled
    from this list so the set can change freely. See **Stack: `monitoring`** → gluetun monitor.)
  - `FIREWALL_VPN_INPUT_PORTS=17159` (AirVPN forwarded port, reserved in AirVPN panel for all devices)
  - `FIREWALL_OUTBOUND_SUBNETS=10.0.1.0/24,10.0.69.0/24,100.64.0.0/10` (office + home LAN + Tailscale; pre-loaded for the move)
  - `TZ=Europe/Athens`
- Volume: `/opt/arr/gluetun:/gluetun`
- **Published ports for the behind-VPN apps** (declared here, not on the apps themselves):
  8080 qBittorrent · 9696 Prowlarr · 8989 Sonarr · 7878 Radarr · 6767 Bazarr.
  FlareSolverr (8191) is **not** published — internal only.
### qBittorrent
- Image: `lscr.io/linuxserver/qbittorrent:latest`
- `network_mode: "service:gluetun"`, PUID/PGID 1000, `WEBUI_PORT=8080`
- Volumes: `/opt/arr/qbittorrent:/config`, `/data/torrents:/data/torrents`
- **Critical in-app settings:**
  - Listening port = **17159**; "Use UPnP/NAT-PMP" = **OFF**
  - Advanced → Network Interface = **`tun0`**; bind to **All IPv4 addresses**
    (this fixed DHT=0 / stuck-on-metadata / firewalled — do not revert to "Any interface")
  - DHT / PeX / LSD = on; anonymous mode = off; encryption = allowed
  - Default save path `/data/torrents`
  - Download categories: Sonarr uses `tv-sonarr`, Radarr uses `radarr`
  - **Seeding limits (2026-06-19):** remove torrent **and its files** at ratio 2 OR 2 weeks
    (20160 min) total seeding, whichever first — the reclaim lever for watched-and-deleted
    titles. Hardlink-safe for arr-imported titles (library copy survives); a manually-added,
    never-imported torrent lives only in `/data/torrents`, so removal deletes its sole copy.
  - **Pre-allocate disk space for all files = ON (2026-06-19):** the in-app disk-full guard.
    On `ext4` (confirmed via `findmnt -no FSTYPE /`) this is a `fallocate` extent reservation,
    **not** a zero-fill, so **no extra write/wear** on the QLC drive. Reserves a torrent's full
    size at add-time, so an oversized grab onto a too-full disk **fails cleanly at the start**
    instead of dying mid-write (the worst failure mode on a single QLC disk). NB: this is
    fail-fast-at-overflow, **not** a free-space *threshold* guard — qBittorrent has **no**
    "pause when free space below X" setting (long-open upstream FRs #10098/#10645/#23572,
    unimplemented). So it complements, not replaces, the host `df` alert (roadmap #3): the
    `df` alert is the trend/headroom detector, pre-allocation is the clean-failure backstop at
    the exact moment of overflow. Verified working: adding a 2.9 GiB torrent moved `df` Used by
    the full size at add-time.
  - **`linux-iso` category — seeding exempt (2026-06-19):** distro ISOs (Ubuntu, Mint, Kali)
    kept seeded to give back to the projects, organised under a `linux-iso` category. These are
    the manually-added, never-imported case — sole copy lives in `/data/torrents`, no
    `/data/media` hardlink — so the global "remove + files" seeding limit would delete them.
    Exempted via a **per-torrent** share-limit override set to **no limit** (ratio and time), so
    the global rule never applies. NB: per-category share limits exist in qBittorrent's data
    model but the **WebUI can't edit them** (desktop GUI / `categories.json` only — confirmed on
    5.2.1), so the override is per-torrent; the category itself is organisational.
  - **Global upload rate limit = 15000 KiB/s (~half of the 250 Mbit up line, 2026-06-19):** not
    there to protect other devices — the upstream **Flint 2 router runs QoS** with VPN/proxy at
    its lowest of three tiers, so seeding already yields to calls/gaming under contention. The
    cap does the two things QoS structurally can't: (1) bufferbloat insurance (strict priority
    reorders packets but doesn't keep the upstream buffer shallow — Flint 2 SQM would, but it
    can't run alongside QoS), and (2) protects **our own downloads**, which ride the same
    WireGuard tunnel and so land in the same lowest QoS tier — nothing but qBittorrent arbitrates
    seed-vs-grab inside the tunnel, so capping upload keeps seeding from choking incoming ACKs.
    Download limit left unlimited. (WireGuard adds a few % overhead, so real WAN upload sits just
    above the cap.)
### Prowlarr
- Image: `lscr.io/linuxserver/prowlarr:latest`
- `network_mode: "service:gluetun"`, PUID/PGID 1000
- Volume: `/opt/arr/prowlarr:/config`
- FlareSolverr added as an indexer proxy at `http://localhost:8191`, tagged; tag applied
  to indexers needing Cloudflare bypass. Syncs indexers to Sonarr/Radarr as "Apps."
### Sonarr / Radarr
- Images: `lscr.io/linuxserver/sonarr:latest`, `lscr.io/linuxserver/radarr:latest`
- `network_mode: "service:gluetun"`, PUID/PGID 1000
- Volumes: `/opt/arr/<app>:/config`, `/data:/data`
- Download client: qBittorrent at host `localhost`, port `8080` (shared namespace)
- Root folders: `/data/media/tv` (Sonarr), `/data/media/movies` (Radarr)
- **Quality intent:** 1080p only (WEB-DL/WEBRip/HDTV/Bluray-1080p); **no** Remux or 2160p;
  size caps in quality definitions (~3–5 GB/hr) to exclude bloated encodes; custom format
  nudging H.264/x264 positive for direct-play. Delete after watching; preload full
  seasons / complete series / movie-sequel collections for binge (tag to keep).
### Bazarr
- Image: `lscr.io/linuxserver/bazarr:latest`
- `network_mode: "service:gluetun"`, PUID/PGID 1000
- Volume: `/opt/arr/bazarr:/config`, `/data/media:/data/media`
- Connected to Sonarr/Radarr. One language profile: Greek + English, both required — 
  Cutoff left empty (no named "None" in this build; you deselect to clear it), so Bazarr never stops at one language and fetches both el + en. 
  Set as default for Series + Movies and reassigned to existing items. (2026-06-20: changed from "either satisfies.")
- Gotchas banked: cutoff any stops at the first language found (one-or-the-other); 
  a single-language cutoff locks to that one — empty is the only setting that forces both. 
  And two separate single-language profiles do not stack: each title takes exactly one profile, so that route yields one-or-the-other, not both.
### FlareSolverr
- Image: `ghcr.io/flaresolverr/flaresolverr:latest`
- `network_mode: "service:gluetun"` (must share gluetun's IP so Cloudflare clearance
  matches the indexer query IP)
- Env: `LOG_LEVEL=info`, `TZ=Europe/Athens`. **No** PUID/PGID (image doesn't use them).
- Memory-hungriest container (spawns Chromium per request); fine on 8 GB.
### Jellyfin (NOT behind VPN)
- Image: `lscr.io/linuxserver/jellyfin:latest`
- PUID/PGID 1000, port **8096**
- Volumes: `/opt/arr/jellyfin:/config`, `/data/media:/data/media:ro`
- **Running version: 12.0.0** (jumped from 10.x via `:latest` during the 2026-09-14 WUD-flagged
  update backlog — see ISSUES.md #3). Like the Host OS/kernel row, this line will go stale the
  moment the next `:latest` pull lands — verify against
  `curl -s http://localhost:8096/System/Info/Public` rather than trusting it, especially before
  diagnosing anything client- or API-shaped. 12.0 dropped the legacy `/emby/`-prefixed API
  routes present in 10.x (broke Homepage's widget until `version: 2` was set — see
  `services.yaml`); anything else still assuming those routes exist needs the same check.
  Verified working on web and mobile clients before being kept rather than rolled back.
- No hardware transcoding (Pi 5 has no HW encoder). Configured/used for **direct play** —
  set clients to Original quality.  
- **`.keep` sentinel files at each library root** (`/data/media/movies/.keep`,
  `/data/media/tv/.keep`, added 2026-06-26): keep the library folders from ever being
  *completely* empty. Jellyfin's scanner **skips an empty library root and won't prune**
  deleted titles (empty-folder safety guard — treats zero-items as a possibly-unmounted
  volume, to avoid wiping the library on a mount failure). The consume-and-delete model
  drains libraries to zero regularly, so without the sentinel a drained library keeps showing
  ghost entries no matter how often the scan runs. Dotfile → not parsed as media. Created
  host-side (`/data/media` is rw there; the container mount is `:ro`). See ISSUES.md #2.
- **Library reconciler = the scheduled `Scan Media Library` task**, not real-time monitoring
  (inotify is unreliable for deletions over bind mounts). Deletions surface on the next
  scheduled scan — given the `.keep` sentinel above, which is what makes that reliable on the
  empty-folder edge case.  
### Seerr — formerly Jellyseerr (NOT behind VPN)
- Image: `ghcr.io/seerr-team/seerr:latest` — **migrated 2026-07-08** from
  `fallenbagel/jellyseerr:latest`. Jellyseerr and Overseerr merged into the unified **Seerr**
  project; the old image is frozen (no new releases, incl. security patches). The in-place DB
  migration ran automatically on first start — verified: UI on 3.3.0, request history intact,
  Kuma green, Homepage widget counts correct.
- **Container/service name deliberately kept `jellyseerr`** — the backup stop list, the Kuma
  monitor, the Homepage widget, and these docs all reference it by name, and Docker doesn't
  care that name and image differ. Renaming would mean touching the backup script for zero gain.
- **`init: true` is required** (compose) — the Seerr image ships no init process; without the
  flag, signal handling breaks (zombie processes, ungraceful stops). Per the official
  migration guide.
- Env: `LOG_LEVEL=info`, `TZ=Europe/Athens`. Port **5055** (unchanged — so Kuma/Homepage URLs
  were untouched). Runs as the `node` user (UID 1000), genuinely **non-root** (the old image
  ran parts as root).
- Volume: `/opt/arr/jellyseerr:/app/config` — **entire tree must be owned 1000:1000.** Gotcha
  banked: the old image had written `db/` as **root**; caught by a pre-migration
  `ls -ldn` check and fixed with `chown -R 1000:1000` *before* switching. A root-owned `db/`
  would have failed the non-root Seerr container at startup.
- Service connections unchanged (stored in Seerr's DB, survived migration):
  - Jellyfin → `http://jellyfin:8096`
  - Radarr → `http://gluetun:7878` · Sonarr → `http://gluetun:8989` (via the gluetun container
    name + API keys, as before)
  - Built-in TMDB integration — no user-supplied key.
- Homepage `type: jellyseerr` widget **verified compatible** with Seerr's API post-migration
  (Seerr kept `/api/v1`).
---
 
## Stack: `monitoring`
 
### Glances (live metrics)
- Image: `nicolargo/glances:latest`
- `network_mode: host`, `pid: host`, `GLANCES_OPT=-w` (web mode)
- Volumes: `/var/run/docker.sock:ro`, `/:/host:ro`
- Web UI on **61208**. Shows CPU, RAM, temperatures, disk usage/IO, per-process.
### Scrutiny (drive SMART health)
- Image: `ghcr.io/analogj/scrutiny:master-omnibus`
- `cap_add: SYS_RAWIO` **and** `SYS_ADMIN` (SYS_ADMIN required to read the NVMe SMART
  health log — without it temperature/power-on come back empty and status shows "Failed")
- Port **8082:8080**
- Devices: `/dev/nvme0n1`, `/dev/nvme0`
- Volumes: `/opt/scrutiny/config`, `/opt/scrutiny/influxdb`, `/run/udev:ro`
- Note: if device status reads "Failed" while all attributes are green, it's a stale
  record — trash the device in the UI and re-run `scrutiny-collector-metrics run`.
- **Notifications (active):** email via Gmail, set in `/opt/scrutiny/config/scrutiny.yaml`
  under `notify.urls`. Scrutiny shells out to **shoutrrr**, so the value is a shoutrrr SMTP
  URL:
  `smtp://<user>%40gmail.com:<app-password>@smtp.gmail.com:587/?fromAddress=<user>@gmail.com&toAddresses=<user>%2Bpiarr@gmail.com&fromName=pi-arr&encryption=ExplicitTLS&usestarttls=yes`
  - Gmail needs an **app password** (2FA on); the normal password is rejected over SMTP.
  - **URL-encode the userinfo:** `@`→`%40` in the username (an unescaped `@` gives a
    `net/url: invalid userinfo` parse error and the container **restart-loops**); `+`→`%2B`
    in the plus-addressed recipient.
  - `fromName=pi-arr` makes alerts self-identify per box; `+piarr` enables Gmail filtering.
  - The yaml is `chmod 600` (holds the app password); the container runs as root, so it can
    still read it. Keys in `notify.urls` query string (`fromAddress`/`toAddresses`) keep a
    literal `@` — only the userinfo before `@host` needs encoding.
  - Test: `curl -X POST http://localhost:8082/api/health/notify`. **A `{"success":true}`
    response is NOT proof of delivery** — confirm by inbox; on failure read the container
    logs for the `Sending notifications to smtp://…` line (shows the real auth/parse error).
  - **`notify.level` is removed in this image.** It moved to the web UI; a stray `level:` key
    fails config validation and restart-loops the container (this bit us once). Current UI
    settings: **Device Status Threshold = Both**, **Notify Filter Attributes = All** — the
    most-sensitive pairing = earliest warning, the right call on a single-disk SPOF.
### Uptime Kuma (service up/down monitoring)
- Image: `louislam/uptime-kuma:2` — pinned to the **v2 major** (gets patches, no surprise v3
  jump; arm64 supported). Added to the `monitoring` stack alongside Glances + Scrutiny.
- Port **3001:3001**; volumes `/opt/uptime-kuma:/app/data` (SQLite `kuma.db` + history) **and**
  `/var/run/docker.sock:/var/run/docker.sock:ro` (added 2026-06-22 for the gluetun Docker
  Container monitor — see below). `restart: unless-stopped`. First-run DB choice = **SQLite**
  (right for a handful of monitors on one box; MariaDB is for large deployments and only adds
  failure surface here). **NB on the socket:** it grants Kuma full Docker-daemon control (the
  `:ro` flag locks the socket *file*, not the API — not a real safeguard); acceptable here only
  because Kuma is never published to the WAN (Tailscale/LAN only) and Portainer already mounts it.
- **Monitor addressing:** Uptime Kuma is a bridge container, so `localhost` means *itself*,
  not the Pi. All HTTP monitors target the **Tailscale host IP** `http://100.115.36.108:<port>`
  — location-independent (survives the office→home move), and it's also how the VPN-gated apps
  are reached (they're published on the host by gluetun, so from here they're just host ports).
  Probe-verified against Jellyfin before building the rest.
- **HTTP(s) monitors (9):**
  - Jellyfin → `:8096/health` · Jellyseerr → `:5055`
  - qBittorrent → `:8080` · Bazarr → `:6767`
  - Prowlarr → `:9696/ping` · Sonarr → `:8989/ping` · Radarr → `:7878/ping`
    (`/ping` = unauthenticated 200 health check; if a URL base is set and `/ping` 404s, drop
    it for the bare base URL, which also returns 200)
  - WUD → `:3002/health` (added 2026-07-07 — the same endpoint WUD's own image HEALTHCHECK
    curls). Retries 2; on the published status page. Deliberately **not** in the backup
    maintenance window: WUD isn't on the backup stop list, so it rides through the 04:00
    backup running — suppressing it would mask real signal. Known limit, accepted: the probe
    catches the container being down, not WUD silently failing to *detect* updates.
  - UpSnap → `:8090/api/health` (added 2026-09-21 — PocketBase's unauthenticated health
    endpoint, returns `{"message":"API is healthy.","code":200,...}`). Reachable on the
    Tailscale IP because UpSnap runs `network_mode: host` and binds `0.0.0.0:8090`. Retries 2;
    on the published status page. **Not** in the backup maintenance window (UpSnap isn't on
    the backup stop list).
  - **FlareSolverr (8191) excluded** — internal-only, never published, unreachable from
    outside gluetun's namespace; its health is implied by Prowlarr working.
- **Per-monitor retries = 2** (v2 defaults *new* monitors to 0, so a single blip would fire an
  alert). Interval left at 60 s.
- **gluetun-namespace signature:** the five VPN-gated apps share gluetun's namespace, so a
  gluetun drop shows as **all five going red at once** — read that as "gluetun," not five
  separate faults. A *direct* gluetun check also exists via the **`pi-arr gluetun (VPN)`** Docker
  Container monitor (see below), so the all-five-red pattern remains the in-Kuma tell while the
  container-health monitor adds the dedicated signal (retired roadmap #2's loose end via #8).
- **Notifications:** Email (SMTP) via the same Gmail, set in Settings → Notifications. Uptime
  Kuma uses its **own** SMTP client (nodemailer) via a plain form — **not** a shoutrrr URL, so
  **no URL-encoding** (literal `@`, no `%40`). Hostname `smtp.gmail.com`, port **587**,
  Security **STARTTLS**, username/From/To = the Gmail address, password = the app password.
  - **"Apply on all existing monitors" must be ON** — otherwise the channel attaches to no
    monitors and nothing ever emails (silent gap). "Default Enabled" ON so new monitors inherit
    it.
  - Custom Subject/Body left **blank** (default names the monitor + status). v2 templating is
    **LiquidJS** (lowercase `{{ name }}`, `{{ status }}`); the old uppercase `{{STATUS}}`-style
    placeholders render as literal text — avoid.
- **Push monitor `pi-arr disk space` (added 2026-06-19):** the WARN half of the low-disk-space
  alert (roadmap #3). Monitor Type = **Push**; the host script (`pi-arr-disk-alert.sh`) pushes
  `up`/`down` with a free-space message each run. Kuma has **no native host-disk monitor** (that
  FR was closed as not-planned), so Push is the mechanism. **Heartbeat Interval = 1800 s**,
  deliberately 2× the script's 15-min timer cadence: long enough not to flap on one missed run,
  short enough that a *dead script* flips it `Down` (so the alerter's own death surfaces). Uses
  the same Gmail notification channel as the others (so the WARN email needs no new secret).
- **Docker Container monitor `pi-arr gluetun (VPN)` (added 2026-06-22, replaced the
  `pi-arr vpn exit` Push monitor):** the dedicated gluetun/VPN check (roadmap #8). Monitor
  Type = **Docker Container**, Container Name = `gluetun`, via a Docker Host (connection type
  **Socket**, `/var/run/docker.sock`) registered in Kuma's settings. Reads gluetun's
  `State.Health.Status` — i.e. gluetun's own active egress healthcheck (ICMP/DNS every minute,
  TCP+TLS dial every 5 min through the tunnel), so "green" means real tunnel egress worked
  recently, not merely that the container is running. **Liveness only — no country assertion**
  (decoupled from `SERVER_COUNTRIES`; the country/leak check was dropped 2026-06-22). Interval
  60 s, **Retries = 2** (v2 still defaults new monitors to 0 — the silent-no-alert trap); same
  Gmail channel (no new secret). **Why this needs v2:** Kuma counts a running, healthchecked
  container `up` *only* when health = `healthy`, else `down` (PR #4372); v1 reported unhealthy as
  *pending* and never alerted.
### WUD — What's Up Docker (image-update notifications)
- Image: `ghcr.io/getwud/wud:latest` (arm64 supported). Added 2026-07-07 (roadmap #5).
  **Notify-only by construction:** the SMTP trigger is the only trigger defined — no update
  triggers exist, so WUD cannot recreate containers. Updates are performed deliberately in
  Portainer, at stack level (workflow below).
- **Running version: 9.3.0** (updated 2026-10-05; image built 2026-10-04, revision
  `fe4ca73`). Read the version from the image, **not** the UI footer:
  `docker image inspect ghcr.io/getwud/wud:latest --format '{{index .Config.Labels "org.opencontainers.image.version"}}'`,
  or match digests with `docker buildx imagetools inspect ghcr.io/getwud/wud:<version>`.
  **Footer currently shows v9.0.2 — known stale, cosmetic.** This container was created by
  a per-container Recreate, which carried the old `WUD_VERSION=9.0.2` over the image's
  `9.3.0` (see the update workflow below). It clears the next time Compose recreates `wud`
  (the next stack-level update that brings a new WUD image). To clear it sooner, remove the
  `wud` container and update the `monitoring` stack; state lives in `/opt/wud` and survives.
- Port **3002:3000** (host 3000 is Homepage's; WUD's internal port stays 3000). **Auth is now
  mandatory (upstream breaking change, hit 2026-09-14 on the 8.4.0→9.0.2 jump)** — WUD now
  hard-exits at boot if no admin user exists, rather than starting with anonymous UI access.
  Fixed via `WUD_AUTH_ADMIN_USER` / `WUD_AUTH_ADMIN_PASSWORD`, set in the `monitoring` stack
  env **and** referenced in the `wud` service's own `environment:` block — the stack-env panel
  alone doesn't inject anything into the container; both layers are required. Previous posture
  ("no basic auth, anonymous UI") no longer exists upstream. Same exposure posture otherwise:
  Tailscale/LAN only, never WAN.
- Volumes: `/var/run/docker.sock:ro` (same caveat as Kuma's socket — `:ro` locks the file,
  not the API) and `/opt/wud:/store` (state store, so a recreate doesn't re-announce every
  already-known update). `TZ=Europe/Athens`, `restart: unless-stopped`, shared log cap.
- **Watcher:** the default `local` socket watcher, `WUD_WATCHER_LOCAL_CRON=30 6 * * *`
  (daily 06:30 Athens — clear of the 04:00 backup window). All 16 containers watched
  (WATCHBYDEFAULT; 16 since UpSnap joined). **Digest watching is automatic:** WUD enables
  it by default for non-semver tags, and everything here runs `:latest` — no labels needed
  on any container.
  Consequence: detection reports "new digest," not a version delta — read the project's
  release notes for what changed. Daily cadence keeps registry pull-API quota pressure
  negligible (most images are lscr.io/ghcr.io; only ~5 on Docker Hub).
- **Email trigger:** `WUD_TRIGGER_SMTP_GMAIL_*` → `smtp.gmail.com` port **465**,
  `TLS_ENABLED=true`. NB that flag means **implicit TLS**, not STARTTLS — don't pair it
  with 587 (the other three Gmail senders on this box use 587/STARTTLS; WUD uses the other
  door, both fine with Google). Uses `FROM_ADDRESS` (bare `FROM` is deprecated);
  `FROM_NAME=pi-arr`; To = the `+piarr` plus-address. Credentials injected as Portainer
  stack env (`WUD_GMAIL_USER/PASS/TO`) — same pattern as the Homepage `HOMEPAGE_VAR_*`
  secrets, keeping the app password out of the YAML. It's the shared Gmail app password —
  the **fourth on-box copy**; see the auth map.
- **Update workflow — stack-level only (corrected 2026-10-05):** email / Homepage tile →
  WUD UI (`:3002`) to see what's pending → Portainer → **Stacks → the container's stack →
  Update the stack** with **Re-pull image** on → confirm the relevant Kuma monitors green
  after. Stay clear of the 04:00 backup window. Compose rebuilds each container from the
  stack definition (compose file + stack env) and only recreates services whose image or
  config changed. This is the one update procedure for **every** container on the box —
  the only exception is Portainer itself (its own compose file in `/opt/portainer`, updated
  over SSH; see **Portainer**).
  *Supersedes the earlier "per-container Recreate for any app except gluetun" workflow.*
  - **Never use per-container Recreate on a stack-managed container.** It doesn't rebuild
    from the definition — it clones the old container's stored config onto the new image.
    Docker stores an image's built-in `ENV` defaults in the container's config, merged with
    yours and indistinguishable from them, so Recreate re-sends the *old* image's defaults
    as explicit settings and they override the new image's. Confirmed 2026-10-05: WUD came
    up on the 9.3.0 image (`org.opencontainers.image.version=9.3.0`, image `ENV`
    `WUD_VERSION=9.3.0`) but with `WUD_VERSION=9.0.2` in the container. Cosmetic there; on
    an image that changes a functional default (`PATH`, an app path) it could break the
    app. Same class of problem as ISSUES.md #3, where Recreate sends a hostname you never
    set and fails outright on the five VPN-namespace apps. Upstream treats it as by design
    (portainer/portainer#2952 — reframed as a feature request and closed), so there's no
    fix to wait for.
  - **A stack re-pull updates *every* service in that stack with a newer image**, not just
    the one you came for. For `media` that includes **gluetun** whenever a new gluetun
    image exists: `depends_on: service_healthy` governs ordering, expect the five namespace
    apps to blip red together in Kuma (the normal gluetun-drop signature), and verify the
    kill switch after (`docker logs gluetun | tail -30` → assigned public IP still AirVPN).
    Optional refinement: pin gluetun to a version tag so a re-pull can never cycle it by
    surprise and a gluetun upgrade becomes an explicit tag edit.
- **Rollback:** the restic backup reverts *config only* — it cannot roll back an image
  (`:latest` still resolves to the new one after a restore). Image rollback = pin the
  previous version tag in the stack's compose and update the stack. (The former
  alternative — recreating against the old image ID while still on disk — went through
  per-container Recreate and is retired with it.)
- Clearing is automatic: on the next scan the running digest matches latest and the
  pending count drops — no acknowledge step. **Watch now** in the WUD UI forces the scan
  instead of waiting for 06:30.
- **Blind spot banked (2026-07-08):** digest watching detects *new* digests — it cannot detect
  a repo that has gone quiet because the project **moved or was renamed**. `fallenbagel/jellyseerr`
  froze when Jellyseerr merged into Seerr, and WUD reported nothing wrong for weeks — the exact
  failure #5 exists to prevent, defeated silently. A "suspiciously long time since any update"
  is a signal to check the project's homepage, not a comfort. (Found via the Seerr version
  banner in the app's own UI, not via monitoring.)  
---
 
## Stack: `dashboard`
 
Homepage (`gethomepage`) landing dashboard — a single info strip + service tiles for the whole
box. Added 2026-06-23. **Socket-free by decision:** no `docker.sock` mount — it uses service
widgets + ping, **not** container discovery (so it never gets Docker-daemon control, unlike
Kuma/Portainer). Authoring source for the compose + the two config YAMLs is in this repo under
`dashboard/` (see `dashboard/README.md`); on the box the stack lives in Portainer and the YAMLs
live in `/opt/homepage`.
 
### Homepage
- Image: `ghcr.io/gethomepage/homepage:latest` (arm64 supported). New Portainer stack `dashboard`,
  single service.
- `PUID/PGID=1000`, `TZ=Europe/Athens`, `restart: unless-stopped`, the shared log cap
  (`json-file`, `max-size: 10m`, `max-file: 3`).
- Port **3000:3000** (verified free on the host first).
- Volume `/opt/homepage:/app/config`, owned `1000:1000`. YAML-only (no DB).
- **`HOMEPAGE_ALLOWED_HOSTS` (required — Homepage refuses connections without it):**
  comma-separated `host:port`, no spaces. Currently `100.115.36.108:3000,10.0.1.59:3000`
  (Tailscale + current LAN); **add `10.0.69.x:3000` after the office→home move.**
- **Addressing rule (every widget + link):** `http://100.115.36.108:<port>` — Tailscale host IP,
  **never** container names, and **no trailing slash** (a trailing `/` breaks widgets — the #1
  cause of "API Error").
- **Secrets:** kept out of the YAML via Homepage's env-var substitution — values injected as
  `HOMEPAGE_VAR_*` (stack env) and referenced as `{{HOMEPAGE_VAR_NAME}}`. They live only on the
  box (Portainer stack env). If ever inlined instead, `chmod 600` the YAMLs like the Scrutiny one.
### `widgets.yaml` (top info strip)
- **Glances** info widget at `http://100.115.36.108:61208`, showing `cpu`, `mem`, `cputemp`,
  `disk: /`. The `version` field **must match the running Glances major version** (required for
  v4+, defaults to 3 if omitted) — set per the container, don't assume.
- A **datetime** widget.
### `services.yaml` groups
- **Media** — Jellyfin (`type: jellyfin`, **new** API key created in Jellyfin → Dashboard →
  Advanced → API Keys; **`version: 2`** added 2026-09-14 after Jellyfin jumped `:latest` from
  10.x to **12.0.0** — that major dropped the legacy `/emby/`-prefixed routes the widget's
  default (`version: 1`) calls, breaking the tile with `Unexpected end of JSON input`;
  `version: 2` switches it to the native endpoints Jellyfin ≥10.12/12.x expects), Jellyseerr
  (`type: jellyseerr`, key from Settings → General).  
- **Acquisition** — qBittorrent (`type: qbittorrent`, WebUI **username + password**, not a key),
  Sonarr/Radarr (`type: sonarr`/`radarr`, existing API keys), Prowlarr + Bazarr as plain links
  with a `ping` status dot. (NB: `ping` targets the host IP, so it confirms the Pi is reachable,
  not the app itself — all the VPN-gated apps share this one published host IP.)
- **Operations** — Uptime Kuma rollup (`type: uptimekuma`, `url: …:3001`, `slug:` = the published
  status-page slug, `fields: ["up","down","uptime","incident"]`), Scrutiny (`type: scrutiny`,
  `url: …:8082`, no key), WUD (`type: whatsupdocker`, `url: …:3002`,
  `fields: ["monitoring","updates"]` — watched/pending-update counts; **`username`/`password`
  required as of 2026-09-14** (`{{HOMEPAGE_VAR_WUD_USER}}` / `{{HOMEPAGE_VAR_WUD_PASS}}`) — WUD's
  9.0.2 upgrade locked its API behind mandatory auth, breaking the widget's prior no-credential
  call; same fix pattern as the other widgets: stack-env value in `dashboard`'s Environment
  variables **and** a matching line in the `homepage` service's `environment:` block, then the
  `{{HOMEPAGE_VAR_*}}` reference here), Portainer as a link, and **UpSnap** (added 2026-09-21)
  as a plain link tile: `icon: upsnap.png`, `href: https://pi-arr.tailfdeecd.ts.net` (the
  `tailscale serve` URL), `siteMonitor: http://100.115.36.108:8090/api/health`. `siteMonitor`
  (an HTTP probe of the app's own health endpoint) chosen over `ping` so the dot reflects
  UpSnap itself, not merely the Pi. **No widget, no wake button — by decision:** Homepage
  has no UpSnap widget and widgets are display-only (no action buttons); a link can't carry
  the `Authorization` header UpSnap's wake API requires. A `customapi` status widget would
  need a long-lived PocketBase impersonate token (non-renewable, silent expiry) — not worth a
  credential for a status UpSnap's own page shows one tap away. Waking bliss = tile → UpSnap
  UI → power button.  
### Kuma prerequisite
- A single **published** Uptime Kuma status page backs the rollup tile: all monitors (9 HTTP + the
  `pi-arr gluetun (VPN)` Docker-Container monitor + the `pi-arr disk space` Push monitor) in one
  group; the tile reads that page via its slug.
---
 
## Stack: `upsnap`
 
Single-service, standalone stack (not part of `media`/`monitoring`/`dashboard`) added
**2026-09-10**. Purpose: remote Wake-on-LAN for `bliss`, George's separate Ryzen 3700X
desktop (dual-boot Windows/Linux, MSI AM4 board) — not part of this box's own hardware.
Deployed via Portainer → Stacks → Add stack (web editor), not from a compose file in this
repo yet.
 
### UpSnap
- Image: `ghcr.io/seriousm4x/upsnap:5` — small SvelteKit/Go/PocketBase Wake-on-LAN web app.
- **Running version: 5.6.0** (verified 2026-09-21 from the UpSnap UI). The image carries **no
  OCI version label** — `docker image inspect … org.opencontainers.image.version` returns empty —
  so read the version from UpSnap's own UI. **CVE-2026-49819 / GHSA-w4jr-728f-5jhq** (critical:
  unauthenticated `POST /api/upsnap/init-superuser` lets anyone claim the *first* superuser on a
  fresh install, then a device's `wake_cmd` runs `/bin/sh -c` as **root**; affects 4.4.1–5.3.5)
  is patched in ≥5.4.0 — and was not exploitable here regardless, since the superuser was
  created on day one (the hole only exists while no superuser exists). Lesson for any future
  redeploy from an empty `pb_data`: create the superuser immediately.
- `network_mode: host` — required; it needs to emit a genuine L2 broadcast for the magic
  packet, which bridge networking can't do.
- `cap_add: NET_RAW`, `cap_drop: ALL` — NET_RAW is for its ping/nmap-based device status
  checks, not for sending the wake packet itself.
- Volume: `./data:/app/pb_data` (relative path). Deployed through Portainer's web editor, so
  Portainer resolved it to the **host** path `/data/compose/4/data` (read from `docker inspect
  upsnap`, 2026-11-30), **not** inside the `portainer_data` volume as this file used to say. That
  path is outside everything in the backup list, so **UpSnap's data is probably not backed up**.
  Open item: ISSUES.md #6.
- Env: `TZ=Europe/Athens`. `UPSNAP_HTTP_LISTEN` left unset — defaults to `0.0.0.0:8090`
  (baked into the image).
- Exposed on the tailnet: `sudo tailscale serve --bg http://localhost:8090` →
  `https://pi-arr.tailfdeecd.ts.net/`. No LAN port to remember from a phone.
- First-run auth is PocketBase's, not UpSnap's own: creating the superuser needs a one-time
  link printed to the container's startup log (Portainer → Containers → upsnap → Logs, or
  `docker logs upsnap`) — there's no plain signup form.
- Registered device — `bliss`: MAC `00:D8:61:9C:F0:12` (Realtek PCIe GbE), IP `10.0.69.235`,
  netmask `255.255.255.0`. IP and netmask are required fields in UpSnap's UI even though the
  whole point is waking a machine that's normally off with no live IP at all — they're used
  only for (a) the dashboard's status ping and (b) computing the subnet broadcast address;
  the actual wake is MAC-only and hardware-level, and doesn't touch bliss's IP stack. `bliss`
  is not on a DHCP reservation as of this writing (pending) — worth pinning on the Flint so
  the ping/broadcast-target facts don't drift if the lease changes.
- **Known gap:** deployed without the shared `x-logging: *default-logging` block every other
  container on this box carries — currently on Docker's unbounded default json-file driver.
  Low risk in practice (one small, low-traffic container) but inconsistent with this box's own
  log-rotation rule (see **Logging / log rotation** below). Add the anchor and recreate the
  stack next time it's touched.
- **Why `pi-arr` and not `homelab` (the Pi 3)** — pi-arr's Portainer was already open when this
  was being set up, and it turned out to be the better host regardless: already on bliss's LAN
  and on the tailnet with a stable IP, meaningfully more headroom than the Pi 3, and already
  Compose/Portainer-managed the same way as every other stack here.
- **Monitoring & dashboard (2026-09-21):** Kuma HTTP monitor `UpSnap` → `:8090/api/health`
  (retries 2, on the published status page, not in the backup maintenance window) — see
  **Stack: `monitoring`** → Uptime Kuma. Homepage: plain link tile in **Operations** with a
  `siteMonitor` dot on the same endpoint — see **Stack: `dashboard`** → `services.yaml`. WUD's
  `WATCHBYDEFAULT` picks it up for image-update digests with no extra config.
- **Never put a PocketBase *superuser* token in any config** (Homepage env, scripts, etc.).
  PocketBase's impersonate tokens can be long-lived, but a superuser one can do anything —
  on UpSnap that includes setting a device's `wake_cmd`, i.e. root command execution. If a
  token-based integration is ever wanted, use a dedicated **non-superuser** UpSnap user with
  minimal device permissions, and note its expiry date (impersonate tokens are not renewable).
---
 
## Logging / log rotation (all containers)
 
Per-service log caps so container logs can't fill the root partition (roadmap #3, 2026-06-19).
Chose compose-level `logging:` over `/etc/docker/daemon.json` deliberately — see the gotcha below.
 
- **Both stacks:** a shared YAML anchor at the top of each compose, with `logging: *default-logging`
  on every service:
  ```yaml
  x-logging: &default-logging
    driver: json-file
    options:
      max-size: "10m"
      max-file: "3"
  ```
- **Portainer:** same caps, in the `logging:` block of its own compose file
  (`/opt/portainer/docker-compose.yml`) — see the Portainer table.
- Result: all 14 containers across `media`/`monitoring`/`dashboard` cap at 10 MB × 3 = 30 MB
  each (~420 MB worst case). **`upsnap` (added 2026-09-10) is not yet on this scheme** — see
  its known-gap note above; treat the 14-container figure as not yet including it.
- **Why not `daemon.json`:** (1) daemon log-opts apply only to **newly created** containers and
  need a full **daemon restart** to load — and a daemon restart force-cycles gluetun, with the
  namespace apps **not** ordered by `depends_on` (that's Compose-only, not honoured on daemon
  restart / reboot). (2) `daemon.json` is a host file **outside the restic backup set**, so the
  caps wouldn't survive a bare-metal restore; per-service `logging:` lives in the backed-up
  compose. Applying it was a normal Portainer stack redeploy (compose changed → services
  recreated); gluetun's recreate was attended and Compose-orchestrated, kill switch verified.
---
 
## Low-disk-space alert (host-level)
 
Dual-layer free-space alert on `/` (single filesystem — OS + all data). Roadmap #3, 2026-06-19.
Host script + systemd timer, mirroring the backup machinery; decoupled from Docker on purpose.
 
- **Script:** `/usr/local/sbin/pi-arr-disk-alert.sh` (root, 700). Measures free GB on `/` via
  `df -B1` (byte-exact, no column-counting), then branches:
  - **OK** (> 90 G free) → push `up` heartbeat to Kuma.
  - **WARN** (≤ 90 G, ~19% free) → push `down` to Kuma → WARN email via Kuma's channel.
  - **CRITICAL** (≤ 35 G, ~7.5% free) → push `down` to Kuma **and** send a host email via
    **msmtp** (subject `[pi-arr] CRITICAL: low disk space`). Both channels fire at CRIT.
  - Thresholds are constants at the top of the script. Set conservatively for the **QLC** drive
    (keep headroom — see Host → Storage). Each send helper ends in `|| echo … >&2` so a failure
    in one channel never aborts the run (and never suppresses the other) under `set -e`.
- **Timer:** `pi-arr-disk-alert.timer` → `pi-arr-disk-alert.service` (oneshot), every **15 min**
  (`OnBootSec=5min`, `OnUnitActiveSec=15min`, `Persistent=true`). The service depends on
  `network-online.target` but **deliberately NOT** `docker.service` — the msmtp path must fire
  even when Docker is wedged.
- **msmtp:** config at `/etc/msmtprc` (root, **600**) → `smtp.gmail.com:587`, STARTTLS, Gmail
  **app password** (this is the **third** on-box copy of that password — see auth map).
  `logfile /var/log/msmtp.log`. `From: pi-arr <…>`, `To: …+piarr@gmail.com` (threads/filters with
  the other pi-arr mail). NB: a zero exit is **not** proof of delivery — confirm by inbox / the
  log's `250` line, same lesson as the Scrutiny test.
- **Kuma side:** the `pi-arr disk space` Push monitor, heartbeat 1800 s (see Uptime Kuma section).
- **Verified** by a real fill-test (`fallocate` on `/`) crossing WARN then CRITICAL on genuine
  `df` output — both channels confirmed, then fillers removed and space reclaimed to baseline.
---
 
## VPN exit check — retired 2026-06-22 (now a Kuma Docker Container monitor)
 
The host-level VPN exit check (script `pi-arr-vpn-check.sh` + systemd timer + Kuma Push monitor,
roadmap #8) was **removed 2026-06-22**. It joined a throwaway `curlimages/curl` container to
gluetun's namespace, queried `ipinfo.io`, and asserted the exit country. Why it was replaced:
- **Throttling:** AirVPN's shared exit IP collectively blew ipinfo's unauthenticated limit
  (1,000 req/day, **per IP, shared across all users on that exit**), so the check intermittently
  got a 429 with no parseable country and false-flagged `down` ("egress OK but no country").
- **Country coupling:** asserting the exit country tied the monitor to `SERVER_COUNTRIES`, which
  is meant to change freely.
 
Replaced by the **`pi-arr gluetun (VPN)` Docker Container monitor** (see **Stack: `monitoring`**
→ Uptime Kuma): it reads gluetun's own `State.Health.Status` via the Docker socket — the same
egress-liveness signal (gluetun's healthcheck actively pings/DNS-queries each minute and
TCP+TLS-dials every 5 min through the tunnel), with no external lookup, nothing to rate-limit,
and gluetun never touched. **Dropped in the swap:** the country/leak assertion — liveness only
now. **Deleted:** `/usr/local/sbin/pi-arr-vpn-check.sh`,
`/etc/systemd/system/pi-arr-vpn-check.{service,timer}`, the embedded Kuma push token (died with
the script), and the pre-pulled `curlimages/curl` image.
---
 
## Backups — off-box config snapshots
 
Encrypted, deduplicated snapshots of the **config** (not media) to **Google Drive**, run by a
host-level systemd timer as **root**. Decoupled from Docker on purpose (survives a wedged
daemon). Roadmap item #1; restore verified to scratch and over live.
 
### Tooling (host binaries, not containers)
- **restic** 0.18.0, repo format v2 / compressed — `apt install` then `restic self-update`.
- **rclone** (official install script, current arm64) — provides the Drive backend; restic
  has no native Drive backend and shells out to rclone (`rclone:<remote>:<path>`).
### Repository
| Field | Value |
|-------|-------|
| Backend | Google Drive via rclone remote `gdrive` |
| Scope | `drive.file` — least privilege; rclone sees **only files it created**, not the rest of the Drive |
| OAuth | own Google Cloud client (Desktop app), **published to production** (Testing mode expires tokens after 7 days) |
| Repo | `rclone:gdrive:rclone/restic-pi-arr` (ID `bd9ae25b`) |
 
### What's captured
- `/opt/arr` — all app configs.
- `/opt/homepage` — the Homepage dashboard config (YAML-only). **Added to the include set
  2026-06-23** when the `dashboard` stack was built — it sits outside `/opt/arr`, so it had to be
  added explicitly to the script's path list or it wouldn't be captured. `--group-by host`
  retention absorbs the changed path-set automatically. YAML-only (no DB), so it does **not** join
  the pre-backup container-stop list — safe to snapshot live.
- `/opt/portainer` — Portainer's own compose file. Added 2026-07-07 and confirmed in a snapshot
  that day.
- `/var/lib/docker/volumes/portainer_data/_data` — the Portainer volume, which holds the
  **stack definitions** at `compose/<id>/docker-compose.yml`. It does **not** hold the data of
  stacks that use relative paths: `upsnap`'s `./data` is on the host at `/data/compose/4/data`.
  Because the compose was pasted into Portainer's editor, the gluetun **WireGuard secret is
  inline in there** — this is the crown jewel. `/opt/arr` + these compose files rebuild the box
  on a fresh Portainer without needing Portainer's own DB.
- **Excluded:** `/opt/arr/jellyfin/cache` (~5.9 GB of regenerable transcodes — see ISSUES.md #1).
- **Not added:** `/opt/wud` (WUD's state store) — regenerable (WUD rebuilds it by rescanning;
  worst case is a repeated update notification), so deliberately outside the set.
### Schedule & consistency
- `pi-arr-backup.timer` → `pi-arr-backup.service` (oneshot) → `/usr/local/sbin/pi-arr-backup.sh`.
- Fires `*-*-* 04:00` Athens, `RandomizedDelaySec=15min`, `Persistent=true` (runs a missed
  backup after downtime).
- For a mid-write-safe snapshot the script **stops the eight app containers** (bazarr,
  qbittorrent, sonarr, radarr, prowlarr, jellyfin, jellyseerr, portainer), backs up, then
  restarts them. **gluetun is left running** — it has no DB and must never cycle (kill switch
  stays up; apps rejoin its namespace on restart). `upsnap` is **not** on this stop list,
  and its data is probably not captured at all (see ISSUES.md #6). Downtime ≈ 30–60 s. A `trap`
  guarantees the apps restart even if the backup fails or the job is killed.
- Retention (run after restart; repo-only, no downtime): `forget --group-by host
  --keep-daily 7 --keep-weekly 4 --keep-monthly 12 --prune`. `--group-by host` keeps all
  pi-arr snapshots on one timeline regardless of path-set changes.
### Credentials — where they live
- **restic repo password** — the one unrecoverable secret. Master copy is **off-box** (in
  george's password manager); on-box at `/root/.config/restic/password` (root, 600) for
  unattended runs. That file is outside the backup set, so it never lands in the repo.
- **rclone configs — two independent copies, by necessity.** `/home/george/.config/rclone/`
  for interactive use; `/root/.config/rclone/` for the backup job. They must be separate
  because rclone **rewrites its config on every token refresh (~hourly)** — a shared file run
  under sudo gets chowned to root and locks george out. Both hold the same token; root's is
  the one the job depends on.
### Restore (disaster recovery)
On any machine with restic + rclone and the two secrets (repo password + an rclone config
carrying a valid token, or re-auth of the same OAuth client):
 
```bash
sudo RCLONE_CONFIG=/root/.config/rclone/rclone.conf \
  restic -r rclone:gdrive:rclone/restic-pi-arr \
  --password-file /root/.config/restic/password \
  restore <snapshot-id> --target <path>
```
 
`--target /` restores in place (stop the apps first; add `--exclude /opt/arr/gluetun` while
the VPN is running). Recreate the two stacks from the restored compose files, restore
`/opt/arr` alongside.
 
### Gotchas banked
- **A `drive.file` repo is visible only to the token that created it** — every restic/rclone
  op must use a config carrying that token, or the repo appears not to exist.
- **`sudo restic` uses *root's* default rclone config**, not george's — point it with
  `RCLONE_CONFIG=` (the script exports this).
- **Restore over live defaults to overwrite, not delete** — changed files revert, newer extra
  files are left in place. Use `--delete` only after a `--dry-run` (and it requires an
  `--include`/`--exclude` when `--target /`).
- **Still unrehearsed:** zero-to-restored on *bare metal* (fresh box, nothing but the repo +
  the two passwords). The mechanism is proven; the from-scratch drill is the final check.
- **The backup systemd unit had no `$HOME` — restic ran without a cache (2026-06-17 to
  2026-09-17).** `pi-arr-backup.service` set no `Environment=HOME=` and no `User=`, so it had
  no `$HOME` at all despite running as root (an interactive `sudo -u root env` check is **not**
  representative — login shells set `$HOME`, bare systemd units don't). Restic silently fell
  back to no local cache, re-pulling index/blob metadata from Drive on every run — backups
  stretched from ~30–60 s to ~14–15 min, eventually pushing the nightly restart past the Kuma
  maintenance window (caught 2026-09-17, see ISSUES.md #4). **Fixed:**
  `Environment=HOME=/root` added to the unit; cache now persists at
  `/root/.cache/restic/<repo-id>/`.
---
 
## Filesystem layout (on the single NVMe)
 
```
/data
├── torrents/{movies,tv}     # qBittorrent download targets
└── media/{movies,tv}        # Sonarr/Radarr libraries; Jellyfin reads here
/opt/arr/{gluetun,qbittorrent,prowlarr,sonarr,radarr,bazarr,jellyfin,jellyseerr}
/opt/scrutiny/{config,influxdb}                    # config/ holds scrutiny.yaml (notify config, 600)
/opt/uptime-kuma                                   # Uptime Kuma data (SQLite kuma.db + history)
/opt/portainer/docker-compose.yml                  # Portainer's own compose file (its data is the portainer_data volume)
/opt/homepage                                      # Homepage dashboard config (widgets.yaml, services.yaml; owned 1000:1000)
/opt/wud                                           # WUD state store (regenerable; deliberately outside the backup set)
 
# upsnap's own data (PocketBase DB: device list, MAC/IP/netmask, superuser account) lives
# on the host at /data/compose/4/data, not /opt and not the portainer_data volume (ISSUES.md #6)
 
# off-box backup machinery (host-level)
/usr/local/sbin/pi-arr-backup.sh                   # backup wrapper (root, 700)
/etc/systemd/system/pi-arr-backup.{service,timer}
/root/.config/restic/password                      # repo password (root, 600)
/root/.config/rclone/rclone.conf                   # backup job's rclone config
/home/george/.config/rclone/rclone.conf            # george's rclone config (interactive)
 
# low-disk-space alert machinery (host-level)
/usr/local/sbin/pi-arr-disk-alert.sh               # disk-alert script (root, 700)
/etc/systemd/system/pi-arr-disk-alert.{service,timer}
/etc/msmtprc                                       # msmtp config + Gmail app password (root, 600)
/var/log/msmtp.log                                 # msmtp send log (real SMTP errors land here)
```
- `/data` and its subtrees are owned `1000:1000`.
- Downloads and media live on the **same filesystem** so Sonarr/Radarr move grabs by
  hardlink (no double-write, no extra space). Keep this property if storage is ever added.
  **Verified 2026-06-19:** an imported title shows the **same inode** under both
  `/data/torrents` and `/data/media` with **link count 2** (checked via
  `find /data/media -links +1` then `find /data/torrents -inum <inode>`) — one physical
  file, two names. This is what makes the qBittorrent "remove torrent + files" seeding limit
  safe for arr-imported titles: it drops the torrent's link, and the library copy survives.
---
 
## Service access (via Tailscale `100.115.36.108`, or LAN IP)
 
| Service | Port | Notes |
|---------|------|-------|
| Portainer | 9443 | HTTPS |
| Homepage | 3000 | landing dashboard (`dashboard` stack) |
| Jellyfin | 8096 | media playback |
| Jellyseerr | 5055 | requests / discovery |
| qBittorrent | 8080 | behind VPN (published on gluetun) |
| Prowlarr | 9696 | behind VPN |
| Sonarr | 8989 | behind VPN |
| Radarr | 7878 | behind VPN |
| Bazarr | 6767 | behind VPN |
| Glances | 61208 | metrics |
| Scrutiny | 8082 | drive health |
| Uptime Kuma | 3001 | service up/down monitoring |
| WUD | 3002 | image-update notifications (`monitoring` stack) |
| FlareSolverr | 8191 | internal only (not published) |
| UpSnap | 8090 | Wake-on-LAN relay for `bliss` (standalone `upsnap` stack); reached via `https://pi-arr.tailfdeecd.ts.net/` (tailscale serve), not the raw port. Health: `:8090/api/health` (Kuma + Homepage probe) |
 
---
 
## API keys / auth map (where to find them)
 
- qBittorrent: authenticated by **WebUI username/password** (no API key).
- Each *arr app's API key: app → Settings → General. Used by:
  - Prowlarr → Sonarr & Radarr
  - Bazarr → Sonarr & Radarr
  - Jellyseerr → Sonarr & Radarr
  - Homepage → Sonarr & Radarr (read-only widget queries; reuses the existing keys)
- **Jellyfin API key (Homepage)** — a **new** key created in Jellyfin → Dashboard → Advanced →
  API Keys for the Homepage `jellyfin` widget (the box's first Jellyfin API key; Jellyseerr uses
  Jellyfin's auth, not an API key). Revoke/regenerate from the same screen.
- **Homepage widget secrets** — Jellyfin/Jellyseerr/Sonarr/Radarr keys + the qBittorrent WebUI
  username/password are kept out of the YAML via env-var substitution: injected as `HOMEPAGE_VAR_*`
  through the `dashboard` Portainer stack env and referenced as `{{HOMEPAGE_VAR_NAME}}` in
  `/opt/homepage/services.yaml`. They live only on the box (Portainer stack env). No new external
  credential — they're copies/uses of keys already documented above.
- **WUD admin credential (new, 2026-09-14)** — `WUD_AUTH_ADMIN_USER` / `WUD_AUTH_ADMIN_PASSWORD`,
  required once WUD 9.0.2 made auth mandatory. Two on-box copies: the `monitoring` stack env
  (feeds the `wud` service's own `environment:` block, where WUD checks it at boot) and the
  `dashboard` stack env as `HOMEPAGE_VAR_WUD_USER`/`PASS` (reused as the Homepage widget's login,
  same value — not a separate account). Chosen by George directly in Portainer; not stored by
  Claude.  
- VPN credentials: in the gluetun service environment (WireGuard keys/addresses).
- Notification email (Scrutiny + Uptime Kuma + host msmtp + WUD): a Gmail **app password**
  (2FA enabled). Four on-box copies, by necessity: inline in the shoutrrr URL in
  `/opt/scrutiny/config/scrutiny.yaml` (Scrutiny); in Uptime Kuma's SQLite DB
  (`/opt/uptime-kuma/kuma.db`); in `/etc/msmtprc` (root, 600) for the host low-disk-space
  CRITICAL alert; and in the `monitoring` Portainer stack env (`WUD_GMAIL_PASS`) for WUD's
  update-notification emails (2026-07-07). Master copy in george's password manager.
  Revoke/rotate via Google Account → Security → App passwords (rotating means updating all
  four on-box copies).
- Backup secrets (restic repo password, rclone OAuth token): see **Backups → Credentials** above.
- **Uptime Kuma push token** — the `pi-arr disk space` Push monitor has a token embedded in its
  host script (`pi-arr-disk-alert.sh`, root/700). Not a credential to any external service — the
  token only lets a local caller post heartbeats to that one monitor — but kept out of
  world-readable files all the same. Regenerate from the monitor's page in Uptime Kuma if ever
  needed. (The former `pi-arr vpn exit` monitor's token was retired with that monitor on
  2026-06-22 — see **VPN exit check — retired**.)
- **UpSnap superuser** — created via the one-time PocketBase setup link (see Stack: `upsnap`);
  password chosen by George directly in the browser, not stored by Claude. No UpSnap/PocketBase
  token is stored anywhere on the box (the Homepage tile and Kuma monitor both use the
  unauthenticated `/api/health` endpoint) — by design; see the superuser-token warning under
  Stack: `upsnap`.
