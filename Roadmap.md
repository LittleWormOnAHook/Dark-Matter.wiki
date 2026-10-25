# Roadmap

> **Updated Oct 25, 2026.** Shipped since Sep 30 (editor and tech): Sky & Orbit (night sky, aurora, eclipse shadows, sky sliders); Realtime Indirect lighting polish; Rock Blend fade, shadow lift and base AO suppression; hit marks and blood FX variants; carve tooling; the Combat Director and engagement profiles; menu roots unified under `Tools/Dark Matter Genesis/`; the [Dev Manual](Dev-Manual-00-Index). Next: Dev Manual pass 2 (Survival, Player, Companions, Crafting, UI, Building, Audio, Rendering).


Dates are approximate and come from the project's git history on branch `cursor/wip-clean-20260919` (latest commit Sep 28, 2026; working tree scanned Sep 30, 2026). Future items have no dates. **No release date has been set (TBD).**

## ✅ Shipped

### June – early July 2026: foundations
- Game design document added to the repo (Jun 25).
- Companion systems, expedition HUD and UI polish (Jun 30).
- Ranged weapons rework: pose modes, hip fire (Jul 3).
- Invector player combat integrated with the project's own systems (Jul 4).
- Companion and enemy combat AI (Jul 5).
- Enemy death sequence: ragdoll, disintegration, loot, timed respawn (Jul 6).

### Mid – late July 2026: Genesis identity and World Engine spine
- Object pooling system (Jul 19). WebGL dropped as a target.
- **GDD 5.0** and the rebrand to **Dark Matter: Genesis** (Jul 21).
- **World Engine Run 1:** GameState, WorldState, Directors and Validation modules with smoke tests (Jul 22).
- New companion classes: Med Tech, Logistics Officer, Salvage Engineer, Communications Officer (Jul 22).
- Camera shake system, compass HUD (Jul 23).
- Weapon base stats with accuracy, recoil and marksman skills (Jul 24).
- **Surface encounter zones** with random spawns and patrol routes (Jul 24).
- Io weather design lock (A2b), plus the biome and underground design plans (Jul 24).
- Laser mining combat stack (Jul 25).
- Expandable inventory, topology scanner, persistent fog of war, scan-gated map discovery, ancient cache loot (Jul 26).

### August 2026: creatures, HDRP and traversal
- **DMI creatures**, Pet Manager, path patrols (Aug 1). Loading overlay (Aug 1).
- Mining harvest items and Resource Manager. Io plan map art (Aug 2).
- Journal Blueprints library and station crafting (Aug 6). Drill proximity doors (Aug 8).
- Hex skill tree (Aug 13).
- **HDRP migration** of the whole project (Aug 14).
- PPT NPC directions Phase 1, Controls reference panel, minimap zoom, per-ammo recoil, level gates (Aug 14–15).
- Deployable shelter, hand-built item icons (Aug 17). Scan cone, instanced loot bags (Aug 19).
- **Terrain streaming** with impostors (Aug 23–26). Reflection-probe LOD (Aug 27).
- Dash, hero landing, jetpack audio (Aug 28–29). **Free-cling climbing** (Aug 30).
- **HUD, Journal and overlays converted to UI Toolkit** (Aug 31).

### September 2026: polish, tools and building
- UI Toolkit menus and settings (Sep 1).
- Skill tree depth progression: 5 ranks, level bands (Sep 4).
- **Hot Cross** hotbar and dev panel (Sep 5–7). Climb mantle/grab, jetpack fuel UX (Sep 6).
- Performance passes (Sep 7, 13, 15). Minimap aggro markers (Sep 9).
- **Genesis Studio** (Sep 11). Three-tier walk/jog/sprint gaits (Sep 11).
- Ammo profiles drive fire rate, burst and recoil. Hot Cross loaded-ammo readout (Sep 12).
- Io terrain texture packs, camera Studio tab. Companion walk fix (Sep 13).
- Jump and landing fixes, retry-at-death-spot fix, combat VFX pool (Sep 19).
- Controller fix pack. **Io clock, AC vendors, camp storage crate, shop UI** (Sep 20).
- Gameplay AI locked to authored logic (Sep 22).
- **Building system:**
  - Hold-B stone build mode with snapping and a UI Toolkit hotbar, Left Alt + scroll rotate (Sep 25).
  - Death and level-up screens moved to UI Toolkit (Sep 25).
  - Style libraries (Stone / Iron / Silicate), saving built pieces, 24 new kit pieces, double doors, 8 m gates, half foundations (Sep 26).
  - **Force field doors**, **generator and base power**, **Build Hub zone**, moving equipment, powered lights, ramps (Sep 26–27).
  - **8-piece mesh upgrade** for all styles, multi-material slots, finishes on Right Alt (Sep 28).
  - By Sep 28: hold-to-build bar, hold-to-destroy with refund, force field door / double door / hatch variants (exact dates TBD).
