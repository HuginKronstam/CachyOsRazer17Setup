---
name: feedback-starsector-csv-no-bom
description: Never rewrite Starsector CSV/JSON mod files with utf-8-sig or whole-file re-encoding - a BOM caused a FATAL launch crash
metadata:
  node_type: memory
  type: feedback
  originSessionId: 8042eb9a-f9d6-4ffa-8936-add83d808df5
  modified: 2026-09-24T16:34:38.392Z
---

When editing Starsector data files (CSV/JSON), use the Edit tool or byte-preserving writes; do not rewrite the whole file through Python with `encoding="utf-8-sig"`.

**Why:** a scripted edit of RAOT's market_conditions.csv added a UTF-8 BOM (EF BB BF), so the header key read as BOM+`name` and the game died at launch with `FATAL: JSONObject["name"] not found`. Files also use CRLF line endings - preserve them (`newline=""`/binary mode). Verify with `xxd file | head -1` afterwards.
**How to apply:** any bulk CSV edit for Starsector mods; validate with Python csv (no BOM, consistent field counts) before asking the user to relaunch.
