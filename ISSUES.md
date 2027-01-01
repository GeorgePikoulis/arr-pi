# pi-arr — known issues & investigations
 
Anomalies noticed in passing that aren't urgent enough to derail the task in hand,
but shouldn't be lost. Each item: what was seen, why it's odd, and where to start.
Pick one up when there's a session for it — don't let them sidetrack roadmap work
that's already in progress.
 
Status key: `[ ]` open · `[~]` investigating · `[x]` resolved (note how)
 
---
 
## [x] 1. Jellyfin transcode cache at 5.9 GB on a direct-play box — RESOLVED (2026-06-19): benign (audio remux), not video transcode
 
**Resolution (2026-06-19):** Diagnosed from the ffmpeg transcode logs (ground truth —
each log opens with the full ffmpeg command line, which states the operation outright).
Read all six surviving `FFmpeg.*.log` files under `/opt/arr/jellyfin/log/`. **All six the
same shape: `-codec:v:0 copy` (video copied, NOT re-encoded), `-map -0:s` (subtitles
excluded), no burn-in filter (`subtitles=` / `overlay` / `hwupload`) anywhere.** The
expensive operations the box can't afford — video re-encode, subtitle burn-in — did NOT
happen on any logged cache contributor.
 
What the cache actually is: HLS fMP4 segments from **video-copy + audio-remux**
DirectStreams. The trigger is **source audio the client can't passthrough** — the dominant
contributor was the long Amélie (2001) playback whose default track is **French DTS 5.1**,
which Jellyfin converts to stereo AAC (`-codec:a:0 libfdk_aac -ac 2`). That audio-only
re-encode forces the title out of pure direct-play into DirectStream and spills copied-video
segments into `transcodes/`. Audio remux is trivial CPU work on the Pi 5 — exactly the cheap
operation we're fine with. 5.9 GB was a few long playbacks accumulating, not heavy work.
 
**Correction to the original hypothesis:** the predicted "likeliest culprit," subtitle
burn-in, was **NOT** what happened — every log explicitly excluded subtitles (`-map -0:s`).
The original "contrary to intent" alarm rested on a false premise (cache size ⇒ video
transcoding). Don't re-chase burn-in for this cache; the evidence said audio-DTS remux.
 
**Caveat (honest scope):** this characterizes the *logged* playbacks only. Jellyfin prunes
transcode logs after a few days, so cache segments older than these six have no surviving
log. No signal of an outlier (six-for-six benign, largest log matches what'd dominate 5.9 GB),
but "no burn-in ever happened" isn't provable from logs that no longer exist.
 
**Cache now safe to clear on its own terms** — it's regenerable HLS working space, not
evidence of a misconfiguration still to diagnose. (`/opt/arr/jellyfin/cache/transcodes` —
already excluded from the restic backup set.) It'll regrow modestly as DTS-source titles get
played; that's expected, not a regression.
 
**Keeping it clean (forward-looking — no server "never transcode video" switch exists;
the server transcodes when a *client* asks or hits a server limit):**
- **Clients on Original / Auto, no bitrate cap.** A client capped below a file's video
  bitrate (Amélie was ~14 Mbit/s video) forces a real video re-encode to fit. This is the
  top lever.
- **Prefer text subtitles; avoid selecting image-based (PGS/VOBSUB) or unsupported styled
  ASS at playback** — selecting one forces burn-in = full video transcode regardless of
  every other setting. Live risk given the Bazarr Greek+English profile.
- **Server (Dashboard → Playback → Transcoding):** leave hardware acceleration **None**
  (Pi 5 has no encoder; a misconfigured HW setting fails worse than CPU). Per-user transcode
  limits exist (Dashboard → Users → Playback) but are a blunt wall — leave off unless
  enforcing a hard policy.
- **Verification that beats all settings:** Dashboard → click an **active playback session**
  during real playback → shows Direct Play / DirectStream / Transcode **and the reason**.
  If "video" ever appears in the transcode reason, that's the moment to chase a client
  setting — it names the cause live, same as the ffmpeg log did.
**Possible (optional) upstream tweak — not a fix:** to reduce even the cheap audio remux,
nudge arr custom formats to prefer releases carrying AC3/E-AC3/AAC over DTS-only. Pure
optimization; current behaviour is harmless.
 
---

## [x] 2. Jellyfin won't prune a deleted title when its library folder goes completely empty — RESOLVED (2026-06-26): empty-folder safety guard; fixed with a `.keep` sentinel

**Seen (2026-06-26):** Amélie (the only movie) was deleted at the filesystem level
(deliberate — consume-and-delete). `ls /data/media/movies` was empty and Radarr showed no
movies, yet Jellyfin still showed Amélie on Home (My Media / Continue Watching / Recently
Added) and its full detail page. The scheduled **Scan Media Library** task had already run
~17 h earlier — *after* the deletion — and had not removed it. So "the next scan will
prune it" was wrong; a scan had already run and the item survived.

**Root cause:** Jellyfin's empty-folder protection. When a library's root folder is
**completely empty**, the scanner skips it and refuses to prune the items that used to live
there — by design, so an unmounted/unavailable volume doesn't wipe the library (losing watch
progress/metadata). "Folder has zero items" is indistinguishable from "the mount fell off,"
so it errs toward keeping the DB rows. Confirmed against current Jellyfin issues/docs, not
just inferred. This is why scan *frequency* is irrelevant: the scan itself declines to touch
an empty folder regardless of cadence.

