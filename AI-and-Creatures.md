# AI and Creatures

**Status:** ✅ Enemy AI, creatures, death/loot shipped · 🟡 Surface encounter tables and pets in progress · 🔵 Unified AI brain and Combat Director planned ([Combat Plan](Combat-Plan))

> **Gameplay AI is authored logic:** directors, finite-state behaviour and ScriptableObject profiles. There are no in-game language models in the product (GDD 5.0 lock).

## Threat categories (design)

Io's surface threats fall into three encounter categories: **Alien**, **Lifeform** and **Android**.

- **Alien life forms:** native Io fauna that escalate by biome and Resonance.
- **AI androids:** hostile or corrupted machines left behind by earlier expeditions.

The Io world plan also calls for humanoid survivors of earlier expeditions, small ground machines and flying fauna (see [World and Setting](World-and-Setting)).

## Humanoid enemies (shipped)

- An **enemy AI controller** with states, threat tracking, combat positioning and movement, bridged into Invector for animation, weapons, damage and ragdolls.
- **Senses** and **noise events**, threat source resolution, and weapon aim IK.
- **Spawners and spawn points**, an enemy registry, and **combat zones** that cap how many humanoids are active near the player.
- A **humanoid performance controller**.
- **Death sequence** (Jul 6): ragdoll, **disintegration**, an **instanced loot bag** and a timed respawn. Kills feed XP and achievements.
- Companions and enemies space themselves properly in fights (Jul 5).

## Surface encounters

🟡 **Surface encounter zones** (Jul 24): when you enter an expedition region, threats spawn at zone anchors from **weighted random encounter tables**. Many then patrol linked routes (loop or ping-pong). The first biome table (Sulfur Plains) includes the Sulfur Hound as a Lifeform entry. **Still to come:** per-biome tables and the Experience danger-budget director.

## Creatures

✅ **DMI creatures** (Aug 1) are built on Malbers Animations with Genesis "DMI" brain profiles: chance-weighted decisions, threat and melee-range checks, view checks, and special tasks.

- **Sulfur Hound:** the prototype creature on disk. It has a **sulfur spit** ranged attack.
- Editor tooling includes a **Creature Manager** window, prefab builder, auto-reskin, animator factory and world wiring.
- Creatures damage companions as well as the player (Aug 17).
- The design roster (`Io_Biome_Ecology_Roster.md`) lists roughly 40 named organisms across the biomes and underground. Most aren't built yet.

## Pets

🟡 A **Pet Manager** (Aug 1) with pet definitions, a catalogue, taming state and progress, adoptable world pets, melee/ranged pet attacks, a **Pets** journal tab and a pet toolbar slot.

**Design target:** fold pets into the companion trio presentation (one active pet, UI in the Companions tab). The Io world plan calls for **12 core pets plus 4 vanity pets**, with more via DLC.

## Planned: unified AI (combat plan v2)

One modular brain for enemies, elites, bosses, creatures, androids and companions, assembled from data. It includes archetypes, personalities, tactical traits, perception with an awareness meter, a **Combat Director** with attack tokens and group morale, lightweight combat memory, simulation levels L0–L3, factions and emergent encounters. See [Combat Plan](Combat-Plan) and the manual chapters [Reading Your Enemies](Reading-Enemies) and [Enemies and Factions](Enemies-and-Factions).

---

*Sources: code `Scripts/AI/*`, `Scripts/Creatures/*`, `Scripts/Pet/*`, `Editor/Creatures/*`; `World_Engine_Disk_Status.md`; GDD 5.0 A2, Appendix B; `Io_World_Content_Executive_Summary.md`; `DMG_Combat_Plan_v2.md`.*
