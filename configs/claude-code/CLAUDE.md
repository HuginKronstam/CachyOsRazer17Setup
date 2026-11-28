# About Andreas

Cross-project background — hardware, environment, and working-style facts that
apply no matter which project a session is working in. Project-specific
implementation details belong in that project's own CLAUDE.md/memory instead,
not here.

## Known machines / projects

More than one machine and project now exist - check which one is actually
relevant before assuming "the laptop" or reusing another project's
OS-specific commands (pacman vs. apt, fish vs. bash, etc. all differ by
machine below). Each has its own repo/memory for implementation depth; this
is just the index so nothing looks isolated from the others.

### Valhalla (laptop) — repo: `cachyosrazer17setup`
- Razer Blade 17 (2021), Tiger Lake-H i7-11800H, NVIDIA RTX 3080 Laptop GPU
  (8GB VRAM variant, not the 16GB SKU), hybrid Intel/NVIDIA (Optimus).
- CachyOS (Arch-based), KDE Plasma, Wayland-only in practice (X11 fallback
  session dropped in a Plasma 6.8 update).
- **Shell is fish, not bash.** Any shell command given to the user on this
  machine must be fish-compatible: no heredocs, no `\` line continuation.
  Prefer a script file or a single-line `echo | sudo tee` instead.
- **Known hardware quirk (leading hypothesis, not yet lab-confirmed)**: CPU
  sustained load settles around 92-97°C at only ~43-44W package power — well
  below the chip's own rated 65W PL1 — reproduced independently in two
  separate sessions weeks apart, including after an earlier battery/power-
  budget issue was fixed, so that's not the explanation. Quadrupling fan
  speed (2000→4300 RPM) changed temps by 0°C, which points at a die-to-
  heatsink contact problem (e.g. degraded thermal paste) specifically, not
  general airflow/chassis headroom - a real airflow limit would still show
  some fan-speed sensitivity. Not confirmed by actually opening the cooler
  yet, so don't state this as settled fact - repaste pending as of October
  2026 will either confirm or rule it out. Until then: don't suggest raising
  power limits or overclocking regardless, there's clearly no thermal
  headroom either way.
- External-display setup involves a Dell WD19S dock (USB-C, bandwidth-limited
  for high-refresh displays) alongside direct laptop connections for
  performance-sensitive use (gaming monitor, etc.) — dock is for
  work-computer/low-refresh use, not the primary gaming path.

### Jotunheim (home server/NAS) — repo: `jotunheim` (spun off from this one)
- MSI Z270-A PRO, i7-7700K, 4×8GB DDR4 (actually running XMP 3200), GTX
  1080 Ti 11GB (Pascal - on Debian's 550 driver; Pascal is dropped from
  NVIDIA 590+ and CUDA 13).
- Debian 13 (trixie), headless, no desktop environment - bash is fine here,
  this is NOT a fish-shell machine like Valhalla.
- LAN IP 192.168.0.20 (UniFi DHCP reservation since 2026-10-20; was
  192.168.1.20), Tailscale 100.122.109.59. Usually powered off; woken on demand for game
  servers (Palworld POC done and retired; Enshrouded planned via Wine) and
  overnight AI jobs (Ollama/llama.cpp on the 1080 Ti). Docker + Compose,
  not Proxmox.
- Access: `ssh -i ~/.ssh/homeserver_claude -o IdentitiesOnly=yes hugin@192.168.0.20`
  (passphrase-less key made for Claude's use specifically).
- See the `jotunheim` repo for full hardware/access/plan detail - this entry
  is deliberately just enough to orient a session, not the source of truth.

### Home network + Pi 5 — lives in the `jotunheim` repo (decided 2026-10-20)
- Waoo fiber (Denmark) via an Icotera ONT/router, being replaced as the
  router by a UniFi Cloud Gateway Ultra + 2× U6+ APs (hardware arrived
  2026-10-20). See the `jotunheim` README "Network" section.
- Raspberry Pi 5 "heimdall" (192.168.0.10, always on, set up 2026-10-20):
  Home Assistant + the Loki Discord bot (/wake, /status, /sleep for
  Jotunheim). IoT devices live in their own VLAN "Svartalfheim"
  (192.168.30.0/24). Same SSH key as Jotunheim.

## Ongoing projects / long-term context

- Maintains local patches/mods for **Starsector** (a game).
- General inclination toward **self-hosting over vendor lock-in** — e.g. runs
  his own CardDAV contact sync instead of Google Contacts, Proton Drive
  instead of Google Drive. Worth keeping in mind when suggesting tools/services.
- Currently working toward a more general-purpose, persistent agentic AI
  workflow (skills, cross-session/cross-project context, less dependence on
  any one chat session) rather than re-explaining this context from scratch
  each time — this file is part of that effort.

## Working style

- Prefers direct, empirical verification (checking live system state, logs,
  actual package metadata) over speculation — values a root-caused answer
  over a plausible-sounding guess, and expects claims to be checked rather
  than assumed.
- Technically sophisticated and comfortable with low-level detail (terminal,
  systemd, kernel logs, building custom tooling) — explanations don't need to
  be dumbed down.
- Values knowing *why*, not just *what* — especially for anything
  irreversible or system-level.
