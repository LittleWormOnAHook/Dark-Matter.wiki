# Exploration and Tools

**Status:** ✅ Map, scanner, mining, vehicles, NPC directions shipped · 🔵 Full Io world, underground map and more vehicles planned

*"Exploration is not 'walk to marker.' It is a verb set: scan, time, route, shelter, extract."* (Io exploration plan)

## Map and scanning

- **Full map and minimap**, with markers that follow live world positions and a hold-M scroll zoom on the minimap.
- **Fog of war** that's saved with your game, plus **scan-gated map discovery** using the **topology scanner disc** (Jul 26).
- **Scanner:** a sweep with world highlights, a **scan cone** and **resource identification**. Scan results appear in a popup.
- **Binoculars and optics** overlay.
- **Aggroed enemies** flash on the minimap, then stay solid for a while after they leave combat (Sep 9).
- The map has a lower-right "?" / Underground box that teases a future underground map.

## Mining

- **Laser mining** (Jul 25) with chunk VFX, an overheat tint and empty-click audio.
- **Resource nodes** with harvest feedback, hold-to-harvest and loot pulled toward you.
- **Mine harvest item data** and a **Resource Manager** editor window (Aug 2).
- Resources feed crafting and building (Rock, Iron Ore, Silicate Ore, Metal Scrap, Plasma Fuel and more).

## Loot and points of interest

- **Ancient caches** with an animated lid and an E-to-loot popup (Jul 26).
- **Enemy loot bags** after kills.

## Vehicles

- ✅ **Hovercraft:** board and exit, **fuel**, **health**, a **turret**, a follow camera with scroll zoom, engine VFX and audio. Your weapon is holstered when you get in.
- ✅ **Walker drill:** a deployable drill, plus **drill proximity doors** that open when the drill is near (Aug 8).
- 🔵 The world plan says vehicles are deploy-only in some zones, with no hover-skiff. An **Io Buggy** is listed for the final polish phase (W8).

## NPC directions (PPT)

✅ **People, Places, Things (PPT) Phase 1** (Aug 14–15): NPCs can give you **directions**. They point with upper-body gestures, directions are traced across the terrain, and a **keyword log** records what you've learned. A sample registry ships with one directions NPC. Knowledge you learn feeds map discovery and quests.

## World tech

- **Terrain streaming** (Aug 23–26): terrain tiles stream in around the player and camera, with impostors for distant tiles and a reflection-probe LOD ring.
- **Io surface texture sets** (Sep 13) and terrain splat rendering.
- **World border fence**, spline tools (cables, ropes, scatter), and sliding doors.
- **Io clock:** a 30-hour Io day.

## Planned

- The full **seven-biome** surface and **five underground strata**, built in phases **W0–W8**. See [World and Setting](World-and-Setting) and [Roadmap](Roadmap).
- A second map for **underground passages**.
- Expedition structure: Brief → Approach → Operate → Discover → Extract → Debrief.

---

*Sources: code `Scripts/Map/*`, `Scripts/Interaction/*` (mining, scanner, optics), `Scripts/Vehicles/*`, `Scripts/World/*`, `Scripts/PPT/*`; git log Jul 25 – Sep 13, 2026; `Io_Biome_Exploration_Gameplay_Plan.md`; `PPT_System_Design.md`; GDD Appendix B.*
