# World and Setting

> **Spoiler-light.** Only geography, hazards and the general feel of the world. No story reveals.

## Io, 2160

The game is set on **Io**, Jupiter's innermost large moon, in **2160**. Io is designed as the game's **main antagonist, biggest mystery and most important character**. It should always feel unstable: mountains collapse, new lava rivers appear, and storms and surges reshape the routes you use.

## Surface regions (design)

The planned full-scale surface map has **seven biomes**, with a hot sub-Jovian south and a cold anti-Jovian north. Each biome needs its own look, survival challenge, resource economy, environmental storytelling and gameplay.

| ID | Biome | Main pressure | Signature weather |
|----|-------|---------------|-------------------|
| B1 | **Sulfur Plains** | Sulfur | Sulfur Storm, Ash Gale |
| B2 | **Geyser Fields** | Sulfur + Volcano | Geyser Field Surge |
| B3 | **Ash Flats & Ridges** | Thermal swings + Volcano | Ash Gale, Dust Spouts |
| B4 | **Lava Calderas** | Volcano + Heat | Lava Flow Surge, Eruption Column |
| B5 | **Polar Radiation Flats** | Radiation + Cold | Jovian Radiation Pulse, Ion Lightning |
| B6 | **Basalt Highlands** (hub) | Thermal + mild Radiation | Tremor Swarm, Lightning |
| B7 | **Precursor Ruin Belt** | Radiation + Resonance | Any |

Wrecks and remnants of earlier expeditions are scattered across the surface as a story layer.

**Underground (design):** cave networks and lava tubes lead to **five underground strata** with wade-only volatile pools. Most underground areas are separate instanced zones entered from the surface, with a few walk-in shallow tubes.

> **Status:** The full seven-biome world is **not built yet** (see [Roadmap](Roadmap), Io world phases W0–W8). The current playable map is a prototype. It streams terrain tiles with Io surface texture sets that were added in September 2026.

## Hazards

**Oxygen:** needed in most areas. In some areas Kade's Rebreather mask comes off automatically.

**Four environmental pressures** (what a zone *is*): **Radiation**, **Cold/Heat** (a single thermal meter from cold pole to heat pole), **Volcano** (lava exposure, eruption heat, tremor stress) and **Sulfur** (corrosive saturation).

**Dynamic weather** (what the planet is *doing* right now). This is the locked set of 10 weather events:

| Event | Type | Effect on the base camp |
|-------|------|-------------------------|
| Sulfur Storm | Atmospheric, global | **Full pause.** Everyone takes shelter |
| Ion Lightning Storm | Atmospheric, regional | Comms degrade, exposed modules chipped |
| Ash Gale | Atmospheric, regional | Efficiency drops, no pause |
| Dust Spout Cluster | Local | Surface-only mini-tornadoes |
| Lava Flow Surge | Geological, local | Threat to the perimeter if nearby |
| Geyser Field Surge | Hydrothermal, regional | Surface and exterior module risk |
| Caldera Eruption Column | Geological, regional | Heat/ash dome, injury risk |
| Tremor Swarm | Geological | Stagger, cave rockfall, building stress |
| Jovian Radiation Pulse | Magnetospheric, regional | Radiation spike |
| Resonance Supercell | Composite, global | **Full pause** (tied to Resonance Events only) |

**Surface threats:** native **alien life forms** and **AI androids** (hostile or corrupted machines left behind by earlier expeditions).

## Time of day

In the current build, an **Io clock** runs a **30-hour Io day**, where one real hour equals one Io day. The design also calls for a day/night cycle that affects polar temperatures.

## Economy and people

- **Aether Credits (AC)** are the only currency. You spend them at vendors on supplies and gear.
- The **base camp** grows outward from its Command Center. Companions are either workers or skilled specialists. Kade lands with two companions, the survivors of the Mars escape. Every other companion is a rescued **Neural Echo**, an imprint of Io's lost expeditions and earlier inhabitants, restored from ethereal to corporeal form.

See also: [Survival](Survival) · [AI and Creatures](AI-and-Creatures) · [Story Premise](Story-Premise)

---

*Sources: GDD 5.0 Ch. 3, A2, A2b, A5; `Io_Genesis_World_Map_Geography.md`; `Io_Biome_Exploration_Gameplay_Plan.md`; `Io_World_Content_Executive_Summary.md`; code: `DMIoClock`.*
