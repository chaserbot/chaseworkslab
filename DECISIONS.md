# Decisions

Architectural decision log. Add an entry whenever a meaningful infrastructure
or configuration decision is made. Entries are most recent first.

Format:

    ## YYYY-MM-DD: Short title
    **Decision:** What was decided.
    **Why:** Rationale, alternatives considered.
    **Rollback:** How to undo if needed.

---

## 2026-12-14: Start qBittorrent only after Gluetun is healthy

**Decision:** In `arr/docker-compose.yml`, qBittorrent's `depends_on` for `gluetun` uses `condition: service_healthy` instead of a plain list entry. The same change is already deployed in `/opt/arr-stack/docker-compose.yml` on docker-arr.

**Why:** A plain `depends_on` only waits for the Gluetun container to start, not for the VPN tunnel to come up. qBittorrent shares Gluetun's network namespace, so waiting for Gluetun's health check makes the startup order explicit. This matters after a reboot or a Docker engine restart, such as the unattended Docker upgrade on 2026-12-15 UTC. Gluetun's firewall remains the actual kill switch. On 2026-12-14 qBittorrent's egress IP was confirmed as the ProtonVPN exit, not the home WAN.

**Rollback:** In `arr/docker-compose.yml` on docker-arr and in the repo, change the qBittorrent `depends_on` back to `- gluetun`, then run `cd /opt/arr-stack && docker compose up -d qbittorrent`.

---

## 2026-09-29: Use the UniFi inventory as the current network authority

**Decision:** Treat the UniFi UX7 client and policy inventory as authoritative for current LAN membership. The old Pi-hole address `.193` is retired and is now used by a Tuya smart-home client. Prioritize consistent internal DNS, protected infrastructure addresses, and gradual IoT segmentation; do not make disruptive VLAN changes during the audit.

**Why:** A read-only UniFi review confirmed 42 online clients on one Allow All network, DHCP range `10.27.27.150-254`, DHCP DNS servers `10.27.27.110` and `1.1.1.1`, zero port forwards, UPnP off, intrusion prevention off, and five healthy UniFi devices. The public DNS fallback can bypass AdGuard and internal names, and Calibre-Web `.151` sits inside the dynamic pool unless explicitly reserved.

**Rollback:** This entry documents observed state and priorities only. Revert the documentation commit if a later UniFi export disproves a finding. No router, firewall, DHCP, Wi-Fi, or client settings were changed.

---

## 2026-09-29: Reconcile live guest identities and reserved service names

**Decision:** Use pve1 CT111 for Nginx Proxy Manager, pve3 CT101 for Calibre-Web, pve1 CT119 for Uptime Kuma, pve2 CT211 for Audiobookshelf, and pve2 VM210 for docker-arr. Treat Paperless as not deployed, the legacy Pi-hole at `.193` as offline, and `uptime.chaseworkslab.com` as reserved but not yet configured in NPM.

**Why:** A read-only audit of all three Proxmox nodes, guest network settings, NPM's live database, DNS answers, and direct endpoints exposed several documentation errors. In particular, NPM's IP ending in `.111` had been confused with CT101; its actual guest ID is CT111. Calibre-Web is the CT101 guest, on pve3.

**Rollback:** Revert this documentation commit only if a later live audit proves a mapping incorrect. This audit did not change guests, DNS, proxy hosts, or application services.

---

## 2026-09-29: Record Audiobookshelf on pve2 CT211

**Decision:** Treat pve2 CT211 at `10.27.27.121:13378` as the canonical Audiobookshelf placement. Keep `audiobooks.chaseworkslab.com` routed through NPM and record the community-script service's required writable cache path at `/home/audiobookshelf/.cache`.

**Why:** The live CT configuration confirms CT211 and `.121`. Audiobookshelf failed after an update because its service account could not create the missing cache directory; creating it with the correct ownership restored the service without touching library data.

**Rollback:** If the cache change causes a problem, stop `audiobookshelf`, remove only `/home/audiobookshelf/.cache`, and restore the prior state. Reverting the documentation does not move the live service. Do not remove `/usr/share/audiobookshelf` or `/mnt/audiobooks`.

