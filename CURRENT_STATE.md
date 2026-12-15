# Current state

Last updated: 2026-09-29

Quick snapshot of what is running, what is stable, and any known issues.
Update this after significant changes.

## Overall status

**Yellow** — Proxmox cluster and core services are reachable. The pve1 front-door stack is live: AdGuard Home, Nginx Proxy Manager, and Homepage are active. The arr stack runs on the docker-arr VM, Jellyfin runs on CK10, and Uptime Kuma runs on pve1 CT119. Configured HTTP proxy routes work, but HTTPS is not working. Paperless is not deployed, Uptime Kuma does not yet have an NPM proxy host, and several stateful services still lack reproducible deployment or restore documentation.

## What is running

| Service | Status | Host | Notes |
| ------- | ------ | ---- | ----- |
| Sonarr | Running | docker-arr VM (`10.27.27.47`) | Docker Compose; see `arr/docker-compose.yml` |
| Radarr | Running | docker-arr VM (`10.27.27.47`) | Docker Compose; see `arr/docker-compose.yml` |
| Prowlarr | Running | docker-arr VM (`10.27.27.47`) | Docker Compose; see `arr/docker-compose.yml` |
| qBittorrent | Running | docker-arr VM (`10.27.27.47`) | VPN via Gluetun (ProtonVPN kill switch) |
| Seerr | Running | docker-arr VM (`10.27.27.47`) | Replaces Overseerr; media request UI |
| FlareSolverr | Running | docker-arr VM (`10.27.27.47`) | Cloudflare bypass for Prowlarr |
| Audiobookshelf | Running | pve2 CT211 (`10.27.27.121:13378`) | Native community-script LXC; `audiobooks.chaseworkslab.com` verified 2026-09-29 |
| Jellyfin | Running | Ace Magician CK10 (`10.27.27.33`) | Not yet Dockerized; hardware transcoding unverified |
| Calibre-Web | Running | pve3 CT101 (`10.27.27.151:8083`) | E-book library; `ebooks.chaseworkslab.com/login` verified 2026-09-29 |
| Uptime Kuma | Running | pve1 CT119 (`10.27.27.119`) | Direct endpoint works; friendly name currently reaches the NPM default site |
| Paperless-ngx | Not deployed | — | Future service; its reserved friendly name currently reaches the NPM default site |
| pve1 | Clustered | `10.27.27.101` | Joined to cluster; no HA |
| pve2 | Clustered | `10.27.27.102` | Joined to cluster; no HA |
| pve3 | Clustered | `10.27.27.103` | Joined to cluster; no HA |
| AdGuard Home | Running | pve1 CT110 (`10.27.27.110`) | DNS rewrites active; individual entries per service → `10.27.27.111`; router DHCP DNS updated |
| Nginx Proxy Manager | Running | pve1 CT111 (`10.27.27.111`) | Ten enabled proxy hosts verified from the live database; internal HTTPS needs repair |
| Homepage | Running | pve1 CT112 (`10.27.27.112`) | Config files in `lxc/pve1/homepage/config/`; full service layout built incl. widgets, Proxmox API token auth, UniFi widget, Glances service widgets, Uptime Kuma widget, and Calibre-Web |
| OpenClaw VM | Stopped | pve1 VM100 | Guest exists but was powered off during the 2026-09-29 audit |
| Ollama | Not deployed | — | Planned: Proxmox LXC or VM |
| Open WebUI | Not deployed | — | Planned: same host as Ollama |
| n8n | Not deployed | — | Planned: pve3 LXC |

## Known issues

