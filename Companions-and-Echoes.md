# Companions and Echoes

**Status:** ✅ Companions, roster, trio and Echoes shipped · 🔵 Base-22 simulation, combat-plan companion roles and multiplayer party planned

> Looking for the planned **combat** companion design (roles, buffs, commands, bond)? See the manual chapters [Companions](Companions) and [Party and Co-op](Party-and-Co-op), and the [Combat Plan](Combat-Plan).

## The roster (design lock)

- Up to **25 companions**: about 12–13 **workers** (a labour pool with a shared Strain meter) and about 12–13 **skilled** companions (named and upgradable).
- **Trio:** three skilled companions go on surface expeditions with you. You can **switch** who fills the three slots. Trio members face oxygen, all four pressures and surface threats.
- **Base:** up to **22 companions** stay at the base camp. Routine surface hazards don't affect them, but sulfur storms, Resonance Supercells, building damage and Strain do. Building damage **injures, never kills**.
- **Starter:** you start with **0 AC and no inventory**. A new game still loads **1 starter skilled companion** (not bought with AC).

## Classes

These are the locked class names. Ability kits are still being prototyped.

| Class | Role anchor |
|-------|-------------|
| Architect Engineer | Shields, drones, portable habitat |
| Science Specialist | Scans, inoculation support, lab tie-ins |
| Combat Tactician | Draws aggro, combat focus |
| Infiltrator Scout | Reveals terrain and Echo signals |
| Med Tech | Field triage, expedition heals, injury recovery |
| Logistics Officer | Quartermaster, supply routes, storage/vendor throughput (base) |
| Salvage Engineer | Building upkeep, salvage, repairs (base) |
| Communications Officer | Probe uplink, relay traffic, Echo signal routing (base) |

Prototype kits exist for **Med Tech** (Field Triage, Injury Stabilize), **Logistics Officer**, **Salvage Engineer** and **Communications Officer**. Base-role classes give bonuses when assigned to matching buildings through [Building Control Panels](Building-System#building-control-panels).

## What's in the build

- **Companion AI:** follow (riding a follow slot so walking doesn't stutter, Sep 13), idle and ambient behaviour, senses and threat sensor, combat with coordination, class abilities, and Invector bridges for motor, combat, damage and loadout.
- **Health and injury:** companion health HUD, an injury handler and Science Lab recovery.
- **Roster and trio UI:** roster panel with drag and drop into trio slots, detailed view and circular portraits. There's also an expedition command input.
- **Group buffs:** a companion buff registry and group buff service.
- **Editor tools:** companion prefab generator and tool window, class profiles, and a companion catalogue in [Genesis Studio](Genesis-Studio).

## Neural Echoes

**Neural Echoes** are imprints of failed Io expeditions and earlier inhabitants. You **rescue and bring them back**. Hiring from a shop menu isn't the main way to get them.

- ✅ **Procedural generation:** name format *[Io Prefix] [Core Name] [Designation]*, plus class, stats, abilities, a backstory fragment, a material tint and modular attachments.
- ✅ Echo **world entities**, an **Echo signal** registry and spawner, a rescue reveal UI, an **Echoes** journal tab, and an **Echo chronicle** that records events and survives save/load.
- Failing a rescue can lose an Echo **permanently**. Progression is local to your roster and save. There's no trading.
- **Design:** Echo signals are scheduled by the ExperienceDirector using biome weights, not fixed spawns.

## Planned

- **Base-22 aggregate simulation:** Command Center rooms, storm shelter, injury and healing loop.
- **Pet fold** into the companion trio presentation.
- **Combat plan companions (phase 11):** companions use the same AI brain as enemies, with roles (Tactician, Infiltrator, Medic, Tank, Engineer, Marksman), party buffs and debuffs, radial/D-Pad commands, downed-not-dead with revives, and **bond levels**.
- **Multiplayer DLC:** a party is a list of **slots**, and each slot holds a companion or a human player, **up to 3 party members**. Only the slot-based design exists now. **No networking** yet.

---

*Sources: GDD 5.0 A3, A4, A5, Appendix B; code `Scripts/Companions/*`, `Scripts/Pioneers/*`, `Scripts/Echoes/*`; git log Jun 30 – Sep 13, 2026; `DMG_Combat_Plan_v2.md` §24–25.*
