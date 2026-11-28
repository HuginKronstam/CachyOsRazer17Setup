---
name: dock-wd19s-drops-and-gpu-cap
description: "Dell WD19S dock drops (whole USB tree + display, ~1s) since battery removal, plus RTX 3080 capped at 40 W - likely power-budget problem; pending which power source feeds the laptop"
metadata:
  node_type: memory
  type: project
  originSessionId: 8042eb9a-f9d6-4ffa-8936-add83d808df5
  modified: 2026-09-24T18:26:01.043Z
---

Dock is a **Dell WD19S** (USB-C, RTL8153 NIC, DP alt-mode display via NVIDIA card1-DP-9). fwupd shows NO firmware updates available for it (checked 2026-09-24).

Findings 2026-09-24 (battery already removed): 4 clean full-tree disconnects at 20:14:55, 20:15:57, 20:19:30, 20:20:04, each re-enumerating ~1 s later, no xhci/hub/USB errors, each followed by a DRM hotplug on the NVIDIA card (display drops too) -> USB-C link/power-level reset, not a Linux USB driver fault. Zero such drops in the earlier journal boots (Sep 23 evening + Sep 24 09:06-17:34, battery installed). All 4 occurred right as GPU utilization peaked to the highest levels of the session (~1% of earlier 6 s windows reached that). Laptop CPU/GPU temps and power were unremarkable at those moments. Sample size is only 4 - suggestive, not proof.

Related: `nvidia-smi -q -d POWER` shows Current Power Limit **40 W** (Default 90 W, Max 130 W), SW Power Cap active in 89% of gameplay samples, ~1080 MHz at >=90% util (hw max 2100). CPU RAPL says PL1 65 W / PL2 160 W (MSR and MMIO agree) yet all-core stress plateaued at a flat ~44 W - looks like a platform power cap, so the earlier "purely thermal" reading was incomplete (fan test still says die-to-heatsink contact is poor; repaste still worthwhile; user did NOT open the CPU/GPU cooler during cleaning so paste is original).

**Leading theory (unverified):** laptop is powered via the dock's ~90 W USB-C PD rather than the Razer brick, or the firmware limits power because there is no battery; peaks reset the dock's PD link. **Open question for the user:** is the Razer brick plugged into the laptop's DC jack? If dock-only -> plug the brick in and re-check the GPU limit. If brick already in -> missing battery is the cause; a replacement battery is the real fix.
**How to apply:** verify with `nvidia-smi -q -d POWER | grep "Current Power Limit"` after any power-source change; the background logger CSV lives in the session scratchpad (game_perf_log.csv). See [[razer17-thermals-no-battery]].