- **Retired Pi-hole**: AdGuard Home replaced the old Pi-hole. Its former `.193` address is now leased to a Tuya smart-home device, so `.193` must not be used as a Pi-hole recovery address.
- **Deployment definitions incomplete**: several stateful services lack a current, sanitized deployment definition or restore procedure in git.
- **Jellyfin**: not Dockerized, media path to Pegasus DAS not confirmed, Intel Quick Sync hardware transcoding not verified.
- **Flat network**: all devices on `10.27.27.0/24` — no VLANs.
- **DNS behavior**: DHCP advertises both AdGuard Home (`10.27.27.110`) and `1.1.1.1`. Clients may bypass filtering and internal DNS when they choose the public resolver; replace `1.1.1.1` only after a second internal resolver is available.
- **Address-management overlap**: the DHCP pool is `10.27.27.150-254`, while Calibre-Web uses `.151`. Confirm a UniFi fixed-IP reservation for every infrastructure address inside this pool or move the dynamic pool above the infrastructure range.
- **Network containment**: all 42 online clients, including numerous smart-home devices, servers, and personal devices, share the Default network with Allow All posture.
- **UniFi security**: UPnP is off and there are no port forwards, but intrusion prevention is off and its detection engine has an update available.
- **NPM HTTPS incomplete**: the tested service names route over HTTP, but HTTPS failed for names resolving internally to NPM.
- **Homepage LXC**: running on CT112 (`10.27.27.112`); repository configs are deployed to `/opt/homepage/config/`.
- **HTTPS is not working on internal proxy names**: HTTP proxy routes responded on 2026-09-25, but HTTPS connections to the names resolving to NPM failed. Configure certificates/SSL hosts or document HTTP-only intent.
- **Paperless is not deployed**: the hostname resolves to NPM but only shows the default site. Treat it as a future service.
- **Uptime friendly name is incomplete**: `uptime.chaseworkslab.com` resolves to NPM, but there is no live proxy-host record; use `http://10.27.27.119:3001` for now.
- **Stale NPM entry**: `mini-pc.chaseworkslab.com` forwards HTTP to CK10 port 22, while internal DNS does not point that name at NPM. Disable or correct this entry.
- **LLM stack**: not yet deployed — architecture planned, repo scaffolded.
- **Metrics stack removed from repo**: The unused metrics configs, dashboards, exporter templates, and Arr metrics sidecars have been removed because they are no longer in use.
- **Homepage services.yaml**: the commented Planned section still has a placeholder for n8n; update it when n8n is deployed.

## Last stable configuration

Arr stack (Sonarr, Radarr, Prowlarr, qBittorrent, Seerr, FlareSolverr) running on pve2 VM210 via Docker Compose with Gluetun VPN. Storage on BigPeggy NFS. Uptime Kuma runs on pve1 CT119. Audiobookshelf runs on pve2 CT211 at `10.27.27.121:13378`; Calibre-Web runs on pve3 CT101 at `10.27.27.151:8083`; Paperless is not deployed. Jellyfin runs bare on Ace Magician CK10. AdGuard Home on pve1 CT110 is the active DNS resolver. NPM on pve1 CT111 is the active HTTP reverse proxy. Homepage runs on pve1 CT112. pve1 is the Tailscale subnet router with split DNS for `chaseworkslab.com`.

## Recent changes

