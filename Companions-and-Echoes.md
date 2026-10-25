# Companions and Echoes

**Status:** ✅ Companions, roster, trio and Echoes shipped · 🔵 Base-22 simulation, combat-plan companion roles and multiplayer party planned

> Looking for the planned **combat** companion design (roles, buffs, commands, bond)? See the manual chapters [Companions](Companions) and [Party and Co-op](Party-and-Co-op), and the [Combat Plan](Combat-Plan).

## The roster (design lock)

- Up to **25 companions**: about 12–13 **workers** (a labour pool with a shared Strain meter) and about 12–13 **skilled** companions (named and upgradable).
- **Trio:** three skilled companions go on surface expeditions with you. You can **switch** who fills the three slots. Trio members face oxygen, all four pressures and surface threats.
- **Base:** up to **22 companions** stay at the base camp. Routine surface hazards don't affect them, but sulfur storms, Resonance Supercells, building damage and Strain do. Building damage **injures, never kills**.
- **Starting crew:** Kade lands on Io with **2 companions**, the two survivors of the Mars escape. You start with **0 AC, level 1 and no inventory**.
- **New companions:** no other companions are available until you find **Neural Echoes** and restore them from ethereal back to corporeal form (see below).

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
- **Old starter screen:** the starter-companion pick screen from earlier builds is a **retired leftover**. The design start is Kade plus his two companions.
- **Editor tools:** companion prefab generator and tool window, class profiles, and a companion catalogue in [Genesis Studio](Genesis-Studio).

## Neural Echoes

**Neural Echoes** are imprints of failed Io expeditions and earlier inhabitants. You find them in an **ethereal** form and restore them to **corporeal** form. Apart from Kade's two starting companions, that's the only way to gain companions.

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

*Sources: GDD 5.0 A3, A4, A5, A8, Appendix B; design answers (Sep 30, 2026); code `Scripts/Companions/*`, `Scripts/Pioneers/*`, `Scripts/Echoes/*`; git log Jun 30 – Sep 13, 2026; `DMG_Combat_Plan_v2.md` §24–25.*

## Companions (Combat Player Manual)

_Merged from the former [Companions](Companions) page on Oct 25, 2026._


You don't have to fight alone. Up to **three companions**, the **Pioneers**, can join your party. They think the same way enemies do (they see, hear, remember and have personalities), except they're on your side.

### Roles and party buffs

Each companion has a **role** that gives your whole party a buff. The same buff **doesn't stack twice**, so two Medics won't double your regen.

| Role | Party buff | What they bring |
|---|---|---|
| **Tactician** | **+10% party damage** | **Marks weak points** |
| **Medic** | **Health regeneration** | **Revives** downed allies |
| **Tank** | **+15% poise** | **Draws enemy attention** |
| **Infiltrator** | **+20% backstab/crit** | **Quieter movement** |
| **Engineer** | **+15% power/plasma regen** | **Deploys a turret** |
| **Marksman** | **Weak-point damage** | **Highlights targets at long range** |

These numbers are starting examples and may change.

### The cost of company

- **Every companion adds noise.** A full party is harder to hide.
- **Clashing personalities** (say, a Reckless companion with a Cautious one) cost a little effectiveness **until their bond grows**.
- Companions **draw from shared ammo and plasma**.

### Giving commands

Use the **command radial / D-Pad**:

| Command | What it does |
|---|---|
| **Follow** | Stay with you |
| **Hold** | Stay put |
| **Attack my target** | Focus whoever you're fighting |
| **Fall back** | Retreat to safety |
| **Use ability** | Trigger their role ability |

Each companion will also get **one unique signature action** later.

### Downed, not dead

Companions who take too much damage are **downed, not dead**. **You or a Medic** can revive them. They **only die if left down too long**, so get to them quickly.

### Bond

Fighting side by side raises a companion's **bond level**. Higher bond unlocks **stronger buffs** and **combo moves**, like your **Tank staggering an enemy so you can finish it**. Later, companions may even help build **Momentum toward team finishers**.

### They play fair

Companions share the fight the same way enemies do: they take turns attacking alongside you rather than swarming, so a party makes fights smarter, not just bigger.

> **Tip:** Tank + Medic + Tactician is a forgiving first party. The Tank holds attention, the Medic keeps everyone up, and the Tactician marks weak points for your Laser.

---

[← Weapon Upgrades](Weapon-Upgrades) · [Home](Home) · [Party and Co-op →](Party-and-Co-op)