---

## 2026-09-26: Remove the legacy password lookup-key column

**Decision:** Remove the unused static lookup-key column from the private Cook Home IP Address Google Sheet. Keep only IP address, service name, password, and the automatically generated lookup key in `HiddenData` columns A-D. Visible password formulas use column D and continue matching both IP address and service name.

**Why:** The static key duplicated the automatic key and made the password helper harder to understand and maintain.

**Rollback:** Restore the deleted column from Google Sheets version history, or insert a new column D and copy the prior static keys back. If restoring manually, ensure the visible password formulas point to whichever column contains the active lookup key.

---

## 2026-09-25: Record Calibre-Web as an active service

**Decision:** Treat Calibre-Web as active on pve3 CT101 at `10.27.27.151:8083` with the friendly login `ebooks.chaseworkslab.com/login`, and include it in the live address Sheet, Homepage, inventory, DNS/proxy reference, emergency documentation, and Obsidian catalog.

**Why:** The Homepage configuration already contained the backend, but planning and inventory documents still described Calibre-Web as undeployed. Chase confirmed the service and friendly login are working.

**Rollback:** Remove the Calibre-Web inventory and Sheet records, restore the Homepage link to the direct backend if appropriate, and mark the deployment step incomplete again. No service process is changed by the documentation update.

---

## 2026-09-25: Use a private Google Sheet for the editable address reference

**Decision:** Keep the private Cook Home IP Address Google Sheet as the editable day-to-day and emergency address reference, including its masked password-display helper. Identify each hidden credential by both IP address and service name so applications sharing an IP can use different credentials. Use full-column password lookups and an automatically generated IP-plus-service key so new rows do not require lookup-range maintenance. Keep maintenance instructions inside `HiddenData`. Link to the Sheet from the sanitized Git and Obsidian documentation, but do not copy credential values into either location.

**Why:** The Sheet is convenient to update and can reveal passwords temporarily when needed, while the repository and Obsidian vault stay safe to browse, sync, and commit without storing secrets.

**Rollback:** Remove the Google Sheet links from the repository and Obsidian notes. The existing sanitized inventory and emergency reference remain usable.

---

## 2026-09-25: Maintain a printable emergency reference

**Decision:** Keep `EMERGENCY_REFERENCE.md` as a concise offline-ready list of direct IPs, critical ports, storage dependencies, recovery order, and documentation locations. Mirror it into the Obsidian homelab hub.

**Why:** DNS, the reverse proxy, Tailscale, or internet access may be unavailable during an outage. A short direct-IP reference reduces guesswork and prevents rushed destructive actions.

**Rollback:** Remove the emergency-reference files and their links. No live infrastructure depends on them.

---

## 2026-09-25: Keep Git and Obsidian documentation synchronized

**Decision:** After meaningful homelab changes, update the relevant documentation in this repository, mirror the necessary human-reference information into the CWL Obsidian vault, and commit and push the Git changes to GitHub on the active feature branch.

**Why:** Chase relies on the documentation when returning to the lab after time away. Keeping the operational repository and the easier-to-browse Obsidian reference aligned prevents forgotten IPs, stale service locations, and unfinished local-only documentation.

**Rollback:** Revert this workflow decision and remove the matching preference from `memory/user_profile.md` and the Obsidian agent context. Existing documentation remains usable.

---

## 2026-09-25: Make inventory/README.md the current address source of truth

**Decision:** Use `inventory/README.md` as the canonical quick reference for current host, service, IP, port, and URL mappings. Treat `DECISIONS.md` as historical context and mark unknown live values explicitly rather than carrying forward an unverified address.

**Why:** The same placements were duplicated across several guides and drifted after migrations. A prominent canonical table makes routine lookup safer and keeps historical architecture notes from being mistaken for present state.

**Rollback:** Remove the quick-reference section and restore the previous per-file tables from git. This is documentation-only and does not affect live services.

---

