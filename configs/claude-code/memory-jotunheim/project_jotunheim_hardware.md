---
name: jotunheim-hardware-flags
description: "Jotunheim hardware specs as verified live 2026-10-16, plus the flagged oddities (WoL-after-power-loss, XMP on mixed kits, old BIOS, Pascal driver ceiling, data-disk CRC)."
metadata:
  node_type: memory
  type: project
  originSessionId: bc882d4b-e8f7-461b-b2dc-5315def662c0
  modified: 2026-10-16T18:55:11.627Z
---

Verified live 2026-10-16. Full table lives in the repo's CLAUDE.md ("System snapshot") — that is the source of truth; this is the recall summary.

i7-7700K / MSI Z270-A PRO (BIOS 7A71v13, 2017) / 4×8 GB Corsair LPX DDR4 at **XMP 3200, 1.35 V, two separate 2×8 kits** / GTX 1080 Ti on Debian **550.163.01** DKMS (headless, CUDA 12.4) / RTL8111H / OS on 850 EVO (SATA1), data on 840 (SATA3, `/srv/data`) / Debian 13.7, kernel 6.12.113, Secure Boot off (Setup Mode).

Flags:
- WoL failed after 13 days off (Andreas had to press the button) but worked right after a clean poweroff. Andreas confirmed the box had been moved (unplugged) in between → WoL very likely doesn't survive an AC power cut; press the button once after one. Andreas will mention when he has cut power fully, so don't diagnose a WoL failure without asking about that first.
- XMP 3200 on mixed kits, above the CPU's official 2400 → memtest86+ before trusting overnight AI jobs. (Older docs said 2133 / XMP off — wrong.)
- 580 isn't packaged for Debian 13; 550 is the Debian driver; Pascal is dropped from 590+ and CUDA 13 → CUDA 12.x ceiling.
- 840 data disk: 137 CRC errors, unchanged since 10-01 (historic, cable/link not media). Andreas wondered if his own wiring caused it — if the count rises, reseat that SATA cable first.
- `nct6775` wasn't autoloading (fans invisible to `sensors`); fixed via `/etc/modules-load.d/nct6775.conf`.
- SSH password auth still on.

**Why:** Andreas asked for a hardware memory note flagging anything odd, defective or deprecated.
**How to apply:** Re-check these before relying on them (live state wins); update CLAUDE.md first, then this note.

Related: [[project-homeserver-jotunheim]]
