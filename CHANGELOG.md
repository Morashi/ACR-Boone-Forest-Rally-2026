# Changelog — 2026 Boone Forest Rally (Assetto Corsa Rally)

## `v1.5.0` — Custom UE 5.6 Eastern Kentucky Broadleaf Trees, 4-Tier Appalachian Cliff & Steep-Slope Overhaul, and Photo-Matched Dry Concrete White Ash Tunnel (2027-01-02)

### Highlights

1. **Custom Cooked UE 5.6 Eastern Kentucky Broadleaf Trees & Lush Closed Canopy (`19` Custom Species — `108` `SM_Ky*` / `636` `MI_Ky*` / `648` `T_Ky*` Stage-Scoped Packages Across All 6 Containers):**
   - Built a binary UE 5.6 foliage cooker (`builder/tools/acr-ref/KentuckyFoliage.cs` + `Dds.cs` BC3/BC4/8-mode-BC7 codec) that materializes **`18` custom `UStaticMesh`, `106` SpeedTree/Impostor/Billboard `UMaterialInstanceConstant`, and `108` densified `PF_DXT5`/`PF_DXT1`/`PF_BC4` `UTexture2D` packages per stage** (`1,392` custom foliage packages total) for `19` Appalachian hardwood & understory species (`SM_KyWhiteOak01/02`, `SM_KyChestnutOak03`, `SM_KySugarMaple01/02/03/06`, `SM_KyTulipPoplar01/02`, `SM_KyShagbarkHickory02/06/13`, `SM_KyHickorySapling04`, `SM_KySycamore01/02`, `SM_KyDogwood01/04/06`, `SM_KySpicebush02`).
   - Organically expands leaf & creeper coverage **`~2.2–2.8x`** via multi-lobe Euclidean distance-transform leaflet clusters, color-grades foliage diffuse, subsurface transmission, LOD2 3D impostors, and LOD3 billboard atlases to humid July Eastern Kentucky chlorophyll greens, and replaces pale white birch/Mediterranean olive bark with dark furrowed Appalachian hickory and oak bark.
   - Paired with the new `[scenery] palette = "kentucky"` closed-canopy biome (`626,516` trees at `89%–93.1%` broadleaf share, `4.2 m` eye-level mid-story saplings, `142,459` broadleaf woodland shrubs & `SM_Hedge01/02/07/08` eliminating `100%` of desert `Boxthorn`, and `2,130,419` dense grass clumps out to `cover_band_m = 45.0 m`).

2. **4-Tier Appalachian Cliff-Face & Steep-Slope Overhaul (`40,315` 3D Cliff/Ledge Pieces + `40°` 3D Box-Projected Normal-Mapped Rock Relief):**
   - Eliminated smeared top-down planar terrain projection on steep faces (`blend_steepest_deg = 40`, `dirt_slope_deg = 32–35°`, `rock_slope_deg = 43–46°` with UE 5.6 `_L` ORM + `_N` BC5 normal-mapped relief), and added `masks["steep"]` in `process/scenery.py` so steep (`>= 26°`) LiDAR cut-banks retain dense woodland ground cover beyond `4.0 m` out to `45 m`.
   - Upgraded `rockface_ledges = true` (`rockface_min_slope_deg = 33–38°`) from single-row boulders to a **4-tier 3D mountain cut-bank system (`2.25–10.30 m` lateral, `40,315` instances across `SS1` `1,740`, `SS2` `9,819`, `SS3` `579`, `SS7` `16,023`, and `SS8` `12,154`)** combining stratified sandstone/limestone outcrops, flush slope-tilted strata slabs (`SM_GreLouRockOutcrops1/2`), mossy cushions & stumps (`SM_MossyMoundsTkwwacofa`, `SM_MossyStumpTi3mdirda`), exposed hanging root mats (`SM_GreRootsClusterA/B/C/E`), cascading `6.9 m` vine curtains (`SM_Ivy_01/03/04`), and non-Nanite shelf/rim shrubs & herbs (`SM_Hedge07`, `SM_Willow_03a/04a`, `SM_WildGrass02`, `SM_Starwort_01`, `SM_Sorrel_01`) with `cKDTree` connecting-road clearance.

