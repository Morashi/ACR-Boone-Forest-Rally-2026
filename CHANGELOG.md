# Changelog — 2026 Boone Forest Rally (Assetto Corsa Rally)

## `v1.3.0` — LiDAR Road-Bed & Culvert Elevation Pass, Complete WRC Wide-to-Tight & Dual-Voice Pacenotes, and Authentic ARA Stage Setups (2026-12-29)

### Highlights

1. **LiDAR Inner Road-Bed Elevation Tracking, Culvert V-Notch Bridging & Huber Crossfall Calibration Across All 6 Stages (`12` Drives):**
   - Upgraded road profile extraction (`process/centreline.py`) with inner `±2.0 m` planar carriageway tracking (`_road_bed_profile`), two-pass symmetric and asymmetric bare-earth hydro-breached culvert/ravine V-notch bridging (`_bridge_profile` + rim-walking `_apply_structures` with `2.8 m` Gaussian abutment fillets), localized DEM boulder/canopy despiking (`_despike_profile` protecting `±26 m` around surveyed jumps and `jump_measure` crests), and Huber-weighted inner carriageway crossfall (`MAX_CROSSFALL = 6.5%`, `cf_p95` `3.9%–6.5%`).
   - Verified **`0` off-bench stretches** and **`0` culvert V-kinks (`> 0.80 m`)** across all 6 stages while preserving natural Kentucky mountain climbs, cambers, and jump launches.

2. **Upgraded WRC Co-Driver Pacenotes (Sweeper Coverage, Wide-Into-Tight Linking & `100%` `DT_EN0` + `DT_EN1` Dual-Voice Parity):**
   - Expanded medium-bend and fast-sweeper detection (`WRC_GENTLE_RADIUS = 520 m` with counter-steer micro-wiggle suppression, leaving **`0` silent `> 240 m` curvy stretches**), refined multi-apex compound corner splitting (`_split_compound_run`), and generalized wide-into-tight forward linking (`<= 28 m` inter-corner gap into any strictly tighter `<= Grade 4` corner) so faster setup bends never mask tighter corners in a sequence.
   - Normalized every compiled Stage IR and UE 5.6 `DT_Pacenote*` DataTable across both vanilla English co-driver voice banks (`DT_EN0` and `DT_EN1`), eliminating `100%` of `DT_EN1`-missing tokens (`Dist130`, `Dist170`, `AtJunction -> Junction`, `OverCrest -> Crest`, `OverJump -> Jump`, `OverBump / Bump -> OverBumps / Bumps`, `WaterSplash -> ThroughWater`) so zero co-driver calls drop out silently under either voice.
   - Verified **`0` pacenote geometry mismatches** and **`0` fallback-placed corners** across **`672` compiled corner calls** (`1,129` rows across all `12` Forward & Reverse drives, `<= 6` spoken tokens per utterance).

3. **Authentic ARA Stage Setups, Branded Crowd Barriers, Safety Snow-Fencing & Animated Spectators:**
   - Added `12` `race_timer` (`SM_RaceTimer`) digital start-line countdown clocks (`1` Forward + `1` Reverse per stage angled directly toward staged crews), `12` Stop-control `marshal_desk` + `fire_extinguisher` stations under `canopy_tent`s, track-parallel `sponsor_banner`s & `portable_light` tripod/tower floodlights at Start controls and Spectator Points, branded/reflective `crowd_barrier` covers (`subaru`, `acr`, `toyota`, `yellow`, `red`), orange `safety_net` spectator mesh fencing across all forest stages, and 2-slot `AnimLOD0` animated crowd props (`flag`, `flagpole`, `chair`, `umbrella`).
   - Verified `0` `dropped_on_road_total`, `0` `checks.failures`, and `0` pacenote mismatches across all `12` drives, both standalone against vanilla ACR (`92% Gravel / 8% Tarmac`) and co-mounted alongside **2026 Southern Ohio Forest Rally `v1.3.0`** and **Poland - Gmina Mragowo**.

---

## `v1.2.0` — White Ash CSX Railroad Tunnel, Square Left & Straight-On Creek, Detailed Civic Buildings & NLCD Land Cover (2026-12-29)

### Highlights