- 2026-09-29: Completed a read-only LAN and UniFi audit. Confirmed 42 online clients, five healthy UniFi devices, no port forwards, UPnP disabled, and good Wi-Fi channel separation. Recorded the flat-network risk, AdGuard bypass through DHCP fallback DNS, infrastructure/DHCP pool overlap, disabled intrusion prevention, and the reuse of former Pi-hole address `.193` by a Tuya device.
- 2026-09-29: Re-audited all three Proxmox nodes, guest network definitions, direct service endpoints, NPM's live proxy database, HTTP/HTTPS behavior, and the legacy Pi-hole address. Corrected NPM to pve1 CT111, Calibre-Web to pve3 CT101, Paperless to not deployed, Uptime's friendly name to not configured, and Pi-hole to offline/legacy.
- 2026-09-29: Restored Audiobookshelf on pve2 CT211 (`10.27.27.121:13378`). The service failed after an update because `/home/audiobookshelf/.cache` did not exist; created the cache path with `audiobookshelf` ownership, restarted the service, confirmed the BigPeggy NFS mount, and verified `audiobooks.chaseworkslab.com/audiobookshelf/login`.
- 2026-09-26: Simplified the private IP Address Sheet by removing the obsolete legacy lookup-key column. `HiddenData` now uses columns A-C for IP, service, and password, with the automatic lookup key in column D; all 30 visible password formulas were verified and the helper sheet remains hidden.
- 2026-09-25: Made the private IP Address Sheet's password system self-expanding: visible formulas now search full helper columns, `HiddenData` generates IP-plus-service keys automatically, and the hidden sheet contains its own maintenance instructions.
- 2026-09-25: Confirmed Calibre-Web running at `10.27.27.151:8083` with friendly login `ebooks.chaseworkslab.com/login`; added it to the live Google Sheet, sanitized inventories, emergency references, Homepage link, and Obsidian.
- 2026-12-14: Committed the qBittorrent `depends_on` change (wait for Gluetun `service_healthy`), already deployed on docker-arr. Health check after an unattended Docker 29.10.2 upgrade restarted the stack: all 7 containers up, web UIs responding, Gluetun healthy, and qBittorrent egressing via ProtonVPN.
- 2026-09-25: Updated the private IP Address Google Sheet so `HiddenData` identifies each credential by IP address and service name. Visible password formulas now match both fields, allowing services on the same IP to keep separate passwords while remaining masked by default.
- 2026-09-25: Documented the private Cook Home IP Address Google Sheet as the editable day-to-day and emergency address reference. The repository and Obsidian remain credential-free; Git remains authoritative for sanitized infrastructure configuration and inventory.
- 2026-09-25: Added `EMERGENCY_REFERENCE.md`, a printable/offline sheet with direct IPs, service ports, storage dependencies, diagnosis hints, and recovery order; mirrored it into the Obsidian homelab hub.
- 2026-09-25: Made documentation synchronization part of the standard workflow: update repository docs, mirror necessary reference changes into the CWL Obsidian vault, then commit and push the Git changes.
- 2026-09-25: Audited repository configuration and documented live endpoints. Confirmed Homepage is pve1 CT112 (`10.27.27.112`), verified the three Proxmox nodes, pve1 front-door services, arr VM, Glances, Uptime Kuma CT119, and Jellyfin; recorded prioritized remediation in `HOMELAB_PUNCH_LIST.md`.
- 2026-09-25: Reconciled current-state documentation around `inventory/README.md`; corrected arr, Audiobookshelf, Uptime Kuma, NPM, and Proxmox overview records and marked Paperless as unknown rather than retaining an unverified address.
- 2026-05-04: Purged unused metrics stack materials from the repo. Removed the config tree, Arr metrics sidecars, metrics-only `.env.example` placeholders, and stale service inventory entries.
- 2026-05-04: Cleaned Homepage monitoring config. `services.yaml` now has Glances service widgets for pve1/pve2/pve3 info, CPU, memory, process, and temperature metrics plus an Uptime Kuma widget (now pointing to pve1 CT119); `widgets.yaml` and `bookmarks.yaml` were returned to their non-monitoring baseline.
- 2026-04-21: Homepage config files built and committed to `lxc/pve1/homepage/config/` — services.yaml (Infrastructure, Media, Arr Stack, Downloads sections with live widgets), settings.yaml, widgets.yaml (greeting, search, datetime, resources), bookmarks.yaml. Proxmox widgets use API token auth. UniFi widget enabled with site name.
- 2026-04-15: Arr stack migrated to docker-arr Proxmox VM (Docker Compose + Gluetun VPN). Seerr replaces Overseerr. FlareSolverr added. Compose file committed to `arr/docker-compose.yml`.
- 2026-04-13: AdGuard Home (CT110) and NPM (CT111) deployed on pve1 and active. Jellyfin proxy entry live at `jellyfin.chaseworkslab.com`. pve1 configured as Tailscale subnet router with split DNS. Router DHCP DNS updated from Pi-hole (`10.27.27.193`) to AdGuard Home (`10.27.27.110`). NPM's guest ID was verified and corrected in docs on 2026-09-29.
- 2026-04-10: Replaced custom create-lxc.sh scripts with per-service READMEs referencing community helper scripts; removed shared Docker LXC approach; AdGuard Home (CT110), NPM (CT111), Homepage (CT112) each get their own LXC
- 2026-04-10: Proxmox cluster formed — pve1/pve2/pve3 joined; no HA; NFS storage (LittlePeggy + BigPeggy) mounted on all nodes
- 2026-03-30: Consolidated 10 standalone repos into monorepo; homelab-context merged into root docs