## 2026-09-25: Treat CT112 as the canonical Homepage identity

**Decision:** Standardize all repository documentation on Homepage running as pve1 CT112 at `10.27.27.112:3000`. Preserve references to `10.27.27.102` where they correctly identify the pve2 host.

**Why:** CT IDs and host IP suffixes are different namespaces. A blanket `102` replacement would corrupt valid pve2 documentation; an explicit canonical identity makes future reviews safer.

**Rollback:** Revert this documentation-only change. No live services or configuration were modified.

---

## 2026-05-04: Keep Homepage monitoring as service widgets

**Decision:** Add Homepage monitoring cards in `services.yaml` only: Glances service widgets for pve1/pve2/pve3 info, CPU, memory, process, and temperature metrics, plus the Uptime Kuma service widget pointed at MM1 (`10.27.27.22:3001`) with the status-page slug read from `HOMEPAGE_VAR_UPTIMEKUMA_SLUG`.

**Why:** Homepage's Glances and Uptime Kuma docs model these as service widgets. Keeping them in `services.yaml` avoids duplicate bookmark entries and avoids mixing host/service monitoring into global page widgets.

**Rollback:** Comment out or remove the `Monitoring` group in `lxc/pve1/homepage/config/services.yaml`, then redeploy the previous config to `/opt/homepage/config/` on CT112.

---

## 2026-05-04: Purge unused metrics stack materials

**Decision:** Remove the unused metrics stack materials from this repo, including its config tree, Arr metrics sidecars, metrics-only `.env.example` placeholders, stale DNS entries, and service inventory rows.

**Why:** That metrics stack is no longer being used for this homelab, so keeping its configs and planned exporter references creates stale deployment guidance.

**Rollback:** Restore the removed config tree and related doc entries from git history, then re-add any desired exporter sidecars and port inventory rows intentionally.

---

## 2026-04-21: Homepage config files authored locally and committed to repo

**Decision:** Built the full Homepage configuration (services.yaml, settings.yaml, widgets.yaml, bookmarks.yaml) locally in this repo under `lxc/pve1/homepage/config/` rather than editing directly on the LXC.

**Why:** Keeps config in version control. Deploy = copy files to LXC. Consistent with the established pattern of authoring configs here and pushing intentionally to hosts. Proxmox widget uses API token auth (not root password). UniFi widget enabled with site name specified.

**Rollback:** Files are in git. If the LXC config diverges, diff against this repo and re-copy.

---

## 2026-04-15: Arr stack migrated to docker-arr Proxmox VM with Gluetun VPN

**Decision:** Moved the entire arr stack (Sonarr, Radarr, Prowlarr, qBittorrent) off Mac Mini #1 to a dedicated Proxmox VM (`docker-arr`) running Docker Compose. Added Gluetun (ProtonVPN OpenVPN) as a VPN gateway for qBittorrent using `network_mode: service:gluetun` (kill switch). Replaced Overseerr with Seerr. Added FlareSolverr for Prowlarr Cloudflare bypasses. Storage via BigPeggy NFS at `/mnt/bigpeggy`.

**Why:** Mac Mini #1 should stay focused on NAS/DAS/NFS duties. Running the arr stack on a Proxmox VM gives it a proper Linux environment, isolates it from macOS, and makes the whole stack portable. The Gluetun kill switch ensures qBittorrent traffic never leaks if the VPN drops. Seerr replaces Overseerr as a more actively maintained fork. FlareSolverr was needed for indexers behind Cloudflare.

**Rollback:** The arr stack can be brought back up on MM1 with any Docker-capable host. Copy `arr/docker-compose.yml`, point `APPDATA` and volume mounts at the correct paths, create `.env` from `.env.example`, and run `docker compose up -d`.

---

## 2026-04-13: pve1 as Tailscale subnet router with split DNS for chaseworkslab.com

**Decision:** pve1 (`10.27.27.101`) is configured as a Tailscale subnet router advertising `10.27.27.0/24`. Split DNS is configured on the tailnet so that `chaseworkslab.com` resolves via AdGuard Home while on the tailnet — making all `*.chaseworkslab.com` service names work seamlessly whether on LAN or remote.