1. **`SS8 / SS10 White Ash` Tight CSX Railroad Tunnel, Square Left & Straight-On Creek to Kentucky River:**
   - Snapped the Belle Point Road approach (`s = 5.17–5.26 km`, `~335 m` before finish) from the off-road TIGER curve directly onto `7.5 cm` KyFromAbove Phase 3 orthoimagery & `2 ft` (`0.61 m`) bare-earth LiDAR so the stage passes straight through the tight single-lane stone underpass tunnel (`length_m = 22.5`, `width_m = 3.8`, `clearance_height_m = 3.45`, `style = "stone"`) beneath the `+9.1 m` **CSX `EK Subdivision` (former L&N) railroad embankment**.
   - Modeled the **3D overhead CSX railroad track** (`railroad_azimuth_deg = 29.2`, `railroad_span_m = 130.0`: stone ballast bed, `191` timber crossties, twin `1.435 m` standard-gauge steel rails, plus continuous over-arch stone spandrel overburden, full-height portal headwalls, and lateral V-trench embankment abutments with `0.00 m` vertical air gap beneath the ballast), the crisp **Square Left** T-junction onto Belle Point Road, the taped-off southbound farm-track crossroad, **Contrary Creek** carrying straight on ESE (`115°`) from the tunnel exit, and the **Kentucky River** (`[[route.waters]]`, `221` water tiles).
   - Authored non-overspeaking Forward (`Caution`, `Narrows`, `ThroughTunnel` -> `Into`, `Square Left`, `DontCut`) and Reverse (`Caution`, `Square Right`, `DontCut`, `ThroughTunnel`) WRC pacenotes, Forward & Reverse `junction_arrow`s, and a safe elevated 2-photographer media pocket framing cars exiting the tunnel into the Square Left.

2. **Zero Concrete-Block Buildings, S-Tree Tower Farm Pond & Public-Domain NLCD 2021 Land Cover Across All 6 Stages (`12` Drives):**
   - Enabled `building_style = "detailed"` (`< 10,000`-triangle 3D house filtering + `SweVar` temperate wooden/brick structures + American red-brick / buff-limestone / wood-clapboard `facades_civic.dds` procedural facades), eliminating `100%` of plain `acrmg_building` boxes and `100%` of `shape_proxy_instances` concrete blocks across all 6 stages.
   - Enabled `[native_ground] land_cover = true` powered by U.S. public-domain **USGS / MRLC NLCD 2021** across all 6 stages, and added the hydro-flattened roadside farm pond (`[[route.waters]]`, `z = 405.35 m`) near the finish of `SS3 / SS6 S-Tree Tower`.
   - Verified `0` `dropped_on_road_total`, `0` `shape_proxy_instances`, `0` `checks.failures`, and `0` pacenote mismatches across all `12` drives, both standalone against vanilla ACR and co-mounted alongside **2026 Southern Ohio Forest Rally `v1.2.0`** and **Poland - Gmina Mragowo**.

---

## `v1.1.0` — Photo-Matched Surface Realism, Official Spectator Guide Areas (`Spec Points A–D`), Campgrounds & Animated Course Media (2026-12-28)

### Highlights

1. **Photo-Matched Kentucky Road Looks & `[native_ground]` Terrain Palettes Across All 6 Stages (`12` Drives):**
   - Replaced default Welsh wet-slate gravel and Sisteron asphalt with stage-specific road materials matched against official 2026 Boone Forest Rally photography, onboard footage, and `15 cm` KyFromAbove orthoimagery:
     - **`SS1 / SS4 Mill Creek` (`5.00 km` Gravel):** `look = "dirt_stony"` (`MI_road_gravel_dirt_stony`) with lush Appalachian hollow grass, forest soil, lichen rock outcrops, and pebble verges (`lush / soil / lichen / pebbles`).
     - **`SS2 / SS5 Turkey Foot` (`10.44 km` Gravel):** `look = "elatia"` (`MI_ElatiaGravel1`) dry buff crushed Kentucky limestone along FR 345 & FR 3044 with warm sandstone/limestone and pebble verges (`green / soil / warm / pebbles`).
     - **`SS3 / SS6 S-Tree Tower` (`11.07 km` Gravel):** `look = "elatia"` (`MI_ElatiaGravel1`) dry ridgetop crushed limestone (`green / soil / warm / pebbles`).
     - **`SS7 / SS9 Hale Ridge` (`12.39 km` Mixed `70% Gravel / 30% Tarmac`):** Multi-surface Lee County progression combining `alsace` (`MI_AlsaceAsphalt1`) rural county blacktop, `elatia` (`MI_ElatiaGravel1`) sunlit ridge limestone, `dirt_stony` (`MI_road_gravel_dirt_stony`) shaded Brushy Mountain hollow gravel, and `greece` (`MI_ElatiaAsphalt2`) grit-edged Todds Road county chip-seal across Coperas Cave Branch & Sturgeon Creek concrete bridges.
     - **`SS8 / SS10 White Ash` (`5.40 km` Gravel):** `look = "dirt_stony"` (`MI_road_gravel_dirt_stony`) shaded mountain-hollow gravel (`lush / soil / lichen / pebbles`).
     - **`SS11 Appalachian Overland` (`0.97 km` Gravel Super Special):** `look = "dirt"` (`MI_road_gravel_dirt`) warm tan graded earth-and-gravel overland track set in mowed green pasture (`green / light / warm / pebbles`).
   - Updated `DT_TracksLocations` `SurfaceTypesData` menu metadata to the exact distance-weighted **`92% Gravel / 8% Tarmac`** rally surface split, and aligned every stage's sky actor to the official rally date (**`2026-07-25`**, `UTC-4`, Kentucky coordinates `37.38°N–37.57°N`, `-84.07°W–-83.75°W`).

