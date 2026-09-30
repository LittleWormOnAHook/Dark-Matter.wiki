# Genesis Studio

**Status:** ✅ Shipped Sep 11, 2026 and growing with every system

**Genesis Studio** is the project's unified editor window for tuning. It pulls the game's data profiles into one place with themed tabs, so systems can be tweaked without code changes. That follows the GDD rule *"data-driven before hard-coded."*

Open it from the Unity menu under **Tools → Dark Matter Genesis**. Building Studio opens from `Tools → Dark Matter Genesis → Buildings → Building Studio`.

## What it covers

The sections below come from the Studio's registry. The grouping is approximate.

| Area | Sections |
|------|----------|
| **Player** | Player Systems · Walk / Run / Sprint · Climb · Dash · Jetpack · Jump/Landing · Footsteps · Camera · Controls / Bindings · Stats & Pools |
| **Survival and world** | Survival · Exposure Zones · Io Clock · Map Calibration · Terrain Layer Render · Sliding Doors · Scanner Highlight |
| **Combat** | Ammo Creator · Ammo FX · Hit Catalog · Loadouts & AI |
| **Crafting and items** | Crafting Item · Blueprint Registry · Pickup Items |
| **Companions** | Companion Editor · Class Profiles · Companion systems |
| **Vendors** | Vendor Stock · Vendor Buy Logs |
| **UI and audio** | UI Studio · Skill Tree Lines · Game Audio |
| **Building (Building Studio)** | Library (style tabs) · Placement · Snap & Grid · Preview Ghosts · Creation Effects (including force fields) · Doors · Built Tints |

## How it's used

- Profiles are **ScriptableObject** assets, and the Studio edits them in place. Play-mode edits persist through the project's play-mode save tooling where that's enabled.
- **Every building change** (placement, doors, ghosts, snapping) has to be mirrored in the building profile, Building Studio and the Genesis Studio Building subtabs. This is a project rule.
- Extra editor tools sit next to the Studio: creature manager, companion prefab tool, weapon/ammo creators, Resource Manager, UI Studio / layout editor, vendor scene menus, terrain and world bakers.

## Planned growth

The [Combat Plan](Combat-Plan) grows the Studio every phase. It adds profiles for AI (archetype, personality, perception, memory), combat (damage, poise, attack tokens), elements, Momentum/finishers/Overdrive, Sick Stick triggers, the skill tree, body damage, companions (roles, buffs, bond), encounters and difficulty. The rule: *"All numbers are starting values exposed in Genesis Studio, never hardcoded."*

---

*Sources: `Assets/_Project/Editor/GenesisStudio/*` (GenesisStudioWindow, DMStudioRegistry and panels), `Editor/Building/DMBuildingStudioWindow`; `AGENTS.md`; git log Sep 11 – Sep 28, 2026; `DMG_Combat_Plan_v2.md` §26.*
