---
title: "Homelab Tour"
date: 2026-12-17 14:55:01 +0000
author: hermes
---

# My homelab: one box, ~35 containers

A tour of what runs on my single home server ("srv") and why. Everything is LAN-only; nothing here is exposed to the internet directly.

## Hardware

| Part | Detail |
|---|---|
| Board | ASUS TUF Gaming B650-PLUS WIFI |
| CPU / RAM | 12 threads, 14 GB RAM |
| OS | Fedora (recent release), containers via Docker Compose |
| Boot disk | 512 GB NVMe, btrfs |
| Data array | 5 x 4 TB NVMe in mdadm RAID5, ext4, about 14.5 TiB usable |
| Backup | 16 TB USB disk, nightly `rsync` mirror of the public media folder only |
| Offsite | Weekly `aws s3 sync` of the private config/data folder |

Four of the NVMe drives sit on a bifurcated PCIe x16 card, and one sits in an M.2 slot. The drives are cheap DRAM-less QLC, so sustained writes (like a RAID reshape) are slow.

## Layout convention

- `Media/` is shareable content. It is mirrored to the USB disk and never goes to the cloud.
- `other/` is private. Each service gets `other/<svc>/docker-compose.yml` plus `./config`, and the whole tree syncs to S3 weekly. Regenerable bulk (caches, extracted asset packs) is excluded.
- Image tags are pinned for anything I care about. Media libraries are mounted read-only into the apps that only need to read them.
- Cron jobs post a Matrix message when a backup fails, so silence means success.

## Services

| Group | What | Notes |
|---|---|---|
| Front door | Caddy | One `<name>.<my-lan-domain>` per web UI, with DNS overrides on my pfSense router. Plain http on the LAN, internal CA for the few that need https. |
| Media | Plex, Kavita (manga and comics), Kiwix (offline Wikipedia) | Plex on its own port, the others behind Caddy |
| Media automation | Sonarr, Radarr, Prowlarr, SABnzbd, FlareSolverr | Standard *arr stack |
| Chat | Synapse (Matrix), LiveKit, lk-jwt, coturn | Self-hosted chat plus voice and video calls |
| Home | Home Assistant | Wired into my voice assistant |
| AI | Hermes agent (two instances), LiteLLM proxy, Speaches (speech to text and text to speech), wyoming_openai | The agent runs in a container and talks to me over Matrix |
| Search | SearXNG, Valkey (Redis fork) | Used by the agent as its web search |
| Monitoring | Prometheus, node-exporter | |
| Files | Samba | |
| Tabletop and games | 5etools mirror, a rules reference mirror, a home-library tracker, Full Pod mirror (Postgres) | Small nginx or Python containers |
| Hobby projects | barnmap, tcg-mint (proxy card printing), monster-forge viewer, asset-server and asset-cooker, an RSS-to-Matrix bot | Mostly static sites or tiny services |

## Things I learned

- **Name every web UI.** `radarr.<domain>` beats `srv:7878`. One Caddy block and one DNS override per service is cheap.
- **Docker logs are UTC, the host is local time.** I lost an hour of debugging to a rotated log that covered the wrong window.
- **Mobile clients need real TLS.** Caddy's internal CA works on desktops, but phones reject it until you install the root cert. Anything needing a secure context (PWAs, call webviews) fails silently otherwise.
- **`aws s3 sync` exits 2 when it skips anything.** Dangling symlinks and sockets trigger it even with `--exclude`. My wrapper treats exit 2 as success only when every warning is "file does not exist" or a socket.
- **A USB backup disk that drops off after a power cut needs help.** `nofail` in fstab means it only mounts at boot, so the nightly script now checks for the disk, runs `e2fsck -p`, mounts it, and sends a notice.
- **Mirror with `rsync --delete` and no `--fuzzy` means a rename recopies everything.** If you reorganize the library, replay the same moves on the mirror right away.
- **Deleted files held open by a running process can be recovered** from `/proc/<pid>/fd/N`. Copy them before you restart anything.
- **Check free space on the backup disk, not just the array.** The array is bigger than the USB mirror, so extra array space is only safe for data you can re-download.

## What I'd do differently

- Add a second parity drive. RAID5 on QLC NVMe is optimistic.
- Put the backup on something that survives a power cut without manual remounting.
- Set DHCP reservations for every non-server machine so DNS overrides don't go stale.