2. **Official 2026 Spectator Guide Viewing Zones (`Spec Points A–D`) & Campground Context:**
   - Mapped every official **2026 Boone Forest Rally Spectator Guide** (`BFR26SpectatorGuide_v7`) viewing zone and stage enclosure with grouped spectator clusters (`group = 1..7`), matching safety `tape`, steel `crowd_barrier` lines, overland SUVs/`motorhome`s, and native ACR `camping_tent` (`SM_CampingTentA`/`B`) + `picnic_chair` (`SM_PicnicChairA1`/`A2`) camp furniture:
     - **Spec Point A (`SS2 / SS5 Turkey Foot`):** War Fork Concrete Bridge viewing banks + Elsam Fork Low-Water Creek Ford (`WaterSplash`) & Turkey Foot Campground tents, folding chairs, and RVs (`110` spectators, `7` tents, `21` chairs, `7` barriers, `18` parked vehicles).
     - **Spec Point B (`SS3 / SS6 S-Tree Tower`):** S-Tree Tower Rd & Whetstone Hill Rd viewing hill with single-side emergency-lane roadside spectator parking + S-Tree Campground recreation area start (`112` spectators, `6` tents, `19` chairs, `6` barriers, `19` parked vehicles).
     - **Spec Point C (`SS7 / SS9 Hale Ridge`):** Northern Hale Ridge Rd / Todds Rd / Cressmont Rd tarmac-to-gravel 90° junction above Sturgeon Creek + Short Cut Rd & Coperas Cave Branch bridge viewing lawn (`114` spectators, `3` tents, `19` chairs, `7` barriers, `18` parked vehicles).
     - **Spec Point D (`SS11 Appalachian Overland`):** Five hillside pasture & pond spectator bowls + Trophy Finale overland camping hub at `2843 Little Sturgeon Creek Rd` (`112` spectators, `13` tents, `20` chairs, `5` barriers, `17` overland vehicles/RVs).

3. **Animated Trackside Photographers, `jump_measure` Crest Boards, Broadcast Media Vans & 100% Emergency Parity:**
   - Placed `39` dedicated `1–3` person trackside media pockets (`81` active DSLR `DA_CameraAnimations` + `SM_CameraA1_Generated` photographers and `DA_PhoneAnimations` + `SM_Cellphone_Generated` videographers, each verified for `>= 1.50 m` unobstructed tree sightlines) across the Elsam Fork low-water creek ford (`WaterSplash`), all 4 concrete creek bridges (War Fork, Big Buck Lick, Coperas Cave Branch, and Sturgeon Creek), stone culverts, jump landings, and hairpins.
   - Paired media access zones with `26` composite `BC_MediaVan` broadcast vans (`SM_VanCargo` + `MI_MediaVan01..03` + roof satellite dish `SM_MediaVanAntennas` at `+2.582 m`).
   - Added downhill-verified per-drive `10 m / 20 m / 30 m` `jump_measure` boards at signature jump crests on `SS2/SS5`, `SS3/SS6`, `SS7/SS9`, and `SS11` in **both** Forward and Reverse drives.
   - Enforced `100%` Forward and Reverse FIA/ARA stage control & emergency vehicle parity (`start`, `time_control`, `zone_end`, `finish_warning`, `finish`, `stop_3..1`, `stop`, `canopy_tent`, `ambulance`, `medical_point`, `intervention_car`) across all `12` drives.

4. **Verification Summary (`v1.1.0`):**
   - `0` `dropped_on_road_total` across shared objects, per-drive objects, and decor on all `6` stages / `12` drives.
   - `0` `checks.failures` across all `6` UE 5.6 stage build reports.
   - `0` pacenote geometry mismatches across all `12` drives (`652` corners, max chain `<= 6` spoken tokens).
   - Verified standalone against pure vanilla Assetto Corsa Rally (`0` foreign stage rows) and co-mounted live alongside **2026 Southern Ohio Forest Rally** and **Poland - Gmina Mragowo** (`zz_acrmg_registry_2_P`).

---

## `v1.0.0` — Initial Complete 6-Stage / 12-Drive Release (2026-12-28)

- Initial release of all 6 stages (`12` Forward & Reverse drives, `45.27 km` one-way / `90.54 km` total) built from `2 ft` KyFromAbove QL1 LiDAR DEM & classified COPC point clouds, `15 cm` orthoimagery, `4` 3D concrete creek bridges, `11` stone/concrete culverts, the Elsam Fork low-water creek ford (`WaterSplash`), `70` rural Kentucky fence runs, WRC-cadence co-driver pacenotes, and official **THE BOONE Forest Rally** menu branding & car door plates.
