# GDD Summary

A condensed, **spoiler-light** summary of the project's single authoritative design document: **Studio Master GDD 5.0** (`Assets/_Project/GAME_DESIGN_DOCUMENT_5.0.txt`, "Production Bible", status refresh Sep 30, 2026). Story-critical details from the GDD are left out on purpose.

## 1. Product identity

*Dark Matter: Genesis* is a **companion-driven survival RPG**, and a **story-driven sci-fi RPG with a base camp**, set on Jupiter's moon **Io** in **2160**. You play **Kade**, leading humanity's push to prove a future there. You manage oxygen and environmental pressures, plus dynamic Io weather, alien life forms and AI androids. You gather, craft, fight on the surface and grow a base camp of up to **22 companions**, while a switchable **trio** runs expeditions with you. You rescue procedural **Neural Echoes**, spend **Aether Credits** at vendors and run major structures through in-world **Building Control Panels**. Long-term progress ties to a dormant machine and the **Memory Cores** that trigger **Resonance Events**: short, world-changing story beats. The emotional arc takes Kade from **survivor → explorer → leader → founder**.

**Dark Matter (The World Engine)** is the reusable framework. **Dark Matter: Genesis** is its first game.

> **Player-facing wording:** use "base camp", not "colony".

## 2. Vision (Chapter 1)

- **Mission:** a premium single-player game with AAA-level emotional depth, visual quality and systemic complexity, made achievable for a solo developer through disciplined engineering, procedural systems and AI-assisted production.
- *"Survival is the foundation. Discovery is the reward. Leadership is the challenge. Legacy is the destination."*
- **North Star:** the player should always feel that their decisions shape the future of humanity.
- **Four reasons for any mechanic:** Wonder, Responsibility, Mastery, Hope.
- **Solo AAA:** reusable before bespoke, procedural before repetitive, data-driven before hard-coded, polish before expansion, finished before replaced.
- **AI is a production multiplier, not a gameplay feature.** Creative ownership stays with the developer.
- **Success:** players call it immersive, atmospheric, intelligent, rewarding, memorable and highly replayable. Not "large".

## 3. Player experience (Chapter 2)

- **Fantasy:** Kade isn't a hero sent to save the world. Kade is humanity's first commander on Io.
- **Emotional phases:** "I don't think we'll survive" → "We might actually do this" → "These people depend on me" → "We've built something incredible" → "What legacy will I leave?"
- **Core loop:** Prepare → Plan → Explore → Discover → Recover → Return → Analyze → Build → Expand → Repeat.
- **Rule:** never force one activity. The systems build momentum instead of relying on artificial objectives.

## 4. The world of Io (Chapter 3)

Io is the antagonist, the mystery and the most important character. It's constantly unstable and run by connected systems (geology, weather, Resonance, wildlife, ancient technology). Every biome needs its own look, survival challenge, economy, storytelling and gameplay. Previous expeditions leave evidence behind. Design packages cover the underground, biome exploration, the ecology roster and the world content phases. See [World and Setting](World-and-Setting).

## 5. Pillars (Chapter 4)

1. Explore the Unknown · 2. Build a Living Base Camp · 3. Scientific Discovery · 4. Meaningful Leadership · 5. Emergent Stories

## 6. Production strategy (Chapter 5)

The 80/20 rule, reusable system hierarchy (one interaction system, one inventory, one status-effect system, one quest framework), AI-first development (clear interfaces, small testable classes, data-driven config, strong docs, editor tools), and the **"fun per month"** filter.

## 7. Locks