**Why:** The subnet router removes the need to install Tailscale on every host. Split DNS means the same `service.chaseworkslab.com` URLs work at home (via AdGuard Home) and remotely (via tailnet), with no manual switching or VPN reconfiguration.

**Rollback:** Disable the subnet router on pve1 in the Tailscale admin console. Remote access reverts to direct Tailscale IPs only.

---

## 2026-04-13: Individual AdGuard DNS rewrites per service (not wildcard)

**Decision:** Each service gets its own DNS rewrite entry in AdGuard Home (e.g. `jellyfin.chaseworkslab.com → 10.27.27.111`) rather than a single wildcard `*.chaseworkslab.com → 10.27.27.111`. The Proxmox node hostnames (`pve1/2/3.chaseworkslab.com`) continue to resolve directly to their node IPs, bypassing NPM.

**Why:** Individual entries are more intentional — each one is a deliberate decision to expose that service. A wildcard would silently route any unregistered subdomain to NPM (which would 404), making it harder to notice missing entries. It also keeps the Proxmox HTTPS UIs working cleanly without NPM SSL passthrough complexity.

**Rollback:** A wildcard entry can be substituted at any time in AdGuard Home Settings → Filters → DNS rewrites. No other config changes needed.

---

## 2026-04-10: Use community helper scripts instead of custom create-lxc.sh scripts