3. **Photo-Matched Dry Concrete `SS8 / SS10 White Ash` CSX Box Tunnel Overhaul:**
   - Removed the interior `M_Water` mirror surface from the tunnel bore (`through_water = false`, matching the dry/damp gravel tunnel roadbed in trackside reference photography while preserving the `8` off-road Belle Point Road poured-concrete `low_water_slab` tiles & `3` `slab_pool` Contrary Creek water tiles).
   - Removed floating `acr_strip` wallpaper panels (`graffiti = false`), eliminated protruding highway-guardrail steel (`acrmg_rail_girder_steel`) and cobble-masonry (`acrmg_tunnel_overburden_rock`) blocks over the portals, de-overlapped plinth/soffit/cornice/pier joints to prevent coplanar z-fighting, upgraded `objects:concrete` to normal-mapped + ORM-relieved UE 5.6 damp mossy concrete (`T_DampMoldyConcreteUgfldhalw_B/_L/_N` at `2.4 m` `BoxTangents` repeat), and framed the wooded embankment with lush green hedges, Sugar Maples, willows, and vines.
   - Verified **`0` `checks.failures`**, **`0` `dropped_on_road_total`**, **`0` `not_solid_not_drawn`**, and **`0` pacenote mismatches** across **`810` compiled WRC corner calls** (`1,174` rows across all `12` Forward & Reverse drives), both standalone against vanilla ACR and co-mounted alongside **2026 Southern Ohio Forest Rally** and **Poland - Gmina Mragowo**.

---

## `v1.4.2` — Full Forest-Sweeper & S-Bend Counter-Corner Rescue, Immediate Tight-Transition Linking & Vanilla HUD/Structure Hygiene (2027-01-01)

### Highlights

1. **Restored `+36` Additional Sweeping Forest Arcs & S-Bend Counter-Corners (`810` Compiled Corner Calls Across `1,174` Rows, `+140` Over `v1.4.0`):**
   - **3-Way Relief-Sweeper Valley Splitting (`_split_compound_run`):** When two tighter `R <= 118 m` outer bends flank an `80–130 m`, `16°–19°` (`R = 215–280 m`) intermediate sweeper (`SS2/SS5` `3780–3906 m` / `6547–6673 m` and `SS7/SS9` `7198–7315 m` / `5087–5204 m`), multi-apex valley splitting now splits 3-way instead of bisecting the sweeper into `< 10°` halves discarded into `Dist80..Dist100` straights.
   - **Long Sweeping Forest-Arc Rescue (`find_corners`):** Rescues `11.5°–20.1°` (`R = 240–380 m` peak) forest sweepers across straighter middle shelves (`R > 1,050 m` or `< 2.2°` `R > 520 m` ripples) across `SS1/SS4`, `SS2/SS5`, `SS3/SS6`, `SS7/SS9`, and `SS8/SS10` so `120–300 m` curved stretches are called as `Grade 6` / `Flat` bends rather than `Dist150..Dist300` straights.
   - **Exact `10 m`-Chord `CenterSpline` S-Bend Counter-Corner Preservation:** Preserves `< 26 m` counter-direction `Grade 5` S-bend corners (`SS3` `10548 m` `Left5 DontCut` & `SS3` Reverse `499 m` `Right5 DontCut`) using an exact `10 m`-gate `R_16 < 250 m`, `>= 8.1°` check aligned 1:1 with `Pacenotes.cs` `CheckRows`.

2. **Immediate Post-Tighten Linking, Authentic Vanilla ACR Detail HUD Rows & Strict `OverBridge` Structure Hygiene:**
   - **Immediate `<= 16 m` Very-Tight Linking (`SS8 / SS10 White Ash`):** Compacts redundant `Caution` when `HeavyBrake` + `Tighten1/2` are present and links immediate `4.0 m` transitions out of tightening corners (`HeavyBrake Left4 Tighten2 -> Into Right2` Forward and `HeavyBrake Left3 Tighten1 -> Into Right2` Reverse) within `<= 6` spoken tokens.
   - **Vanilla ACR Detail-Badge Hygiene & `SS8` CSX Tunnel `Caution` Restoration:** Removed artificial spoken `GoStraight` / `GoLeft` / `GoRight` filler from standalone non-junction notes (matching vanilla ACR `DA_PacenoteUIConfig` `EmptyTexture` + `DetailHighTex` / `DetailLowTex` rendering across all 58 stock tables) and restored `Caution ThroughTunnel -> Into LeftSquare DontCut` (`16 m` span, `<= 6` spoken tokens incl. trailing `Dist50`) on `SS8` White Ash's CSX concrete box underpass.
   - **Strict `kind == "bridge"` `OverBridge` Filtering:** Restricted `OverBridge` emission strictly to real 3D `kind = "bridge"` structures (`2` bridges on `SS2/SS5` and `2` bridges on `SS7/SS9`), eliminating the phantom 3rd `OverBridge` call on smoothed bare-earth DEM notches (`SS7/SS9` `12.32 km` Forward / `68 m` Reverse).
   - Verified **`0` pacenote geometry mismatches**, **`0` phrases exceeding `6` spoken tokens**, **`100%` `DT_EN0` + `DT_EN1` dual-voice audio coverage** (`65` spoken tokens, `0` missing), **`0` `checks.failures`**, and **`0` `dropped_on_road_total`** across all `6` stages / `12` Forward & Reverse drives.

