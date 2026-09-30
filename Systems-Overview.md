# Systems Overview

This page lists every major system in *Dark Matter: Genesis* and its current status. Status comes from the **code on the `cursor/wip-clean-20260919` branch and git history** (latest commit Sep 28, 2026). Where the design documents say something different, this page follows the code and notes the difference.

**Status key:** ✅ **Shipped** = playable in the prototype today · 🟡 **In progress** = partly there, or being actively worked on · 🔵 **Planned** = designed, not built yet

## Player and controls

| System | Status | Summary | Page |
|--------|--------|---------|------|
| Third-person movement and combat base | ✅ | Invector-based controller with custom Genesis bridges, camera and recoil | [Player Movement and Controls](Player-Movement-and-Controls) |
| Walk / jog / sprint gaits | ✅ | Slow walk by default, hold Shift to jog, double-tap Shift to sprint | [Player Movement and Controls](Player-Movement-and-Controls) |
| Jump and landing | ✅ | Landing reacts to fall height: short hop, hard landing with damage, or lethal fall into ragdoll | [Player Movement and Controls](Player-Movement-and-Controls) |
| Climb, dash, jetpack | ✅ | Free-cling climbing and mantling, dash, jetpack with fuel | [Player Movement and Controls](Player-Movement-and-Controls) |
| Keyboard/mouse and gamepad input | 🟡 | Automatic switching between schemes and a controller fix pack are in. Console certification isn't done | [Player Movement and Controls](Player-Movement-and-Controls) |
| Death and respawn | ✅ | GAME OVER screen with Bio Gel revive, Retry or End Game | [Survival](Survival#death-and-respawn) |

## Survival and world

| System | Status | Summary | Page |
|--------|--------|---------|------|
| Vitals (health, energy, stamina, oxygen) | ✅ | Core survival pools. Running out of oxygen causes deprivation effects and health drain | [Survival](Survival) |
| Environmental exposure zones | ✅ | Radiation, thermal (one cold/heat meter), sulfur and volcano zones, with HUD gauges and vignettes | [Survival](Survival) |
| Io weather (10-event lock) | 🟡 | Event types, crisis HUD and a debug weather-phase command exist. The live storm scheduler (WeatherDirector) isn't finished | [Survival](Survival#weather) |
| Deployable shelter | ✅ | A deployable shelter item you can place from the inventory | [Survival](Survival) |
| Io clock | ✅ | 30-hour Io day (one real hour = one Io day) | [World and Setting](World-and-Setting#time-of-day) |
| Terrain streaming | ✅ | Terrain tiles stream in around the player, with impostors and reflection-probe LOD | [Exploration and Tools](Exploration-and-Tools) |
| Full Io biome world (B1–B7) and underground | 🔵 | Designed in the W0–W8 world phases. The prototype map is still in use | [World and Setting](World-and-Setting) |

## Inventory, crafting and economy

| System | Status | Summary | Page |
|--------|--------|---------|------|
| Inventory grid, hotbar, toolbar | ✅ | 5×10 grid (bottom rows unlock with storage upgrades), hotbar, scanner/binoculars toolbar | [Inventory and Journal](Inventory-and-Journal) |
| Hot Cross HUD hotbar | ✅ | Four-quadrant cross for weapons, consumables, tools and a loaded-ammo readout | [Inventory and Journal](Inventory-and-Journal#hot-cross) |
| Journal | ✅ | Quests, Inventory, Map, Pets, Craft, Companions (Pioneers), Character, Recipes, Skills, Echoes, Achievements | [Inventory and Journal](Inventory-and-Journal#journal) |
| Crafting and blueprints | ✅ | Recipes, crafting stations, blueprint library in the Journal | [Inventory and Journal](Inventory-and-Journal#crafting) |
| Mining and harvesting | ✅ | Laser mining, resource nodes, harvest feedback, Resource Manager | [Exploration and Tools](Exploration-and-Tools#mining) |
| AC vendors and storage crates | ✅ | Aether Credit shops with a buy log, camp storage crates | [Inventory and Journal](Inventory-and-Journal#vendors-and-storage) |
| Quests | ✅ | Quest manager, quest givers, objectives and rewards | [Inventory and Journal](Inventory-and-Journal#journal) |

## Combat

| System | Status | Summary | Page |
|--------|--------|---------|------|
| Melee and ranged weapons | ✅ | Invector-based melee and ranged, projectile pipeline, weapon base stats | [Weapons and Ammo](Weapons-and-Ammo) |
| Ammo types and elemental status | ✅ | Nine ammo types. Ammo profiles drive fire rate, burst, recoil and status effects | [Weapons and Ammo](Weapons-and-Ammo) |
| Grenades, laser burn marks, hit VFX | ✅ | Cookable grenades, surface-sticky hit marks, pooled hit effects | [Weapons and Ammo](Weapons-and-Ammo) |
| Enemy death sequence | ✅ | Ragdoll, disintegration, loot bag, timed respawn | [AI and Creatures](AI-and-Creatures) |
| Combat, AI, companions and encounters framework v2 | 🔵 | 16-phase plan: unified AI brain, Combat Director, Momentum, finishers, Sick Stick, elements, dismemberment | [Combat Plan](Combat-Plan) |

## AI, creatures and companions

| System | Status | Summary | Page |
|--------|--------|---------|------|
| Humanoid enemy AI | ✅ | Senses, threat, combat positioning and patrols | [AI and Creatures](AI-and-Creatures) |
| Surface encounter zones | 🟡 | Weighted random spawns and patrol routes are in. Per-biome tables and the danger-budget director aren't | [AI and Creatures](AI-and-Creatures#surface-encounters) |
| Creatures (DMI) | ✅ | Malbers-based creatures with brain profiles, e.g. the Sulfur Hound with its sulfur spit attack | [AI and Creatures](AI-and-Creatures#creatures) |
| Pets | 🟡 | Pet Manager, taming, Pets tab. The design target is to fold pets into companions | [AI and Creatures](AI-and-Creatures#pets) |
| Companions and expedition trio | ✅ | Follow, combat, class abilities, roster, switchable trio | [Companions and Echoes](Companions-and-Echoes) |
| Neural Echoes | ✅ | Procedurally generated Echoes you can rescue and add to your roster | [Companions and Echoes](Companions-and-Echoes#neural-echoes) |
| Base-22 aggregate simulation and Command Center shelter | 🔵 | Aggregate base simulation for up to 22 companions, with storm shelter and injury/heal | [Companions and Echoes](Companions-and-Echoes) |
| Companion roles, buffs, commands, bond (combat plan) | 🔵 | Phase 11 of the combat plan | [Combat Plan](Combat-Plan) |
| Multiplayer party (up to 3 members, DLC) | 🔵 | Slot-based party design only. No networking yet | [Roadmap](Roadmap) |

## Building and base camp

| System | Status | Summary | Page |
|--------|--------|---------|------|
| Build mode and snap placement | ✅ | Hold B, snap to the 4 m lattice, green/red ghost, hold right-click to destroy | [Building System](Building-System) |
| Stone / Iron / Silicate style kits | ✅ | Three style libraries, each paid with its own resource | [Building System](Building-System#styles-and-kits) |
| Mesh upgrades and finishes | ✅ | Hand-modelled upgrade meshes for all styles, finishes cycled with Right Alt | [Building System](Building-System#mesh-upgrades-and-finishes) |
| Doors, gates, force field doors | ✅ | Hinged doors, double doors, 8 m gates, powered force field doors | [Building System](Building-System#doors-and-force-fields) |
| Build Hub and build zone | ✅ | Everything you build has to sit inside a Build Hub's zone, which grows with upgrades | [Building System](Building-System#build-hub) |
| Generator and base power | ✅ | Plasma Fuel generator powers force fields, lights and equipment | [Building System](Building-System#generator-and-power) |
| Saving built pieces | ✅ | Built pieces, generator fuel and hub state are saved | [Save System](Save-System) |
| Building Control Panels | 🟡 | In-world terminal with 5 tabs, companion assignment and a production queue. Craft/Changes tabs are lighter than designed | [Building System](Building-System#building-control-panels) |
| Wreck-scan blueprints, materialization pipeline, full facilities | 🔵 | Scan wrecks to learn blueprints, materialization, Medical Facility and Science Labs | [Building System](Building-System#planned) |
| Force field Pentashield upgrade | 🔵 | Planned upgrade to force fields. Details TBD | [Roadmap](Roadmap) |

## Exploration and traversal

| System | Status | Summary | Page |
|--------|--------|---------|------|
| Map, minimap, fog of war, scanner | ✅ | Map discovery gated by scanning, persistent fog of war, aggroed enemies shown on the minimap | [Exploration and Tools](Exploration-and-Tools) |
| Hovercraft | ✅ | Board/exit, fuel, health, turret, follow camera | [Exploration and Tools](Exploration-and-Tools#vehicles) |
| Walker drill and drill doors | ✅ | Deployable drill and doors that open when the drill is nearby | [Exploration and Tools](Exploration-and-Tools#vehicles) |
| NPC directions (PPT: People, Places, Things) | ✅ Phase 1 | NPCs give directions and point, with a keyword log | [Exploration and Tools](Exploration-and-Tools#npc-directions-ppt) |
| Underground map | 🔵 | A second map for underground passages. Teased on the surface map | [Roadmap](Roadmap) |

## Progression

| System | Status | Summary | Page |
|--------|--------|---------|------|
| Levels and XP | ✅ | Up to level 200. XP from quests, crafting, combat, exploration, building, special items and achievements | [Progression and Skills](Progression-and-Skills) |
| Hex skill tree | ✅ | 5 ranks per node, depth-based level bands and skill point costs | [Progression and Skills](Progression-and-Skills) |
| Achievements | ✅ | Achievement registry with dynamic achievement templates | [Progression and Skills](Progression-and-Skills) |
| Combat skill tree (Blade, Control, Marksman, Survival) | 🔵 | Part of the combat plan | [Combat Plan](Combat-Plan) |

## UI, tools and tech

| System | Status | Summary | Page |
|--------|--------|---------|------|
| UI Toolkit HUD, menus, overlays | 🟡 | All player-facing UI is UI Toolkit. Leftover uGUI stays on disk until the cutover is finished | [UI and HUD](UI-and-HUD) |
| Genesis Studio | ✅ | Unified editor window for tuning profiles (player, world, combat, crafting, UI, audio, building) | [Genesis Studio](Genesis-Studio) |
| Save / load | ✅ | 10 slots including Continue, 2 autosaves, screenshot previews, versioned saves | [Save System](Save-System) |
| Object and VFX pooling | ✅ | Shared pool manager. Combat hit VFX, footstep dust and one-shot effects are pooled | [Weapons and Ammo](Weapons-and-Ammo#vfx-and-pooling) |
| The World Engine: GameState / WorldState / Directors / Validation | 🟡 | Run 1 structure on disk (read APIs, stub directors, smoke tests) | [GDD Summary](GDD-Summary#the-world-engine) |
| Communications runtime (radio, templates) | 🔵 | Rule-based radio/comms queue and HUD | [Roadmap](Roadmap) |
| World seed persistence | 🔵 | Deterministic world and Echo generation saved in the save file | [Roadmap](Roadmap) |
| HDRP rendering, DLSS, quality tiers | ✅ | Unity 6 HDRP, DLSS settings, platform graphics profiles | [UI and HUD](UI-and-HUD#settings) |

## Where docs and code differ

- **Building:** the Building System Scope Plan (Sep 24) says there's no build hotbar, component library or Building Studio on disk. All three shipped Sep 25–28. The plan also treats Stone as the only live tier, but the code has **Stone, Iron and Silicate** styles.
- **Save version:** GDD Appendix B mentions save data **v17**. The code is at **v23**.
- **Navigation:** the GDD says "no NavMesh". A couple of legacy NavMesh safety/cleanup helpers are still in the code.
- **Terrain:** GDD Appendix B calls the prototype "flat terrain". Since late August the project streams terrain tiles with Io texture sets. It still isn't the designed seven-biome world.
- **Platforms:** the GDD says PC + PS5/Xbox. `System_Requirements.md` adds macOS.

---

*Sources: code inventory of `Assets/_Project/Scripts`, `Assets/_Project/Features`, `Assets/_Project/Editor`, `Assets/UI Toolkit`; git log Jun 25 – Sep 28, 2026; GDD 5.0 Appendix B; `World_Engine_Disk_Status.md`.*
