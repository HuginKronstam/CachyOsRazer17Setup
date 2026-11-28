---
name: razer17-thermals-no-battery
description: "Razer Blade 17 (i7-11800H + RTX 3080 Laptop) - battery physically removed, CPU is die-to-heatsink thermally limited; fan speed doesn't change temps"
metadata:
  node_type: memory
  type: project
  originSessionId: 8042eb9a-f9d6-4ffa-8936-add83d808df5
  modified: 2026-09-24T18:26:06.019Z
---

Laptop is a Razer Blade 17 (Tiger Lake-H i7-11800H + RTX 3080 Laptop, envycontrol mode `nvidia`). As of 2026-09-24 the user physically **removed the battery** (it was swollen) — runs AC-only, so any AC loss = instant power-off. Battery removal is not the cause of the heat.

Diagnosis (2026-09-24): an all-thread CPU stress hits 94-97 C within ~4 s at only ~44 W package power (~3.4 GHz), far below PL1 65 W / PL2 160 W. Forcing fans to 4300 RPM (vs 2000 Auto) changed nothing (idle -3 C, load identical), and die temp collapses to ~68 C within 1 s of load ending. That points to a poor die-to-heatsink interface (dried original paste - user did not open the CPU/GPU cooler when cleaning), NOT airflow/fans. Earlier claim "power-limit throttling" was wrong - retracted. UPDATE (later same day): the flat ~44 W plateau is more likely a platform power cap than pure thermals (RAPL PL1 is 65 W), and the GPU is capped at 40 W - see [[dock-wd19s-drops-and-gpu-cap]]; the power-budget question may matter more than repasting.

**Why:** explains inconsistent FPS after long Starsector sessions (kernel package_throttle_count reached 34k events in 7.5 h before the battery removal).
**How to apply:** don't recommend raising PL1/PL2 or overclocking - no thermal headroom. Best lever is repaste/reseat (ask what the user did during cleaning: heatsink off? paste? protective film?) or reducing heat load (JVM flags). CPU software policy is already maxed (EPP performance, turbo on, power-profile performance). Undervolt is probably locked on 11th gen. See [[razer-cli-and-telemetry-reference]] for how to measure.
