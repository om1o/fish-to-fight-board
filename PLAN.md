# Fish to Fight — Moonwake Cove Asset Studio Hub Summary

**Source:** `https://fish-to-fight-development-hub.aoraboracora.chatgpt.site/` (inspected live on 2026-12-21)  
**Hub status notice:** Marked **Planning complete · Production paused (16 December 2026)**.

> **Confirmed engine plan (2026-12-21):** **V0.1 vertical slice uses Godot 4.7.2** first; **Unity** is a later phase. The hub docs (targeting Unity 6 LTS / URP) serve as the design, art direction, layout, and asset reference.

---

## Core Design Targets
- **Core Loop:** 60% fishing, 30% combat, 10% story & lore.
- **Visual Style:** Stylized anime cel-shaded / polished coastal 3D — warm wood, pale rounded stones, muted greenery, clear turquoise water. Day = warm shore & turquoise shallows; Night = cool blue surroundings & small warm lantern pools. Gloss comes from engine shaders/lighting, *not* baked highlights in Base Color maps.
- **Aston Studios Branding (`14_Menu_And_Studio/LOGO_README.md`):** Wave (Fish to Fight) + eclipse (Celestial Tiger) + rising star (Skyburst). **Status: REVIEW REQUIRED (draft only).**

## Tidekeeper (Hero) — Approved Design
- Keep existing stylized age-16 full-mask design (carved wooden face mask lowered at night, tousled hair, sea-green/teal cape, warm cloth, weathered leather boots). **Do not redesign or regenerate.**
- Existing raw model referenced in hub: `03_Tripo_Exports_Place_Here/Tidekeeper/Raw/Tidekeeper.fbx` (29.9 MB, **24,944 verts / 50,004 tris**, 1 UV set, 4 × 4096×4096 PBR maps, **0 armatures / 0 animation clips**). Raw imports must be preserved untouched; work on copies after approval.

## Moonwake Cove Layout (`map-layout.json`, `expanded-demo-0.4.0`)
- **World size:** 320 × 240 m (`water_surface_y: 0`, `walkable_shore_target_y: 0.6`).
- **7 landmarks:** Moonwake Village, Sheltered Harbor, Camp & Dawn Bench, Mill Footbridge, North Jetty, Lantern Boundary / Night Glade, Old Keeper Ring (optional climax).
- **5 water zones:** Home Cove, Reed Pond, Millstream, Waterfall Pool, Deep Lake.
- **4 traders (need artwork):** Mara (Fish buyer), Bram (Rod crafter), Nessa (Boatkeeper), Ivo (Bait seller).

## Enemies, Rods, Weapons & Fish
- **Shadows (night):** *With ref:* Reed Stalker, Mire Wisp. *Need art:* Bog Lurker, Tide Archer, Shadow Mimic, Brackish Keeper (optional climax).
- **Combat rule:** Fishing rod pulls enemies (e.g., Bog Lurker onto land, Tide Archer into melee combo) and deals **0 damage**.
- **Rods:** Willow Rod (starter, ref), Braced River Rod (ref), Mariner Rod, Deepwater Rod.
- **Weapons:** Starter Blade (ref), Reed Cutlass, Shore Spear.
- **Fish:** Existing raw `Received_Fish.fbx` is geometry-only (no materials/UVs/rig). 8 species with refs (Reed Minnow, Copper Perch, Glassfin Bream, Lantern Koi, Pebble Dace, Stormfin Eel, Suncrest Carp, Godly Goldfish); 8 need art.
- **Fishing state machine:** `Idle → Aiming → Casting → Waiting → BiteWindow (1.5s / 2.2s accessible) → HookedRest / HookedRun (0.65s warning) → Landing (≤1.2 m, ≥0.95 fatigue) → CatchChoice (Keep/Release)`. Tension starts `20/100` (`+24/s` run, `+4/s` rest, `-18/s` easing).

## Existing Asset Bundles Listed on the Hub
- **15 new supporting models** (`08_Models/New15/*.glb` + `.fbx`: grass, flower patch, cattail, fern, mossy boulder, pebble group, driftwood, crate, barrel, rope coil, dock section, short fence, signpost, lantern post, footbridge)
- **150 earlier models** (`08_Models/Earlier/`)
- **5 new `1254×1254` PNG textures** (`Shoreline_Sand`, `Meadow_Grass`, `Worn_Earth_Path`, `Mossy_Shore_Stone`, `Teal_Woven_Cloth`) + 46 earlier maps
- **39 Codex model briefs** (`11_Astra_Tasks/Codex_fal_models.json`; 19 with refs, 20 needing art; **paused / zero spend**)
- **Raw imports:** `Tidekeeper.fbx`, `Received_Fish.fbx` (keep originals untouched)