---

## `v1.4.1` — Complete WRC Co-Driver Pacenote Coverage & 100% HUD `MainTex` Card Fix Across All 12 Drives (2026-12-30)

### Highlights

1. **Restored `+104` Omitted & Multi-Apex Merged Corner Calls Across All 6 Stages (`12` Forward & Reverse Drives, `670` -> `774` Corner Calls / `1,181` Rows):**
   - **Compound Lead-In & Lead-Out Corner Preservation (`_split_compound_run`):** Eliminated silent discarding of real `>= 10.5°` (`R <= 330 m`) Grade 5 / Grade 6 entry and exit bends attached to tighter Grade 1–4 / Hairpin corners so long setup and exit sweeps (such as `SS2` `2170–2330 m` & `6310–6418 m` and `SS8` `130–210 m` & `5178–5264 m` Reverse) are called distinctly instead of turning into `Dist80..Dist200` straight calls, while preserving continuous progressive `TightenN` (`R: 105 -> 20 m`) and `Long Opens` (`R: 25 -> 90 m`) evolutions.
   - **Dual-Scale (`8.0 m` & `3.5 m` Sigma) Multi-Apex Relief Splitting:** Added `3.5 m`-sigma tight-curvature valley detection (`rt_m >= 102 m`, `rt_m / rt_hi >= 1.30`) and near-straight-only (`R > 360 m`, `<= 4°`) valley trimming so 2- and 3-apex forest corners separated by `20–40 m` straighter reliefs (across `SS1/SS4`, `SS2/SS5`, `SS3/SS6`, and `SS7/SS9`) split into individual corner calls without hiding tighter second or third apexes or deleting intermediate sweepers.
   - **Pre-Braking Setup Bends, Post-Hairpin Corners & Distinct Grade 5 S-Bends (`find_corners` & `join_kinks`):** Tightened micro-wiggle and hairpin-skirt filters so real `9°–15°` `Grade 4 / 5 / 6` pre-braking setup bends (`SS8/SS10` before `Right 3` and `RightHP`), post-hairpin corners (`SS11` Forward & Reverse `R = 79 m` bends), and `10°–13°` `R = 95–155 m` `Grade 5` S-bends (`SS3/SS6` and `SS8/SS10`) are called individually rather than dropped or collapsed into generic `KinksStarting` tokens.

2. **`100%` Primary HUD `MainTex` Icon Coverage & `16 m` Standalone Note Spans (`0` Blank HUD Cards):**
   - Audited `/Game/Data/Pacenote/Config/DT_PacenoteTokens_EA` (`63` primary `MainTex` tokens) and paired standalone non-corner hazard/vertical rows (`Dip`, `BigDip`, `OverBridge`, `ThroughTunnel`, `Narrows`, `KeepLeft`, `KeepRight`) with `GoStraight` / `GoLeft` / `GoRight` primary directional HUD icons, widened auto standalone WRC note spans to `16 m`, and deduplicated automatic `ThroughTunnel` / `OverBridge` notes within `55 m` of manual structure edits.
   - Verified **`0` pacenote geometry mismatches**, **`0` rows without a `MainTex` HUD icon**, **`0` phrases exceeding `6` spoken tokens**, **`100%` `DT_EN0` + `DT_EN1` dual-voice audio coverage**, **`0` `checks.failures`**, and **`0` `dropped_on_road_total`** across all `6` stages / `12` Forward & Reverse drives (`774` compiled corner calls across `1,181` rows).

---

## `v1.4.0` — Photo-Matched CSX Concrete Box Tunnel & Creek Slab, USFS S-Tree Fire Watchtower & Landmarks, 3D Rock Ledges, Connecting Roads & True Temperate Palettes (2026-12-30)

