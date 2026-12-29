# Changelog — 2026 Boone Forest Rally (Assetto Corsa Rally)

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