| Area | Lock |
|------|------|
| **Platforms** | PC and Mac first (keyboard and mouse, optional gamepad). Xbox and PlayStation later, with gamepad-first parity. No mobile |
| **Economy** | Aether Credits (AC) only. Player starts with 0 AC and no inventory. Optional in-app purchases later would be AC only. |
| **Start** | Level 1, 0 AC, no inventory. The code's current start values (200 AC, level 5, starting items) are testing values, to be reset before release |
| **Tech** | Unity 6 + **HDRP**. **No NavMesh** (a few legacy helper scripts are unused leftovers). Aggregate base simulation. **UI Toolkit** for all player-facing UI |
| **Art** | Full-scale AAA, semi-high-definition art. Modular pieces with attachments and material swaps where useful. |
| **Survival** | Oxygen is needed in most areas. In some areas Kade's Rebreather mask comes off automatically (script and effects only for now). Four pressures: Radiation, Cold/Heat (**one thermal meter**), Volcano, Sulfur |
| **Weather (A2b)** | 10 events. Only a **Sulfur Storm** or **Resonance Supercell** fully pauses the base |
| **Threats** | Alien life forms and AI androids. Weighted random surface encounters with patrol routes |
| **Roster** | Kade lands with 2 companions (the Mars survivors); every other companion is a restored Echo. Up to 25: about 12–13 workers, about 12–13 skilled. Trio of 3 on expeditions, up to 22 at base |
| **Base** | Building damage **injures, never kills** base companions |
| **Echoes** | Found in ethereal form and restored to corporeal form; the only source of companions beyond the starting two. Procedurally generated. Can be lost permanently. Local save only, no trading |
| **Classes** | Architect Engineer, Science Specialist, Combat Tactician, Infiltrator Scout, Med Tech, Logistics Officer, Salvage Engineer, Communications Officer |
| **Weapons** | Each weapon owns its base stats. Category skills apply to all weapons of a type. Ammo changes ballistics, VFX and status only |
| **Buildings** | Lite Building for the base camp now, full materialization later. **Building Control Panels:** Overview / Companions / Production / Craft / Changes. Journal Craft is the recipe library only |
| **Journal** | Inventory, Map, Companions/Echoes, Skills, Craft, Recipes |
| **HUD** | Oxygen, four exposure indicators, weather alert, threat awareness, AC, base status, hotbar/toolbar |
| **AI** | Gameplay AI is authored logic. **No in-game language models** |

**Open questions** (from the GDD): terrain strategy and polish for Science Specialist and Med Tech kits.

## 8. Progress (Appendix B, refreshed Sep 30, 2026)

The GDD's Appendix B was synced to the build on Sep 30, 2026 and gained a **B6 "Implementation Status"** section with Shipped / In progress / Planned lists.

- **Done (B1):** third-person movement and combat, melee and ranged projectile pipeline, enemy AI with death/loot/respawn, survival stats, exposure zones and HUD, inventory/hotbar/toolbar, crafting, journal/map/quests, save/load, AC economy, roster and trio, companions, Echoes, hovercraft, Building Control Panel shell, main menu, HDRP, no NavMesh. **Newly listed:** the building system (Hold-B build mode, UI Toolkit build hotbar, Stone/Iron/Silicate styles, 4 m snap, Alt + scroll rotate, Right Alt finishes, build bar), force field doors, generator and base power, Build Hub, storage crates, **Genesis Studio**, gaits/climb/dash/jetpack/landing, death overlay, Io clock, Hot Cross HUD, nine ammo types, skill tree, vendors, fog of war, creatures and streamed terrain tiles.
- **Partial (B2):** legacy currency UI, Building Control Panel depth, weather scheduler, encounter biome tables, pet fold, console parity, UI Toolkit cutover. **Newly listed:** later building tiers and skill gates. The main scene is **Dark Matter Genesis v1.6.5**.
- **Not started (B3):** full Io biome world, underground map, suit gear, Command Center simulation, live storm scheduler, full building materialization, the dormant-machine storyline, Memory Cores and Resonance Events, Communications runtime, world seed persistence, the Experience module and the [Combat Plan](Combat-Plan) overhaul.
- **Save version:** 23 (10 slots with Continue, plus 2 autosaves). See [Save System](Save-System) and [Roadmap](Roadmap).

## The World Engine

A World Operating System (WoOS) stack for Unity 6 + HDRP:

**World → Simulation → Intelligence → Experience → Presentation → Player**

Gameplay systems feed read-only **GameState** and **WorldState** snapshots. **Directors** decide when storms spike, radio traffic fires or story beats land. **Presentation** (communications, HUD, audio) delivers only what the world allows, and AI and UI never reach directly into managers.

- ✅ **Run 1 on disk (Jul 22, 2026):** GameState (9 providers), WorldState (7 providers), Directors (7 stub directors), Validation and smoke tests (F9 / F10 / F11).
- 🔵 **Next:** Communications runtime (Run 2), world seed and WorldState in saves (Run 3), Experience telemetry, a live WeatherDirector schedule, and full director logic.

---

*Source: GDD 5.0 (single authoritative GDD) with notes from the current code. Story-critical details (the prologue, character reveals, the Memory Core storyline beats) are left out on purpose.*