- **Docs sync (Sep 30):** the project's GDD 5.0 Appendix B (plus a new B6 status section), Game Summary, Game Breakdown, Building scope plan and tickets, and README now match the build.

## 🟡 In progress

- **UI Toolkit cutover:** removing leftover uGUI and legacy currency naming.
- **Platforms and controllers:** PC and Mac come first; gamepad works on PC. Xbox and PlayStation come later.
- **Building system:** more pieces and tuning. Building Control Panel Craft/Changes tabs are lighter than designed. Material skill gates are TBD. Tickets: 6 done, 11 in progress, 24 backlog (Sep 30).
- **Weather:** the crisis HUD and a debug phase command exist. The live WeatherDirector storm scheduler isn't finished.
- **Surface encounters:** per-biome tables and the danger-budget director.
- **Pets:** folding pets into the companion trio presentation.
- **Genesis Studio:** grows with every system.
- **Performance:** ongoing Profiler passes on target hardware.

## 🔵 Planned / future

### Combat, AI and companions (Combat Plan v2)
All **16 phases** of the [Combat Plan](Combat-Plan): audit → core combat and sandbox → unified AI brain → Combat Director → Plasma sword template → Momentum and finishers → Sick Stick → specials and Overdrive → remaining elements → body damage and dismemberment → **companions** (roles, buffs, commands, revive, bond) → remaining skill branches → environment and noise → combat memory → encounters and factions → Studio completion and performance.

### Multiplayer DLC
- A **slot-based party of up to 3 members**. Each slot holds a companion or a human player. Combat goes through data and events so it can be networked later. No networking now.

### Building
- **Force field Pentashield upgrade** (details TBD).
- Blueprint learning from wrecks, map pickups and quests. Full materialization (ghost first, resources drain during the hold, "un-dissolve" effect). A short build bar already ships.
- More tiers (Steel, Amalgam), skill gates and in-place tier upgrades.
- Complete-structure kits and vital machines. Key facilities (Command Center, Purification Hub, Medical Facility, Science Labs and more). Attachment modules.

### World Engine and living world (GDD B4 priority order)
1. Internal **Communications** (rule-based radio queue, HUD, templates).
2. **Persistent generated world:** world seed in saves, deterministic Echo generation.
3. **Living-world slice:** WeatherDirector storm schedule, simulation incidents, facility pause.
4. **Command Center** aggregate simulation, with an injury and heal loop for up to 22 companions.
5. Fold pets into the companion trio.
6. Materialization pipeline, with Building Control wired to real facilities.
7. The dormant-machine / **Memory Core** storyline and the first **Resonance Events**.
8. **Io biome pass** and console polish.

### Io world content (phases W0–W8)
W0 data schemas → W1 main map shell → W2 first regions (B6/B1/B2) and first pets → W3 heat/ash biomes → W4 polar biome and night cycle → W5 underground strata 1–3 → W6 late-game ruins, vaults and full pet roster → W7 director polish → W8 vehicles (Io Buggy), console and DLC hooks.

### Other
- **Xbox and PlayStation** versions (after PC and Mac).
- **Rebreather:** the mask comes off automatically in some areas (oxygen is needed in most). Planned as script plus VFX and audio; no model work yet.
- **Starting state before release:** reset the code's testing values (200 AC, level 5, starting items) to 0 AC, level 1 and no inventory, and start Kade with his 2 companions instead of the old starter-companion screen.
- A second map for underground passages.
- Equippable environmental suit gear.
- Purification Hub depth (Saturation and Strain).

---

*Sources: git log Jun 25 – Sep 28, 2026 (`git log --oneline`); working-tree scan Sep 30, 2026; GDD 5.0 Appendix B (B1–B6); `World_Engine_Disk_Status.md`; `Io_World_Content_Executive_Summary.md`; `DMG_Building_System_Scope_Plan.md`; `DMG_Combat_Plan_v2.md`. The Pentashield item was added at the developer's direction (it isn't in the docs or code yet).*