### Highlights

1. **`SS8 / SS10 White Ash` Photo-Matched CSX Concrete Box Underpass, Graffiti, Wooded Embankment & Belle Point Road Low-Water Creek Slab:**
   - Rebuilt the single-lane **CSX `EK Subdivision` railroad underpass** (`length_m = 18.8`, `width_m = 4.0`, `wall_offset_m = 0.24`, `clearance_height_m = 4.65`, `style = "concrete"`, `arch_shape = "box"`) directly from trackside reference photography and onboard footage:
     - Added pre-bridge valley-floor tunnel carving (`_carve_tunnels_pre_bridge` + `TunnelPortalGround`) anchoring both portals and the **Square Left** onto Belle Point Road on the true `195.6–195.9 m` **Contrary Creek** floor (`0.00 m` floating embankment ramp).
     - Modeled vertical poured-concrete bore walls, base plinth curbs, flat horizontal concrete soffit (`1:1` overhead box collider), stepped portal cornices, freestanding `0.46 x 0.46 m` square outer concrete portal frames (`portal_frame = true`), and custom `256x256` BC1 `.dds` graffiti (`TOE` overhead soffit, red `BLOCK` left bore wall, blue/cyan right bore wall, vertical `RIP` outer pier tag).
     - Replaced bare stone spandrel walls with a lush wooded `embankment_earth = true` hillside (`4.2 m` tree-canopy keep-out framing the portal, `SM_Ivy_01/03/04` kudzu/ivy vines, `Boxthorn01/03`, `Silverbirch04`, creek-bank `Sorrel_01`/`Starwort_01`/`Willow_01`, and a dark recessed `style = "steel"` CSX deck girder under the `130 m` 3D overhead train track).
     - Added `through_water = true` reflective shallow creek water (`M_Water`, `on_surface = true`) flowing through the bore onto the exit apron, the transverse `low_water_slab = true` horizontal poured-concrete low-water causeway lip along Belle Point Road's downstream ESE edge (`elatia` pale grey-buff crushed limestone from `5.04 km` to finish), flush reflective Contrary Creek pool, and wet river-cobble bar.

2. **`SS3 / SS6 S-Tree Tower` 24.5 m USFS Steel Fire Lookout Watchtower, Radio Compound, CCC Picnic Shelters & Rural Landmarks (`[[route.landmarks]]`):**
   - Built a 3D landmark generator (`export/landmarks.py`) and placed the signature **24.5 m USFS S-Tree Fire Lookout Watchtower** (`kind = "fire_tower"` on the `442 m` S-Tree summit knob: concrete slab & piers, 4 tapered galvanized-steel lattice legs, 5 X-braced bays, 5-flight internal zig-zag stair tower, timber catwalk & safety rails, glazed 4-sided cab with `fire_tower_cab_windows.dds`, pyramidal metal roof & lightning mast) alongside the fenced **USFS Radio Tower & Equipment Compound** (`kind = "radio_compound"`).
   - Populated **S-Tree Campground & south McKee finish pasture** (`SS3/SS6`), **Turkey Foot Campground** (`SS2/SS5`), and rural junctions (`SS1/SS4`, `SS2/SS5`, `SS3/SS6`) with 1930s **CCC rough-stone-pillar timber picnic shelters** (`kind = "ccc_shelter"`), **USFS vault restrooms** (`kind = "campground_restroom"`), Appalachian **timber cabins** (`kind = "cabin"`), and **pole barns** (`kind = "barn"`, including the Tussey Hill / south McKee stop-control pasture barn).

