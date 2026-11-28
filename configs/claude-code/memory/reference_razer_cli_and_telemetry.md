---
name: razer-cli-and-telemetry-reference
description: How to read/set fan + power on this Razer laptop and measure CPU/GPU throttling without root
metadata:
  node_type: memory
  type: reference
  originSessionId: 8042eb9a-f9d6-4ffa-8936-add83d808df5
  modified: 2026-09-24T16:34:28.305Z
---

- `razer-cli read power ac` -> EC power profile (currently "Gaming"; shown by the com.github.encomjp.razercontrol plasmoid). `razer-cli read fan-rpm` -> live RPM. `razer-cli write fan ac <rpm>` sets manual fan (clamps ~4300 max); `razer-cli write fan ac 0` restores Auto - always restore after tests.
- "dGPU Runtime PM: auto (power saving)" in `razer-cli read gpu` is Linux PCI runtime PM, unrelated to the EC "Gaming" profile; in nvidia mode kwin_wayland holds the dGPU active so it never suspends - harmless, not a stutter cause.
- No root needed: package power from `/sys/class/powercap/intel-rapl:0/energy_uj` (udev rule from setup repo), throttle events from `/sys/devices/system/cpu/cpu0/thermal_throttle/package_throttle_count`, temps via `sensors`, GPU via `nvidia-smi --query-gpu=... clocks_event_reasons.active`. `sudo` needs a password in Claude's shell (no MSR/turbostat/RAPL writes).
- The therm_throt counters track PROCHOT/thermal status, not RAPL PL1/PL2 clamps.
