---
name: project-homeserver-jotunheim
description: "Home server \"Jotunheim\" (Debian 13, i7-7700K, GTX 1080 Ti) for on-demand game servers + overnight AI; access details, WoL setup, plan phases and status."
metadata:
  node_type: memory
  type: project
  originSessionId: 68f32b3b-ba3f-49a7-a840-84a7d8cfbfa8
  modified: 2026-10-01T20:27:40.989Z
---

Home server **Jotunheim** at **192.168.1.20** (static, set 2026-10-03 in /etc/network/interfaces; old DHCP config backed up as interfaces.dhcp-backup; the router has no DHCP reservation and hands out .135–.252) (Debian 13.7 trixie, headless, no DE). MSI Z270-A PRO, i7-7700K, 4×8 GB DDR4 (running 2133 — XMP not active yet, optional fix), GTX 1080 Ti 11 GB (Pascal → needs NVIDIA 580 driver branch, last to support it), Realtek RTL8111 NIC enp3s0, MAC 30:9c:23:24:9c:32. Root on LVM (Jotunheim-vg), 215 GB, unencrypted (encryption would break unattended WoL boots).

Access: `ssh -i ~/.ssh/homeserver_claude -o IdentitiesOnly=yes hugin@192.168.1.20` (passphrase-less key made for Claude; user's id_ed25519 has a passphrase and no agent is available to Claude). hugin has NOPASSWD sudo via /etc/sudoers.d/hugin-nopasswd. The laptop (Valhalla, 192.168.1.156 on Wi-Fi) already runs Tailscale.

WoL: works (verified 2026-10-01; ~55 s from packet to ping). The systemd unit `wol-enp3s0.service` runs `ethtool -s enp3s0 wol g` at boot. BIOS: ErP off, Resume by PCI-E on, AC loss = off. Sending from the laptop over Wi-Fi to the 192.168.1.255 broadcast works.

Goal/plan: Pi 5 (always on; still waiting on a network cable) runs a Discord bot that sends WoL, starts a game container (Palworld native; Enshrouded via Wine image) and reports back. On the server, an idle watchdog stops empty games and powers off. Overnight AI jobs are woken by Pi cron. Tailscale on all three machines for remote access. Debian + Docker Compose chosen over Proxmox. Phases: 1 hardware/WoL ✅ → 2 Docker, NVIDIA, Tailscale, Cockpit, SSH hardening → 3 Palworld → 4 Discord bot + watchdog → 5 AI → 6 Enshrouded/backups.

Hardware notes: PSU fan was loud; the user deep-cleaned it (2026-10-01), now near-silent with slight clicking — the user plans to replace the bearing. Case fans: only header 3 is controllable from Linux (nct6775); headers 1–2 ignore PWM/DC. Second SSD (Samsung 840 250 GB, by-id ata-Samsung_SSD_840_Series_S14GNEBCB04230K) wiped and formatted ext4 label "data", mounted at /srv/data via fstab UUID with nofail, owned by hugin; it had an old leftover Debian install, and its stale UEFI entry was removed. 137 historic CRC errors (check cable). sda/sdb letters swap between boots — always use by-id/UUID. A larger HDD exists but is not connected (no spare SATA cable). Both SSDs SMART healthy (2026-10-01).

Docker 29.8 + Compose v5.6 installed from the official repo (2026-10-03); hugin is in the docker group.

Palworld (2026-10-03): compose project /srv/data/games/palworld (thijsvanloef/palworld-server-docker, restart "no", started on demand). Secrets are in .env (chmod 600: SERVER_PASSWORD, ADMIN_PASSWORD). UDP 8211 and 27015 are published; the REST API is bound to 127.0.0.1:8212 (basic auth admin:$ADMIN_PASSWORD); /v1/api/metrics currentplayernum is the input for the idle watchdog. Idle use is about 1.2 GB RAM, 59 server FPS. Server game version v1.0.5.

Valhalla migration (2026-10-03): the co-op world 254BE36C4431B4D7EC099B9136485536 (day 108, 2 bases) now runs on the server (DedicatedServerName set). The host character was re-linked 0000…0001 → 6BC163E4000000000000000000000000 (Steam 76561197970327793) with NFZ-441 fix_host_save.py --guild-fix (installed in /srv/data/tools/palworld-migrate with a venv; PalworldSaveTools + pyooz). WorldOption.sav removed (kept in /srv/data/staging); its non-default settings were moved to .env, except AUTO_RESET_GUILD_NO_ONLINE_PLAYERS, deliberately set false (it was true in co-op). Backups: laptop ~/Backups/palworld-valhalla-2026-10-03-2155.tgz, /srv/data/staging/{254BE…,valhalla-after-fix}.

Open: CGNAT check — public IP 80.208.67.77; router WAN IP only obtainable via ISP support (was closed over the weekend of 2026-10-03; normal weekday hours); traceroute inconclusive. Router (192.168.1.254, "Administrative Console", mini_httpd) has no DHCP reservation, but has a port-forwarding page.

**Source of truth since 2026-10-16: the repo /home/hugin/jotunheim (GitHub HuginKronstam/jotunheim).** Commit server changes there. This note is a pointer and summary only.

Related: [[shell-fish-not-bash]]

**Stale as of 2026-10-16:** Palworld retired and deleted; NVIDIA 550 (not 580) installed; RAM actually runs XMP 3200; ISP assigning a fixed public IP (CGNAT moot). See ~/jotunheim CLAUDE.md/README.
