# Save System

**Status:** ✅ Shipped · 🔵 World-seed persistence and combat-plan save data planned

## Slots

| Slot | Purpose |
|------|---------|
| **Continue** (slot 0) | The active expedition. Used by *Continue* on the main menu |
| **Save slots** | 10 slots in total (slot 0 is Continue) |
| **Autosave** × 2 | Two autosave slots |

- Each slot can store a **screenshot preview**, shown on the Save Slots screen.
- "Newest save" is picked across autosave and manual slots.
- A separate **live-session snapshot** is used when you apply settings, so graphics changes don't overwrite your real saves.

## What's saved (current build)

From the fields in `GameSaveData` and the build/storage save helpers:

- **Player:** position, vitals (health, energy, stamina, oxygen) and exposure levels (thermal, radiation, sulfur, volcano)
- **Inventory:** slots, unlocked rows, hotbar/toolbar selection, active weapon and whether it's drawn
- **Progression:** level, XP, skill points, allocated skills and ranks, one-time XP claims, achievements
- **Knowledge:** quest progress, discovered recipes and pending recipe scrolls, scanned discoveries, identified resources, NPC-directions keywords, **map fog of war**
- **People:** **Aether Credits**, an old starter-companion field (a retired leftover), skilled companions and workers, expedition **trio**, base aggregate state, **Echo chronicle**
- **Pets:** owned pets, toolbar pet, taming progress
- **Base and vehicles:** **Building Control Panel** operations (assigned companions, production queues), vehicles (fuel, shield, health), power generators
- **Placed build pieces** (Sep 26): piece type and pose, surface items, generator fuel and on/off state, Build Hub level and zone anchor
- **Storage crate** contents (per crate)
- **Io clock** (day, hour, minute)

Saves are versioned. The code is at **save version 23**. The GDD's Appendix B was corrected from v17 to v23 on Sep 30, 2026.

## Planned

- **World seed and WorldState fields** in the save file, for deterministic generation of the world and Echoes (World Engine Run 3).
- From the [Combat Plan](Combat-Plan): enemy state where needed, objectives, faction and encounter state, persistent damage, a list of known survivors, the skill tree, bond levels and the companion roster. Temporary combat memory and Momentum don't persist. The save version gets bumped, and current saves keep loading.

---

*Sources: code `GameSaveSystem` (SlotCount 10, ContinueSlotIndex 0, AutosaveSlotCount 2, CurrentSaveVersion 23), `GameSaveData`, `DMBuildingSaveRuntime`, `DMStorageCrateSave`, `DMGameAutosave`; GDD 5.0 Appendix B; `DMG_Combat_Plan_v2.md` §29.*
