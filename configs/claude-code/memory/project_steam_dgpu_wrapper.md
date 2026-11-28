---
name: steam-dgpu-wrapper
description: ~/.local/bin/steam wrapper forces Steam onto the NVIDIA GPU via switcherooctl; explains why Steam sometimes ran Vulkan shader processing on the Intel iGPU
metadata:
  node_type: memory
  type: project
  originSessionId: 8042eb9a-f9d6-4ffa-8936-add83d808df5
  modified: 2026-09-26T10:14:02.190Z
---

Symptom (2026-09-26): Steam "Processing Vulkan shaders" sometimes ran on the Intel iGPU. Cause: Steam's fossilize_replay is started with `--device-index 0`; in a plain environment Vulkan device 0 is the Intel UHD (loader order), and only launches carrying `VK_LOADER_DRIVERS_SELECT=*nvidia*` (injected by KDE via switcheroo-control for `PrefersNonDefaultGPU=true` in steam.desktop) see the RTX 3080 as device 0. The ~10 Steam-generated game shortcuts in `~/.local/share/applications/*.desktop` use `Exec=steam steam://rungameid/<id>` with no GPU hint, so launching a game while Steam was closed started Steam in a plain env. Steam's log `~/.local/share/Steam/logs/console-linux.txt` (GpuTopology response) showed only 3 such launches of ~128 (2026-08-10, 08-23, 08-26); two began with a steam:// URL.

Fix: created `~/.local/bin/steam` (first in session PATH) which runs `switcherooctl launch /usr/bin/steam "$@"` (falls back to plain launch if switcheroo is unavailable). Only affects launches via PATH `steam`; absolute `/usr/bin/steam` launches rely on KDE's PrefersNonDefaultGPU. Undo = delete the file.
**How to apply:** if Steam GPU selection regresses, check the GpuTopology entries in console-linux.txt (only NVIDIA listed = good) and that the wrapper is still first in PATH.
