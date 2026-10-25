# Combat Plan (Planned)

> **Updated Oct 25, 2026.** The authoritative plan is `Assets/_Project/Documentation/Design/Combat/DMG_Combat_Plan_v2.md` (**v2.4**: Phase 3 accepted, Phase 4 Combat Director next). Editor tuning for every combat tab (Combat Core, Ranged, Hit Marks, Carve, AI & awareness, Director & tokens, Enemy Types) is in [Dev Manual: Combat](Dev-Manual-03-Combat).


**Status:** 🔵 **Planned, not built yet.** Master Plan v2, dated Sep 29, 2026. Every number is a starting value that will be exposed in [Genesis Studio](Genesis-Studio).

The plan describes one modular, data-driven framework for combat, AI, companions and encounters. It covers enemies, elites, bosses, creatures, androids, companions and later multiplayer party members.

> Design question: *"How many different experiences can the player have from the same systems?"*, not *"How many enemy types can we make?"*
>
> **Combat that creates stories, not damage numbers.**

For the player-facing version, read the **Combat Player Manual**, starting at [About This Manual](About-This-Manual). For what's in the game **today**, see [Weapons and Ammo](Weapons-and-Ammo) and [AI and Creatures](AI-and-Creatures).

## Key ideas

| Idea | In short | Manual chapter |
|------|----------|----------------|
| **Composition over inheritance** | An enemy is Body + Brain + Archetype + Personality + Equipment + Abilities + Perception + Objective + Faction + Reactions | [Reading Your Enemies](Reading-Enemies) |
| **Utility-scored AI brain** | Every action gets a score from archetype, personality, traits, memory and Director permission | [Reading Your Enemies](Reading-Enemies) |
| **Awareness and noise** | Unaware → Suspicious → Alert → Combat, with last known position and searching | [Environment, Stealth and Noise](Environment-and-Stealth) |
| **Combat Director** | Attack tokens so enemies don't all attack at once, flanking and group morale | [Combat Basics](Combat-Basics) |
| **Poise, parry, dodge** | Stagger at zero poise, a parry window, dodge invulnerability frames | [Combat Basics](Combat-Basics) |
| **Momentum and Overdrive** | A three-segment meter spent on a finisher, a special move or Overdrive | [Momentum and Overdrive](Momentum-and-Overdrive) |
| **Finishers** | A unique gold/white "dark matter" sigil signal, with data-driven finisher selection | [Finishers](Finishers) |
| **Sick Stick** | The signature stun: the target bends over and pukes | [The Sick Stick](Sick-Stick) |
| **Weapons** | Knife, Sword, Baton, Sick Stick. Ranged weapons share the same interface | [Weapons](Weapons) |
| **Elements** | Plasma, Cryo, Energy, Laser, Ion, plus combos (Cryo then Energy first) | [Elements and Combos](Elements) |
| **Body damage** | Functional body parts and pre-split dismemberment on one enemy first | [Body Damage](Body-Damage) |
| **Skill tree** | Blade, Control, Marksman, Survival, plus Elemental Mastery | [Skill Tree](Skill-Tree) |
| **Weapon upgrades** | Mk I–V universal tracks plus element tracks | [Weapon Upgrades](Weapon-Upgrades) |
| **Companions** | Same brain as enemies. Roles, buffs, commands, downed-not-dead, bond | [Companions](Companions) |
| **Party** | Slot-based party, up to 3 members, ready for multiplayer DLC | [Party and Co-op](Party-and-Co-op) |
| **Factions and encounters** | Emergent encounters, escalation, survivor memory | [Enemies and Factions](Enemies-and-Factions) |

## The 16 phases

1. **Audit:** architecture and dependency maps, enemy/weapon/animation inventory, decide what to reuse or replace, and the Invector decision.
2. **Core combat:** damage profiles, weapon and element interfaces, hit detection, poise and stamina, a status framework, and a **combat sandbox scene**.
3. **Unified brain:** utility scoring, archetypes, personality, traits, perception and states. Migrate one enemy.
4. **Combat Director:** tokens, coordination, flanking, intensity, morale.
5. **Plasma sword template.** Start the Blade and Survival skill branches.
6. **Momentum meter and finishers.**
7. **Sick Stick signature.**
8. **Special moves and Overdrive.**
9. **Remaining elements** (Cryo, Energy, Laser, Ion), the Cryo-to-Energy combo, and Elemental Mastery.
10. **Body damage and dismemberment** on one enemy, plus element-specific finishers.
11. **Companions:** roles, buffs and debuffs, commands, downed/revive, bond, slot-based party.
12. **Remaining skill branches** (Control, Marksman) and ranged polish.
13. **Environment and noise escalation.**
14. **Combat memory.**
15. **Encounters:** authored definitions, faction battles, noise escalation chains, world events, survivor memory.
16. **Studio completion and performance pass.**

## Rules the plan follows

- Audit first, and never delete working systems during the audit. Every replacement documents the old system, the problem, the replacement, its dependencies, migration steps and rollback.
- Build the smallest working version first: one enemy, one weapon pipeline.
- Performance: tick-based AI, a shared perception budget, pooling, and simulation levels L0–L3 by distance. Test at 1, 10, 25 and 50 enemies.
- Gameplay AI stays authored logic, with no language models (GDD 5.0 lock).

---

*Source: `DMG_Combat_Plan_v2.md` (Master Plan v2, Sep 29, 2026) and the existing Combat Player Manual chapters on this wiki.*
