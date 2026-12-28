# Contributing to 2026 Boone Forest Rally (Assetto Corsa Rally)

Thank you for helping improve **2026 Boone Forest Rally**! Please review our [Code of Conduct](CODE_OF_CONDUCT.md) and the open-data / tool attribution rules in [CREDITS.md](CREDITS.md) before opening an issue or pull request.

---

## Reporting Stage, Pacenote, or Collision Bugs

When filing a bug report using the [Bug Report template](.github/ISSUE_TEMPLATE/bug_report.md), please include:

1. **Stage & Direction:** Which of the 6 tracks (`SS1/SS4 Mill Creek`, `SS2/SS5 Turkey Foot`, `SS3/SS6 S-Tree Tower`, `SS7/SS9 Hale Ridge`, `SS8/SS10 White Ash`, or `SS11 Appalachian Overland`) and whether **Forward** or **Reverse**.
2. **Location Along the Stage:** Approximate distance from the start line (`km` or `m`), sector (`1`, `2`, or `3`), or a nearby landmark (bridge, creek ford, hairpin, junction).
3. **What Happened vs. Expected:** E.g., late/overspeaking co-driver call, roadside fence/collider snag, track-limit reset, or lighting/texture artifact, ideally with a screenshot or short clip.
4. **Mod Setup:** Confirm all **3 release `.zip` parts** (`28` files total) are merged inside `...\Assetto Corsa Rally\acr\Content\Paks\~mods\Boone Forest Rally\` and note whether any other custom binary stage mods are installed (which require merging shared DataTables via a tool such as **ACR Stage Manager**).

---

## Suggesting Pacenote or Roadside Improvements

This recreation aims for **real-world geographic accuracy** across Daniel Boone National Forest:

- **Roadside structures & fences:** Bridges, creek culverts, low-water creek fords, and rural Kentucky fences (`wooden_fence`, `barbed_net`, wooden-post `barbed_wire`) should reflect real features visible in **KyFromAbove** 15 cm orthoimagery / 2 ft LiDAR or **OpenStreetMap**. Note that open Daniel Boone National Forest roads intentionally keep `guardrails = false` (no artificial highway W-beam guardrails).
- **WRC co-driver pacenotes:** Calls across all 12 Forward and Reverse drives target concise WRC cadence (`<= 6` spoken tokens per compiled utterance including trailing `DistNN` calls, `0` geometry mismatches, and early braking-zone trigger timing before tight corners).

---

## Working With the Project Source & Submitting Pull Requests

1. **Tracked Source Files Only:**
   - Commit only ACR Map Generator project definitions (`boone_forest_2026.acrmg`, `ss*/ss*.toml`, `ss*/ss*.route.geojson`), artwork (`logo.png`, `plate.png`, `tile.png`, `ss*/ss*.art.png`), and documentation.
   - Never commit derived local GIS caches or binary containers (`_cache/`, `.manifest.json`, `*/build/`, `*/stage_ir/`, or `.pak/.ucas/.utoc` files).
   - Never commit machine-specific local filesystem paths, credentials, or personal private data.
2. **Builder Extensions Note:**
   - As documented in [README.md](README.md#opening--rebuilding--from-project-source), `ss*/ss*.toml` uses strict Pydantic fields (`[[route.bridges]]`, `[[route.fords]]`, `[export.stage_ir]` `verge_m` / `corner_cut_m`) and `KyFromAbove` Kentucky COPC LiDAR / 2 ft DEM / 15 cm orthoimagery providers built on [ACR Map Generator](https://github.com/icq4ever/ACRMapGenerator) `0.13.0`.
3. **Licensing & Attribution Compliance:**
   - By submitting a contribution, you agree that your stage design / configuration changes are licensed under **[CC BY-SA 4.0](LICENSE)**.
   - Every contribution must preserve the required **ACR Map Generator** ([TERMS.md](https://github.com/icq4ever/ACRMapGenerator/blob/main/TERMS.md)), **KyFromAbove** (Commonwealth of Kentucky public domain), and **© OpenStreetMap contributors (ODbL 1.0)** credits in `README.md`, [CREDITS.md](CREDITS.md), and `ss*/CREDITS.md`.
