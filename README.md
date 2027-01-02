# 2026 Boone Forest Rally — McKee, Kentucky, USA (Assetto Corsa Rally)

<p align="center">
  <img src="plate.png" alt="THE BOONE Forest Rally Plate" width="540" />
</p>

Complete **6-track / 12-drive (Forward & Reverse)** recreation of the **2026 Boone Forest Rally** across **Daniel Boone National Forest** in Jackson, Lee, and Owsley Counties, Kentucky, USA, built for **Assetto Corsa Rally**.

- **In-Game Location:** `Boone Forest Rally` (`McKee, Kentucky, USA`, US flag, `81% Gravel / 19% Tarmac`)
- **Latest Release:** [`v1.5.0`](https://github.com/Morashi/ACR-Boone-Forest-Rally-2026/releases/tag/v1.5.0) ([Changelog & Patch Notes](CHANGELOG.md))
- **Courses:** 6 real Appalachian stages (`45.26 km` one-way / `90.51 km` total across 12 Forward & Reverse drives)
- **Made with:** [ACR Map Generator](https://github.com/icq4ever/ACRMapGenerator) (`0.13.0`)
- **Stage Design Licence:** [CC BY-SA 4.0](LICENSE) ([Credits & Attributions](CREDITS.md))

---

## Included Stages (Forward & Reverse Variants)

| Rally Stage | Track & Variants | Length | Surface | Elevation | Signature Real-World Features |
|---|---|---:|---|---:|---|
| **SS1 / SS4** | **Mill Creek** (+ Reverse) | 5.00 km | Gravel | 313–421 m | Fast, technical +108 m gravel climb up USFS 448 (Mill Creek Road) from paved `KY-290` & junction barn in Jackson County beneath custom July Kentucky hardwoods, 4-tier rock/root/moss cut-banks & stone hollow culverts |
| **SS2 / SS5** | **Turkey Foot** (+ Reverse) | 10.44 km | Gravel | 265–413 m | FR 345 & FR 3044 forest gravel across Jackson & Lee Counties featuring **Turkey Foot Campground** (1930s CCC stone picnic pavilion & vault restroom), **War Fork** & **Big Buck Lick** 3D concrete creek bridges (`OverBridge`), 4-tier cliff cuts, and the **Elsam Fork** low-water creek ford (`ThroughWater`) |
| **SS3 / SS6** | **S-Tree Tower** (+ Reverse) | 11.07 km | Gravel | 384–445 m | Daniel Boone National Forest ridge-and-hollow gravel from **S-Tree Campground** (CCC stone pavilion & loop roads) past the **24.5 m USFS S-Tree Fire Lookout Watchtower**, fenced radio compound & finish-approach farm pond toward McKee |
| **SS7 / SS9** | **Hale Ridge** (+ Reverse) | 12.39 km | Mixed (70% Tarmac / 30% Gravel) | 203–376 m | Longest stage of the rally in Lee County, combining weathered grey county asphalt (`0.0–6.7 km` & `10.4–12.5 km`), sunlit ridge limestone & shaded Brushy Mountain hollow gravel, 4-tier rock/root/vine cliff cuts (`16,023` pieces), 21 connecting crossroads, and concrete bridges over **Coperas Cave Branch** & **Sturgeon Creek** (`OverBridge`) |
| **SS8 / SS10** | **White Ash** (+ Reverse) | 5.39 km | Gravel | 195–243 m | Flowing Lee County mountain gravel diving through the photo-matched **CSX `EK Subdivision` damp mossy poured-concrete box railroad underpass** (`ThroughTunnel`, freestanding outer concrete portal frames, dry gravel bore floor & lush wooded earth embankment) into a **Square Left** beside Belle Point Road's poured-concrete low-water slab, **Contrary Creek** & the **Kentucky River** |
| **SS11** | **Appalachian Overland** (+ Reverse) | 0.97 km | Gravel | 252–264 m | Spectator Super Special finale at the Appalachian Overland Triangle in Booneville, Owsley County framed by split-rail wooden arena fencing (+ bonus Reverse variant) |

### Stage Preview Gallery

| SS1 / SS4 — Mill Creek | SS2 / SS5 — Turkey Foot | SS3 / SS6 — S-Tree Tower |
|---|---|---|
| ![SS1 Mill Creek](ss1/ss1.art.png) | ![SS2 Turkey Foot](ss2/ss2.art.png) | ![SS3 S-Tree Tower](ss3/ss3.art.png) |

| SS7 / SS9 — Hale Ridge | SS8 / SS10 — White Ash | SS11 — Appalachian Overland |
|---|---|---|
| ![SS7 Hale Ridge](ss7/ss7.art.png) | ![SS8 White Ash](ss8/ss8.art.png) | ![SS11 Appalachian Overland](ss11/ss11.art.png) |

---

## Drag-and-Drop Installation (Prebuilt Mod)

Because GitHub limits individual release files to 2 GiB and the complete 6-stage UE 5.6 mod totals **~4.0 GiB**, the prebuilt playable package on [**GitHub Releases (`v1.5.0`)**](https://github.com/Morashi/ACR-Boone-Forest-Rally-2026/releases/latest) is provided as **three standard `.zip` archives** (no 7-Zip or split-archive tool needed — built-in Windows Explorer works directly):

1. Download all three `.zip` parts from the [**latest Release**](https://github.com/Morashi/ACR-Boone-Forest-Rally-2026/releases/latest):
   - `Boone_Forest_Rally_2026_Part1_of_3.zip` *(Menu Registry + SS1/SS4 Mill Creek + SS2/SS5 Turkey Foot)*
   - `Boone_Forest_Rally_2026_Part2_of_3.zip` *(SS3/SS6 S-Tree Tower + SS7/SS9 Hale Ridge)*
   - `Boone_Forest_Rally_2026_Part3_of_3.zip` *(SS8/SS10 White Ash + SS11 Appalachian Overland)*
2. Close **Assetto Corsa Rally** if it is running.
3. Open your Assetto Corsa Rally `Paks` directory (default Steam path):
   ```text
   C:\Program Files (x86)\Steam\steamapps\common\Assetto Corsa Rally\acr\Content\Paks
   ```
4. Create a `~mods` folder inside `Paks` if you do not already have one, and extract the **`Boone Forest Rally`** folder from **all three `.zip` files** into `~mods` so all 28 files sit together inside one folder:
   ```text
   ...\Assetto Corsa Rally\acr\Content\Paks\~mods\Boone Forest Rally\
   ```
   *(Do **not** leave the `.zip` archives themselves inside `Paks` or `~mods`, and do **not** keep duplicate copies of `zz_acrmg_*` files in multiple `~mods` subfolders.)*
5. Launch **Assetto Corsa Rally** and select **Boone Forest Rally** (`McKee, Kentucky, USA`) from the Rally / Stage Selection menu.

### Compatibility With Other Mods & Uninstallation

- **Car, livery, physics, and audio mods** work alongside this folder with no extra steps.
- **Other binary stage mods:** In Assetto Corsa Rally, stage mods share global menu DataTables (`DT_Tracks`, `DT_Levels`, `DT_TracksVariants`, etc.). `zz_acrmg_registry_P` in this release is built on **vanilla Assetto Corsa Rally** tables so it works out of the box on any clean game install. If you also have other custom binary stage mods installed in `Paks` or `~mods`, use a binary pak stage-table merger (such as **ACR Stage Manager**) so all installed stage mods' menu rows appear together.
- **Note for ACR Map Generator authors:** Do not use ACR Map Generator's `Install` / `Uninstall` button to merge prebuilt binary downloads — ACR Map Generator manages `zz_acrmg_*` containers recursively across `~mods` and will replace or remove prebuilt `zz_acrmg_*` files unless backed up.
- **Uninstallation:** Delete `...\Assetto Corsa Rally\acr\Content\Paks\~mods\Boone Forest Rally\`. Zero base game files are modified.

---

## Key Features & Engineering Highlights

- **2 ft KyFromAbove QL1 LiDAR & 15 cm Orthoimagery:** Road crowns, cambers, drainage ditches, rockfaces, 60k–155k LiDAR-derived Appalachian forest trees per stage, and 15 cm Phase 2 aerial ground bakes come directly from Kentucky's open LiDAR & orthoimagery program.
- **Custom Cooked UE 5.6 Eastern Kentucky Broadleaf Trees & Lush Closed Canopy (`v1.5.0`, `19` Custom Species — `1,392` Stage-Scoped Packages):**
  - Materializes `18` cooked UE 5.6 `UStaticMesh` (`/Foliage/SM_Ky*`), `106` SpeedTree/Impostor/Billboard `UMaterialInstanceConstant` (`/Mat/MI_Ky*`), and `108` densified `PF_DXT5`/`PF_DXT1`/`PF_BC4` `UTexture2D` (`/Tex/T_Ky*`) packages per stage for **`19` custom Eastern Kentucky hardwood & understory species** (`White Oak`, `Chestnut Oak`, `Sugar Maple`, `Tulip Poplar`, `Shagbark Hickory`, `Sycamore`, `Flowering Dogwood`, `Spicebush`), organically densifying leaf clusters `~2.2–2.8x`, color-grading foliage/subsurface/3D-impostors/billboards to humid July Kentucky chlorophyll greens, and replacing white birch/pale olive bark with dark furrowed Appalachian hickory & oak bark.
  - Paired with the `"kentucky"` closed-canopy biome (`626,516` trees at `89%–93.1%` broadleaf share, `4.2 m` eye-level mid-story saplings, `142,459` broadleaf woodland shrubs & `SM_Hedge01/02/07/08` with `0` desert `Boxthorn`, and `2,130,419` dense grass clumps out to `45 m`).
- **4-Tier Appalachian Cliff-Face Overhaul, Photo-Matched Dry Concrete CSX Box Tunnel, USFS Watchtower, Bridges & Connecting Roads (`v1.4.0`–`v1.5.0`):**
  - **4-tier 3D mountain cliff & steep cut-bank dressing** (`40,315` `rockledge_*` pieces across `>= 30–33°` slopes out to `10.3 m` lateral) combining stratified sandstone/limestone outcrops, flush slope-tilted strata slabs (`SM_GreLouRockOutcrops1/2`), mossy cushions & stumps (`SM_MossyMoundsTkwwacofa`, `SM_MossyStumpTi3mdirda`), exposed hanging root mats (`SM_GreRootsClusterA/B/C/E`), cascading `6.9 m` vine curtains (`SM_Ivy_01/03/04`), and lush shelf/rim shrubs & herbs (`SM_Hedge07`, `SM_Willow_03a/04a`, `SM_WildGrass02`, `SM_Starwort_01`, `SM_Sorrel_01`), backed by `32°–35°` dirt / `40°` 3D box-projected blend / `43°–46°` normal-mapped rock relief.
  - Photo-matched single-lane **CSX `EK Subdivision` damp mossy poured-concrete box railroad underpass** (`18.8 m` bore, `4.65 m` clearance, `ThroughTunnel`, normal-mapped + ORM-relieved `T_DampMoldyConcreteUgfldhalw_B/_L/_N` with `BoxTangents`) on `SS8 / SS10 White Ash` featuring freestanding outer square concrete portal frames, a dry/damp gravel bore floor (`through_water = false`, `0` interior `M_Water` mirror planes, `0` floating `acr_strip` wallpaper panels, `0` exposed steel/cobble blocks over the portal), a lush wooded earth embankment (`SM_Hedge01/07/08`, `SM_KySugarMaple06`, `SM_Willow_03a`, `SM_Ivy_01/03/04` & `130 m` 3D overhead train track), and Belle Point Road's off-road horizontal poured-concrete **low-water creek slab** beside **Contrary Creek** & the **Kentucky River**.
  - **24.5 m USFS S-Tree Fire Lookout Watchtower** (`SS3 / SS6 S-Tree Tower`: tapered steel lattice tower, 5-flight internal zig-zag stairs, timber catwalk, glazed lookout cab & pyramidal roof), fenced **USFS radio compound**, 1930s **CCC rough-stone-pillar timber picnic shelters**, **USFS vault restrooms**, Appalachian **timber cabins**, and **rural pole barns** (`[[route.landmarks]]`, including the south McKee / Tussey Hill stop-control pasture homestead & barn).
  - `66/66` rendered connecting side roads & campground/tower loops with smooth flared junction bellmouths, and temperate broadleaf forest-floor land cover (`T_AlsaceForest1_C`, NLCD Class `21` forest canopy preservation).
  - 4 ortho-verified 3D concrete creek bridges (`OverBridge`), 11 stone/concrete hollow culverts with flowing water channels and creek-bank boulders underneath, and the finish-approach farm pond (`M_Water`) on `SS3 / SS6 S-Tree Tower`.
  - Playable low-water creek ford (`WaterSplash`) across Elsam Fork on Turkey Foot (`SS2/SS5`).
  - Authentic rural Kentucky pasture, homestead, campground, and Super Special arena fence runs (split-log `wooden_fence`, livestock `barbed_net`, and wooden-post `barbed_wire`), with guardrails placed strictly at real bridge approaches (Coperas Cave Branch on `SS7/SS9`).
  - Zero plain concrete-block buildings (`0` `acrmg_building` boxes and `0` building shape-proxy blocks across all 6 stages) and USGS / MRLC **NLCD 2021** `[native_ground] land_cover = true` across every stage.
- **Crisp, Complete, Non-Overspeaking WRC Co-Driver Pacenotes (`v1.4.2`, `100%` `DT_EN0` + `DT_EN1` Dual-Voice Parity):**
  - All 12 Forward and Reverse drives feature complete corner, multi-apex, S-bend counter-corner, pre-braking setup, and forest-sweeper coverage (`810` compiled corner calls across `1,174` rows, `+140` restored over `v1.4.0`, `0` multi-apex merges, `0` phantom DEM-notch bridge calls, `0` spoken `GoStraight` filler on non-junction notes, `0` geometry mismatches), concise WRC cadence (`<= 6` spoken tokens per compiled utterance including trailing `DistNN` calls), and `100%` `DT_EN0` + `DT_EN1` dual-voice audio parity (`0` silent missing-token dropouts).
  - Wide/medium setup corners exiting `<= 28 m` before any strictly tighter `<= Grade 4` corner and immediate `<= 16 m` transitions out of progressive `Tighten1/2` corners automatically link forward (`Into` / `And`), and tight-corner triggers advance into straight braking zones so hairpins, squares, and tightening sequences are never missed or called late.
- **LiDAR Inner Road-Bed Tracking, Culvert V-Notch Bridging & Authentic ARA Stage Setups (`v1.3.0`):**
  - Inner `±2.0 m` carriageway profile tracking, symmetric & asymmetric bare-earth culvert/ravine V-notch bridging (`0` culvert V-kinks `> 0.80 m`, `0` off-bench segments), jump-preserving DEM despiking, and Huber-capped `<= 6.5%` crossfall eliminate artificial LiDAR bumps while preserving real cambers and crests.
  - Authentic ARA stage furniture across all 12 drives: digital `race_timer` start-line countdown clocks, Stop-control `marshal_desk` + `fire_extinguisher` stations under `canopy_tent`s, track-parallel `sponsor_banner`s & `portable_light` floodlight towers, branded/reflective `crowd_barrier` covers (`Subaru`, `ACR`, `Toyota`, `yellow`, `red`), orange `safety_net` spectator fencing, and animated flag/chair/umbrella spectators.
- **True-to-Life Kentucky Road & Terrain Palettes (`v1.1.0`–`v1.4.0`):**
  - Photo- and onboard-matched crushed Kentucky limestone (`elatia` on `SS2/SS5 Turkey Foot`, `SS3/SS6 S-Tree Tower` ridges, `SS7/SS9 Hale Ridge` ridgetop, and `SS8/SS10` Belle Point Road), shaded mountain-hollow stony soil (`dirt_stony` on `SS1/SS4 Mill Creek`, `SS3/SS6` hollows, `SS8/SS10 White Ash`, and `SS7/SS9` Brushy Mtn / Todds Rd hollow), graded overland pasture earth-gravel (`dirt` on `SS11 Appalachian Overland`), and weathered grey Lee County asphalt (`montecarlo` on `SS7/SS9` `0.0–6.7 km` & `10.4–12.5 km` and `alsace` on `SS3/SS6` S-Tree Campground entrance).
  - Regional `[native_ground]` Appalachian soil, lichened & warm sandstone/limestone outcrops (`32°–35°` dirt / `40°` 3D box-projected steep blend / `43°–46°` normal-mapped rock slope thresholds), broadleaf forest leaf litter (`T_AlsaceForest1_C`), pebble verges, and **`81% Gravel / 19% Tarmac`** menu surface split.
- **Official 2026 Spectator Guide Viewing Areas (`Spec Points A–D`), Campgrounds & Course Media (`v1.1.0`):**
  - All 4 official **2026 Boone Forest Rally Spectator Guide** viewing zones mapped with grouped crowds, safety tape, steel `crowd_barrier`s, RVs/SUVs, dome/tunnel `camping_tent`s (`SM_CampingTentA`/`B`), and folding `picnic_chair`s (`SM_PicnicChairA1`/`A2`): **Spec Point A** (*War Fork Bridge & Elsam Fork / Turkey Foot Campground* on `SS2/SS5`), **Spec Point B** (*S-Tree Tower / Whetstone Hill Rd* & *S-Tree Campground* on `SS3/SS6`), **Spec Point C** (*Hale Ridge / Todds Rd / Cressmont Rd* on `SS7/SS9`), and **Spec Point D** (*Appalachian Overland Triangle Finale & Overland Camp* on `SS11`).
  - Active `DA_CameraAnimations` DSLR photographers, `DA_PhoneAnimations` videographers, `10–30 m` `jump_measure` crest distance boards (`SS2/SS5`, `SS3/SS6`, `SS11` in both Forward & Reverse), composite `BC_MediaVan` broadcast vans (`SM_VanCargo` + `MI_MediaVan01..03` + roof dish `SM_MediaVanAntennas`), and `100%` Forward/Reverse FIA/ARA emergency vehicle parity (`ambulance`, `medical_point`, `intervention_car`).
- **Normalized July 25, 2026 Kentucky Summer Afternoon Sky & Branding:**
  - Exact `2026-07-25` (`UTC-4`) solar/skylight alignment and balanced shadow/fog tuning removing blue shadow tint, paired with custom **THE BOONE Forest Rally** menu emblem (`logo.png`), car door rally plates (`plate.png`), and track-derived stage selection photography (`ss*/ss*.art.png`).

---

## Repository Layout (ACR Map Generator Project Source)

```text
boone_forest_2026.acrmg     # ACR Map Generator location & project manifest
logo.png                    # Location menu emblem
plate.png                   # Car door & hood rally plate artwork
tile.png                    # Location selection card background
LICENSE                     # Full CC BY-SA 4.0 legal text
CHANGELOG.md                # Release history & v1.5.0 patch notes
CREDITS.md                  # Tool & open-data attributions summary
CODE_OF_CONDUCT.md          # Contributor Covenant Code of Conduct
CONTRIBUTING.md             # Bug reporting & contribution guidelines
SECURITY.md                 # Release integrity & private security policy
ACCESSIBILITY.md            # Accessibility statement & barrier reporting
.github/                    # Issue & Pull Request templates
ss1/                        # SS1 / SS4 — Mill Creek (5.00 km Gravel)
ss2/                        # SS2 / SS5 — Turkey Foot (10.44 km Gravel)
ss3/                        # SS3 / SS6 — S-Tree Tower (11.07 km Gravel)
ss7/                        # SS7 / SS9 — Hale Ridge (12.39 km Mixed 70% Tarmac / 30% Gravel)
ss8/                        # SS8 / SS10 — White Ash (5.39 km Gravel)
ss11/                       # SS11 — Appalachian Overland (0.97 km Gravel Super Special)
  ├── <stage>.toml          # Stage configuration, timing, surfaces, bridges, fords & roadside runs
  ├── <stage>.route.geojson # Route trace & timing placemarks
  ├── <stage>.art.png       # Stage menu preview image
  └── CREDITS.md            # Per-stage attribution & sharing notice
```

*(Derived GIS caches `_cache/`, `.manifest.json`, `*/build/`, and `*/stage_ir/` are excluded via `.gitignore`.)*

### Opening & Rebuilding From Project Source

- **Players:** No build tools are needed — download and extract the three prebuilt `v1.5.0` release `.zip` archives from [GitHub Releases](https://github.com/Morashi/ACR-Boone-Forest-Rally-2026/releases/latest) directly into `~mods` as described above.
- **Stage Builders:** This project was built on [**ACR Map Generator**](https://github.com/icq4ever/ACRMapGenerator) `0.13.0` with custom Kentucky/Appalachian builder extensions enabled:
  - **Custom Open-Data Providers:** `KyFromAbove` Kentucky classified LiDAR point cloud (`COPC`), 2 ft (`0.61 m`) LiDAR DEM, and Phase 2/3 `7.5–15 cm` orthoimagery (`country = "US"` / Kentucky).
  - **Extended Strict TOML Schema Keys (`ss*/ss*.toml`):** `[[route.bridges]]` (3D concrete/stone/timber bridges & creek culverts), `[[route.fords]]` (3D low-water creek fords & bank boulders), `[[route.tunnels]]` (`arch_shape = "box"`, `portal_frame`, `embankment_earth`, `graffiti`, `through_water`, `low_water_slab`), `[[route.landmarks]]` (`fire_tower`, `ccc_shelter`, `campground_restroom`, `radio_compound`, `cabin`, `barn`), `[roadside] rockface_ledges`, `[rally] objects` `camping_tent` & `picnic_chair` CrowdProps, and `[export.stage_ir]` `verge_m` / `corner_cut_m` (calibrated track-limit corridors).
  - Because stock upstream `ACR Map Generator 0.13.0` uses strict Pydantic validation (`extra="forbid"`), opening these `.toml` files in an unmodified stock `0.13.0` build requires either a generator build supporting those extensions or removing those extended TOML blocks first.

---

## Credits, Community & Open Data Attribution

- **Community & Governance:** See [CONTRIBUTING.md](CONTRIBUTING.md), [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md), [SECURITY.md](SECURITY.md), and [ACCESSIBILITY.md](ACCESSIBILITY.md)
- **Tool:** Made with [**ACR Map Generator**](https://github.com/icq4ever/ACRMapGenerator) — [Terms of Use](https://github.com/icq4ever/ACRMapGenerator/blob/main/TERMS.md)
- **Stage Design Licence:** [CC BY-SA 4.0](LICENSE) — see [CREDITS.md](CREDITS.md)
- **Open Data:**
  - **KyFromAbove (Commonwealth of Kentucky):** Phase 2 & Phase 3 `7.5–15 cm` orthoimagery and classified LiDAR point cloud (COPC) & 2 ft (0.61 m) LiDAR DEM (U.S. / Kentucky public domain) — <https://kyfromabove.ky.gov/>
  - **USGS / Multi-Resolution Land Characteristics (MRLC) Consortium:** National Land Cover Database (`NLCD 2021`, U.S. Federal public domain) — <https://www.mrlc.gov/>
  - **© OpenStreetMap contributors (ODbL 1.0):** Route alignment and road network — <https://www.openstreetmap.org/copyright>