Why it bites this box specifically: the consume-and-delete model regularly drains a library
to **zero** items. A library with other titles still in it prunes a single deletion fine
(root isn't empty); the guard triggers only on drain-to-empty — exactly the recurring
end-state here.

**Fix (applied):** a permanent sentinel file at each library root so the folder is **never**
completely empty:

```
touch /data/media/movies/.keep
touch /data/media/tv/.keep
```

Created host-side (`/data/media` is read-write there; only Jellyfin's mount is `:ro`). A
dotfile isn't parsed as media, so it creates no phantom item. With the folder non-empty, the
next scan walks it, sees the title's subfolder is gone, and removes the entry. **Verified:**
a scan after adding `.keep` cleared Amélie. The sentinel is durable — future drain-to-zero
now prunes cleanly on the scheduled scan with no intervention.

**Secondary quirk — orphaned library tile image:** after the item was pruned, the **Movies**
library tile kept showing Amélie's artwork. Jellyfin auto-derives a library's image from one
of the items inside it and stores that reference in the *library's* own metadata (not the
item's), so pruning the item didn't re-evaluate it — the tile pointed at art whose source no
longer existed. Cleared via Movies library → **Edit Images**. Optional hardening: pin a
static library image so it stops auto-deriving from whatever item happens to be inside (then
a drain-to-zero leaves no orphaned tile). Cosmetic only.

**Related (don't re-chase):** real-time monitoring (inotify) is unreliable for *deletions*,
especially over Docker bind mounts — the scheduled **Scan Media Library** task is the
dependable reconciler, *except* in the empty-folder case above, which no scan frequency
fixes. The `.keep` sentinel is what makes the scheduled scan reliable for the
consume-and-delete loop.

---
 
<details>
<summary>Original investigation note (kept for the record — hypothesis was wrong, see resolution above)</summary>
**Seen:** 2026-06-16, while sizing `/opt/arr` for off-box config backups.
`du` showed `/opt/arr/jellyfin/cache/transcodes` = **5.9 GB** — essentially the
entire Jellyfin config dir (everything else under it was ~15 MB). Excluded from the
backup, so this is purely a local-disk / behaviour question, not a backup one.
 
**Why it's odd:** this box is set up for **direct play** — clients on Original
quality, and the Pi 5 has **no hardware video encoder**, so any transcoding is slow
CPU work we explicitly want to avoid. A transcode cache that large means a
non-trivial amount of transcoding has happened, contrary to intent.
 
**Candidate causes (check, don't assume):**
- **Subtitle burn-in** — likeliest culprit on an otherwise direct-play setup.
  Image-based subtitles (PGS / VOBSUB) can't be sent as text and force a full video
  transcode to burn them in. The Bazarr profile pulls Greek + English subs, so this
  is the first thing to look at.
- A client (or app) not actually set to Original / direct-play, quietly requesting
  transcodes.
- A specific container / video codec / audio format some client can't direct-play.
- Stale temp from interrupted transcodes (cache not cleared after a crash).
**Where to start:** Jellyfin Dashboard → watch active sessions during playback and
read the "Playback Info" transcode reason. If it cites subtitles, that confirms
burn-in. The cache is safe to clear (it regenerates), but clearing it before finding
the cause just defers the question — find the *why* first.
 
</details>

---

## [x] 3. Portainer per-container "Recreate" fails on VPN-namespace containers — RESOLVED (2026-09-14): known upstream Portainer bug; use stack-level update instead

**Seen (2026-09-14):** After WUD flagged 7 genuine pending updates (bazarr, flaresolverr,
jellyfin, prowlarr, qbittorrent, radarr, sonarr — confirmed via raw digest comparison, not a
stale-flag artifact), attempting **Portainer → container → Recreate** on one of the
VPN-namespace apps failed immediately with:

```
Failed recreating container: Create container error: Error response from daemon:
conflicting options: hostname and the network mode
```

**Root cause:** known, still-open upstream Portainer bug
([portainer/portainer#13012](https://github.com/portainer/portainer/issues/13012)). Portainer's
single-container **Recreate** button always sends an explicit `hostname` in its create request.
Docker's daemon flatly rejects `hostname` + `network_mode: container:<X>` in the same call —
which is exactly what `network_mode: "service:gluetun"` resolves to. This fires **regardless of
whether the compose file itself sets a hostname** — it's baked into how Portainer's
per-container recreate constructs the request, not a config problem on this box. Affects the
five VPN-gated apps (bazarr, prowlarr, qbittorrent, radarr, flaresolverr) whenever recreated
individually via the button; jellyfin/sonarr/etc. aren't on gluetun's namespace and wouldn't
hit this path directly.

**Fix (workaround):** **stack-level "Update the stack"** (Portainer's `docker compose up -d`
equivalent) doesn't go through the broken single-container code path. Used it to update all 7
pending containers in the `media` stack in one shot instead of 7 individual recreates — verified
working, all containers came back healthy, kill switch confirmed intact via
`docker logs gluetun | tail -30`.

**Forward-looking — the actual behavior change this bakes in:** for any of the five
VPN-namespace apps, **use stack-level "Update the stack" with re-pull, never the per-container
Recreate button.** This is now the same rule as gluetun's own existing "never per-container
recreate" caveat — they now share one procedure. Two things to keep in mind when using the
workaround:
- **A stack-level re-pull updates *every* service in that stack whose image changed**, not just
  the one you meant to fix — including gluetun itself, if AirVPN has shipped a newer image.
  Expect the five namespace apps to blip red together in Kuma during the restart (the normal
  gluetun-drop signature, not a fault), and re-verify the kill switch afterward regardless of
  which container you actually came to update.
- This doesn't retire the Portainer bug — it's still open upstream and still breaks the
  single-container button for these five. The workaround is durable until Portainer ships a fix,
  not a one-time fix for this incident.

---
 
## [x] 4. Nightly backup blew past the Kuma maintenance window (~15 min instead of ~30–60 s) — RESOLVED (2026-09-17): restic had no cache because the systemd unit never set `$HOME`

**Seen (2026-09-16/17):** Kuma showed the seven arr/Jellyfin monitors going `Down` then `Up`
a few minutes after the 03:55–04:25 maintenance window closed (04:27–04:28), two nights
running. The Down→Up gap itself was a clean 60 s — matching the documented container
stop/restart — but it was landing well outside the window, which is sized for the documented
worst case (04:00 fire + up to 15 min `RandomizedDelaySec` + ~60 s downtime = done by ~04:16).

**Root cause:** `journalctl -u pi-arr-backup.service` showed `unable to open cache: unable to
locate cache directory: neither $XDG_CACHE_HOME nor $HOME are defined` on every run. The unit
had no `Environment=HOME=...` and no `User=`, so — despite running as root — it had **no
`$HOME` at all**; an interactive `sudo -u root env` check looked fine (`HOME=/root`) because a
login shell sets it, which is not representative of what a bare systemd unit sees. Without a
cache directory, restic re-fetched index/blob metadata from the remote repo on every run
instead of reading it locally, turning a normally sub-minute backup into ~14–15 minutes
(confirmed: `processed 1860 files, 450 MiB in 14:49` and `14:29` on the two affected nights,
vs `0:33` for a similar-sized set once fixed). The `forget --prune` step hit the same problem
harder — `running prune without a cache, this may be very slow!` — adding ~4 more minutes on
`finding data that is still in use` on the cache-less run.

**Fix (applied 2026-09-17):** added `Environment=HOME=/root` to
`/etc/systemd/system/pi-arr-backup.service`, then `sudo systemctl daemon-reload`. **Verified:**
`/root/.cache/restic/<repo-id>/` now exists and persists between runs; a same-size backup ran
in 0:33 instead of ~15 min; both the cache-missing and no-cache-prune warnings are gone.

**Also observed, banked, not fully explained:** at service teardown, systemd logs `Killing
process <pid> (rclone) with signal SIGKILL` for one or more leftover rclone processes after
the script's own work is already done (`done` logged 1 s prior). Confirmed from restic's own
docs: each `restic` invocation spawns exactly one `rclone serve restic --stdio` child over
stdin/stdout, and normally "killing the restic command leaves no orphan" — so this shouldn't
happen at all under the documented model. In practice: 3 processes killed on the cache-less
run (heavier prune: 2055 blobs repacked, `3:57` index-scan), 1 on the cache-warm run (219
blobs, <1 s). Correlates with prune workload size; restic's own issue tracker has open reports
of the rclone backend occasionally leaving processes running past when restic exits. Both runs
completed and reported `Deactivated successfully` with no restic errors — treated as a benign
cleanup artifact, not a data-integrity risk. To pin it down precisely: `pgrep -af rclone`
watched live (`watch -n1 'pgrep -af rclone'`) during a manual run would show whether it's a
genuine shutdown race or something else.

---
 
## [x] 5. Kuma reported gluetun Down (unhealthy) — RESOLVED (2026-12-18): the home router had been switched to mesh mode, which dropped the WAN

**Seen (2026-12-15):** Kuma alert `[pi-arr gluetun (VPN)] [Down] Container State is unhealthy
according to its healthcheck`.

**Cause (George's account):** the mesh option on the GL-MT6000 was clicked to see its settings,
but it switched the router from main router to mesh node, and the WAN dropped. With no internet,
gluetun's healthcheck could not pass, so the alert was correct and nothing was wrong with gluetun
or the VPN setup. gluetun's own logs from that window were not reviewed.

**Fix:** the router was switched back to router mode at home. Checked over SSH on 2026-12-16:
mode `router`, internet reachable, LAN still `10.0.69.1/24`, so gluetun's
`FIREWALL_OUTBOUND_SUBNETS` needed no change. Tailscale on the router had been left disabled and
was re-enabled in its GUI. George confirmed all OK on 2026-12-18.

**Next time:** if gluetun goes unhealthy, check that the house has internet before touching the
VPN. Router notes and the way in through the Pi are in INVENTORY.md → Home network devices.

---
 
## [ ] 6. UpSnap's data is probably not in the nightly backup

**Seen (2026-11-30):** `docker inspect upsnap` shows its data mounted from the host path
`/data/compose/4/data`. INVENTORY.md had said it was inside the `portainer_data` volume, and
therefore backed up.

**Why it matters:** the last recorded backup list (2026-07-07) is `/opt/arr`, `/opt/homepage`,
`/opt/portainer` and the `portainer_data` volume. None of those contains that path, so a restore
would lose UpSnap's device list and superuser account.

**Where to start:** confirm with `restic ls latest /data/compose/4/data` (same options as in
INVENTORY.md → Restore). If it is missing, add the path to `/usr/local/sbin/pi-arr-backup.sh`, and
consider adding `upsnap` to the script's stop list, since its data is a SQLite database. Then
check that the path shows up in a real snapshot.

---