**Decision:** Replaced all custom `create-lxc.sh` scripts for pve1 services with per-service READMEs that reference the [Proxmox VE community helper scripts](https://github.com/community-scripts/ProxmoxVE). The READMEs document the values to enter at the interactive prompts (CT ID, IP, gateway) and any post-deploy steps.

**Why:** Custom scripts had to hardcode a Debian template version string that goes stale as upstream moves on. The community scripts always pull a current, valid template, handle the full install interactively, and are maintained by the community — so there is nothing to break on our end. The only advantage of a custom script (pre-set IP) is trivially replaced by a README that says "enter this IP when prompted."

**Rollback:** N/A — READMEs are just documentation. If a custom script is ever needed for automation, it can be reintroduced.

---

## 2026-04-10: Separate LXCs for NPM and Homepage instead of shared Docker host

**Decision:** Nginx Proxy Manager and Homepage each get their own dedicated LXC (CT111 at `10.27.27.111` and CT112 at `10.27.27.112` respectively), both native installs via community scripts. Dropped the earlier plan to run both inside a shared Docker host LXC. The NPM container ID was corrected from an earlier documentation error on 2026-09-29.

**Why:** The community scripts for both services are native (not Docker-based), so the Docker host LXC was unnecessary overhead. Separate LXCs are simpler to reason about, easier to update independently, and avoid the "just add Docker to an LXC" complexity for services that don't need it.

**Rollback:** Either service can be moved to a Docker Compose stack inside a Docker LXC later if needed. No data is at risk.

---

## 2026-04-10: Chose NPM over Traefik as the reverse proxy

**Decision:** Nginx Proxy Manager is the reverse proxy for `*.chaseworkslab.com`. Traefik was evaluated and rejected for this setup.

**Why:** Traefik's primary advantage is Docker label-based auto-discovery — it shines when all your services are containers on the same Docker host. In this setup, services run in separate LXCs with static IPs. That removes Traefik's main benefit entirely, leaving only its higher config complexity. NPM's GUI is the right tradeoff for a homelab where services are addressed by IP and port.

**Rollback:** Traefik can be reconsidered if the architecture shifts toward a single Docker Compose host running all services together.

---

## 2026-04-10: Proxmox cluster formed on pve1/pve2/pve3

**Decision:** Formed a 3-node Proxmox cluster (`chaseworkslab`) across pve1, pve2, and pve3. No HA configured. No production workloads running yet — cluster used for testing only at this stage.

**Why:** Cluster formation is T1 prerequisite for deploying LXCs, shared storage, and all downstream service work (T2–T5). HA deferred intentionally — hardware is modest 2014 Mac minis and the goal is practical resilience via backups, not enterprise HA complexity.

**Rollback:** Each node can be evicted from the cluster (`pvecm delnode <name>`) and operated standalone. No data loss risk at this stage since nothing production is running.

---

## 2026-04-10: Prefer local VS Code + GitHub over browser IDE inside the Docker VM

**Decision:** Scrapped the `code-server` direction for the Docker VM and standardized on local VS Code as the primary editing environment, GitHub as the source of truth, and GitHub Codespaces as an optional remote fallback.

**Why:** Running a browser IDE inside Docker inside a VM on Proxmox added unnecessary layers, permission friction, and operational clutter for this workflow. Local authoring plus Git-based deployment is simpler, easier to reason about, and better aligned with maintaining compose files, Ansible playbooks, scripts, and docs as durable infrastructure definitions.

**Rollback:** `code-server` or another remote editor can be reintroduced later if there is a concrete need for browser-based editing from multiple machines, but it should justify the added complexity.

## 2026-04-03: Role-based split for homelab hardware

**Decision:** Standardized the hardware roles as follows:

- MM1 stays a macOS storage/download bridge for Pegasus DAS, NFS/SMB exports, and qBittorrent
- CK10 stays a dedicated Jellyfin box
- the 3-node Proxmox Mac mini cluster becomes the main infrastructure/app platform
- the 2017 MacBook Pro is treated as a control surface/admin machine, not core infrastructure
- the two Intel NUCs are helper/sandbox/failover nodes, not primary production hosts
- the HP Envy Phoenix H9 becomes the future heavier experiment box once repaired

**Why:** This keeps each machine in a role that matches its strengths, avoids overloading the old Mac mini cluster with everything, and preserves the boxes that already do one job well.

**Rollback:** Individual services can be moved later if real-world load or maintenance pain proves the split wrong.

---

## 2026-04-03: Proxmox node role split by service behavior

**Decision:** Assigned the three Proxmox nodes distinct roles:

- **pve1** = front door / network core (DNS, reverse proxy, dashboard)
- **pve2** = media-support app node (arr stack, Overseerr, Audiobookshelf, Calibre-Web)
- **pve3** = ops / automation / documents (Uptime Kuma, Prometheus, Grafana, alerting, n8n, Paperless-ngx, Portainer)

**Why:** Critical infra should be separated from automation and app stacks. Related apps should stay together. The old dual-core Mac minis are better served by clear roles than by fake-perfect balancing.

**Rollback:** Services can be regrouped or moved later if one node becomes a hotspot or if grouped Docker/LXC patterns prove annoying in practice.

---

## 2026-04-03: Keep the Mac mini cluster focused on boring core infra; defer heavy AI workloads

**Decision:** The Mac mini Proxmox cluster is for lightweight/stable infrastructure, not serious local LLM inference or heavier experimental compute. Heavier AI/OCR/dev workloads should move to the HP Envy once repaired.

**Why:** The 2014 Mac minis are useful for DNS, reverse proxy, monitoring, automation, and support apps, but they are not good long-term hosts for local LLM ambitions or heavier OCR/coding workloads.

**Rollback:** Light experiments can still be tested on the cluster temporarily, but the default plan should keep them off the critical path.

---

## 2026-04-03: Use Nginx Proxy Manager as the first reverse proxy path

**Decision:** Use Nginx Proxy Manager as the initial reverse proxy solution instead of hand-built nginx/Caddy/Traefik complexity.

**Why:** It is the fastest practical path to human-readable service URLs, simple proxy management, and low-friction homelab operations.

**Rollback:** Proxy hosts can later be migrated to plain nginx, Caddy, or Traefik if the homelab grows beyond NPM’s comfort zone.

---

## 2026-04-03: Prefer backups and recovery over fake HA complexity

**Decision:** Treat this 3-node Mac mini Proxmox setup as a practical homelab cluster, not an enterprise HA environment. Prioritize backups, export/restore paths, and clean service separation over high-availability theater.

**Why:** The hardware is useful but modest. Overengineering HA on older dual-core minis would add complexity faster than it adds resilience.

**Rollback:** Real HA techniques can be layered in later if the hardware or operational needs justify it.

---

## 2026-03-30: Merge homelab-context into root docs; remove subfolder

**Decision:** Dissolved the `homelab-context/` subfolder and merged all per-tool context into
the root `.md` files (CURRENT_STATE.md, STACK.md, NEXT_STEPS.md, DECISIONS.md, AGENTS.md).

**Why:** Maintaining a separate context folder meant duplicating updates — any service change
required editing both the homelab-context file and the relevant root doc. Single source of truth
is easier to keep accurate.

**Rollback:** Content is preserved in git history under `homelab-context/`. To restore, `git checkout <hash> -- homelab-context/`.

---

## 2026-03-26: Docker Compose as standard deployment method

**Decision:** All homelab services use Docker Compose — no standalone `docker run` commands.
Each service stack gets its own directory with a `docker-compose.yml` and `.env.example`.
Secrets via gitignored `.env` files; app config directories gitignored.

**Why:** Makes services reproducible, portable, and version-controlled. Migration to a new host
means copying `docker-compose.yml`, updating volume paths, and running `docker compose up -d`.

**Rollback:** N/A — this is a convention. Individual services can be run without Compose if needed.

---

## 2026-03-26: Pi-hole on UTM VM (Mac Mini #1) as interim DNS

**Decision:** Pi-hole runs as a UTM virtual machine on Mac Mini #1 (`10.27.27.193`) as an
interim solution. Router pushes `10.27.27.193` as DNS to all DHCP clients.

**Why:** Fastest path to working ad blocking and local DNS. Proxmox cluster was not yet ready
for an LXC host.

**Rollback:** Update router DNS to `1.1.1.1` or another upstream resolver directly. Migration
to Proxmox LXC is planned (Track T2).

---

## 2026-03-26: Flat network on 10.27.27.0/24 with DHCP reservations

**Decision:** All homelab devices on a single flat `10.27.27.0/24` subnet with static IPs
managed via DHCP reservations on the UniFi UX7.

**Why:** Simple to manage for a home network at current scale. VLANs add complexity without
clear benefit until the number of devices and security requirements justify it.

**Rollback:** No rollback needed — VLAN segmentation can be layered on top later without
disrupting existing IP assignments.

---

## 2026-03-26: Proxmox cluster on 2014 Mac Mini A1347s

**Decision:** Three 2014 Mac Mini A1347s repurposed as Proxmox VE nodes (pve1/pve2/pve3 at
`10.27.27.31-33`). Post-install script handles Mac Mini-specific thermal management (mbpfan,
applesmc, coretemp) and auto-boot service.

**Why:** Available hardware. Intel Core i5/i7 with 16GB RAM is sufficient for LXC containers
and lightweight VMs. No dGPU — LLM inference will be CPU-only.

**Rollback:** Nodes are independent. If cluster formation fails, each node remains a standalone
Proxmox host. Re-imaging from scratch is always an option.

---

## 2026-03-30: Consolidate all chaseworkslab repos into a monorepo

**Decision:** Merged 10 standalone GitHub repos into a single monorepo
() using  to preserve full commit history
per subfolder.

**Why:** Maintaining separate repos meant cloning each one individually on
every new machine. A monorepo allows a single  to get everything,
makes cross-repo changes atomic, and simplifies context loading for AI tools.

**Repos merged:** chaseworkslab-dotfiles, chaseworkslab-llm, chaseworkslab-docker,
chaseworkslab-ansible, chaseworkslab-proxmox, chaseworkslab-arr,
chaseworkslab-monitoring, chaseworkslab-lxc, chaseworkslab-inventory, homelab-context.

**Rollback:** Each source repo is still intact on GitHub and was not deleted.
To revert to standalone workflow, simply clone the individual repos again.
The monorepo can be abandoned without any data loss.
