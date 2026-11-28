---
name: starsector-local-patches
description: Edits made by hand to Starsector game/mod files (install at ~/Downloads/starsector/starsector) that a mod or game update will revert - check these first when a mod update crashes
metadata:
  node_type: memory
  type: project
  originSessionId: 8042eb9a-f9d6-4ffa-8936-add83d808df5
  modified: 2026-09-24T16:34:34.760Z
---

Starsector lives at `/home/hugin/Downloads/starsector/starsector`, launched with `prime-run ./starsector.sh` (hybrid GPU; default GL renderer is the Intel iGPU), mods managed by TriOS (which disables old versions by renaming mod_info.json to .disabled). Launch script has heavy hand-tuned JVM flags (Shenandoah GC, Xmx now 10240m).

Local patches (all reverted by an update of the respective mod):
- Second-in-Command 2.0.0 `data/shaders/*.shader`: `texture(` -> `texture2D(` (was spamming shader-compile errors).
- vanilla `data/campaign/market_conditions.csv` + Random Assortment of Things `market_conditions.csv`: added `planet_search` tag (comma-separated with existing tags, quoted) so conditions show in Intel > Planet Search. Vanilla ones: habitable, cold, hot, no/thin atmosphere, mild_climate, low/high gravity, poor_light. AoTD-Vaults (Pluto Mining Station, Nidavelir Complex) NOT done - its CSV has no `tags` column; a patch-mod was offered but not requested.
- AoTD Theory of Toolbox 1.0.12 `data/config/settings.json`: re-added `"fighter_lpc":"graphics/icons/cargo/fighter_lpc.png"` under graphics.ui (1.0.12 dropped it, crashing the Warehouse UI). Will need re-adding if a later version still lacks it.
- Deleted duplicate Terraforming Made Easy old version folder.