3. **2-Tier 3D Stratified Rock Outcrop Ledges, Steep-Bank Grading, True Surface Splits (`81% Gravel / 19% Tarmac`) & All `66` Connecting Roads:**
   - Added `rockface_ledges = true` (`2,956` 3D stratified sandstone/limestone outcrop ledge boulders + cascading `SM_Ivy_04` vines and `Sorrel_01`/`Starwort_01` flora across steep `>= 38°` road cuts on `SS1`, `SS2`, `SS3`, `SS7`, and `SS8`), raised `[native_ground]` slope thresholds (`dirt_slope_deg = 43°`, `rock_slope_deg = 62°`, `ROCK_SLOPE = (58, 45, 28)`), and released `lip_hold` pinching on tall (`> 2.6–3.8 m`) earth-ditch mountain cuts on `SS7/SS9`.
   - Matched onboard video surface transitions on **`SS7 / SS9 Hale Ridge`** (`70% Tarmac / 30% Gravel`: `0.00–6.69 km` & `10.37–12.86 km` weathered grey Lee County asphalt `montecarlo`, `6.69–8.78 km` sunlit ridge limestone `elatia`, `8.78–10.37 km` shaded Brushy Mountain / Todds Rd creek-hollow gravel `dirt_stony`, plus Coperas Cave Branch bridge approach guardrails) and **`SS3 / SS6 S-Tree Tower`** (`tarmac_alsace` paved campground entrance + alternating ridge `elatia` & hollow `dirt_stony`), updating location `SurfaceTypesData` to **`81% Gravel / 19% Tarmac`**.
   - Rendered **`66/66` connecting roads** across all 6 stages (`11` on `SS1` incl. paved two-lane `KY-290`, `6` on `SS2`, `16` on `SS3` incl. S-Tree Campground & Fire Tower loops, `21` on `SS7` incl. `9` paved `TarmacSmooth` county roads/driveways, `10` on `SS8`, `2` on `SS11`) with smooth flared junction bellmouths, and fixed NLCD Class `21` (`may_be_wood = True`) + temperate broadleaf `T_AlsaceForest1_C` forest floors (`0` `T_PineNeedles_BC`).
   - Verified **`0` `checks.failures`**, **`0` `dropped_on_road_total`**, and **`0` pacenote mismatches** across **`670` compiled corner calls** (`1,118` rows across all `12` Forward & Reverse drives), both standalone against vanilla ACR and co-mounted alongside **2026 Southern Ohio Forest Rally `v1.3.0`** and **Poland - Gmina Mragowo**.

---

## `v1.3.0` — LiDAR Road-Bed & Culvert Elevation Pass, Complete WRC Wide-to-Tight & Dual-Voice Pacenotes, and Authentic ARA Stage Setups (2026-12-29)

### Highlights

1. **LiDAR Inner Road-Bed Elevation Tracking, Culvert V-Notch Bridging & Huber Crossfall Calibration Across All 6 Stages (`12` Drives):**
   - Upgraded road profile extraction (`process/centreline.py`) with inner `±2.0 m` planar carriageway tracking (`_road_bed_profile`), two-pass symmetric and asymmetric bare-earth hydro-breached culvert/ravine V-notch bridging (`_bridge_profile` + rim-walking `_apply_structures` with `2.8 m` Gaussian abutment fillets), localized DEM boulder/canopy despiking (`_despike_profile` protecting `±26 m` around surveyed jumps and `jump_measure` crests), and Huber-weighted inner carriageway crossfall (`MAX_CROSSFALL = 6.5%`, `cf_p95` `3.9%–6.5%`).
   - Verified **`0` off-bench stretches** and **`0` culvert V-kinks (`> 0.80 m`)** across all 6 stages while preserving natural Kentucky mountain climbs, cambers, and jump launches.

2. **Upgraded WRC Co-Driver Pacenotes (Sweeper Coverage, Wide-Into-Tight Linking & `100%` `DT_EN0` + `DT_EN1` Dual-Voice Parity):**
   - Expanded medium-bend and fast-sweeper detection (`WRC_GENTLE_RADIUS = 520 m` with counter-steer micro-wiggle suppression, leaving **`0` silent `> 240 m` curvy stretches**), refined multi-apex compound corner splitting (`_split_compound_run`), and generalized wide-into-tight forward linking (`<= 28 m` inter-corner gap into any strictly tighter `<= Grade 4` corner) so faster setup bends never mask tighter corners in a sequence.
   - Normalized every compiled Stage IR and UE 5.6 `DT_Pacenote*` DataTable across both vanilla English co-driver voice banks (`DT_EN0` and `DT_EN1`), eliminating `100%` of `DT_EN1`-missing tokens (`Dist130`, `Dist170`, `AtJunction -> Junction`, `OverCrest -> Crest`, `OverJump -> Jump`, `OverBump / Bump -> OverBumps / Bumps`, `WaterSplash -> ThroughWater`) so zero co-driver calls drop out silently under either voice.
   - Verified **`0` pacenote geometry mismatches** and **`0` fallback-placed corners** across **`684` compiled corner calls** (`1,119` rows across all `12` Forward & Reverse drives, `<= 6` spoken tokens per utterance).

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
