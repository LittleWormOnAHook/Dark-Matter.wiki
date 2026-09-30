# Survival

**Status:** ✅ Vitals, oxygen, exposure zones, death/respawn shipped · 🟡 Live weather scheduler in progress · 🔵 Suit gear, Command Center shelter simulation planned

Survival is the foundation of the game: *"Survival is the foundation. Discovery is the reward."*

## Vitals

The player has four core pools: **health, energy, stamina and oxygen**. Max values scale with level (see [Progression and Skills](Progression-and-Skills)).

- **Oxygen** is needed in most areas. You breathe from tanks, and when they're empty you get **deprivation effects** and lose health. In some areas Kade's **Rebreather** mask comes off automatically (design lock; planned as script plus visual and audio effects, with no model work yet; not in the build yet).
- **Stamina** is spent by activities such as climbing.
- Pools are tuned in [Genesis Studio](Genesis-Studio) → **Stats & Pools** and **Survival**.

## Environmental exposure

The four **environmental pressures** are zones that describe what a place *is*:

| Pressure | What it represents |
|----------|--------------------|
| **Radiation** | Radiation fields |
| **Thermal (cold ↔ heat)** | One two-way meter from cold pole to heat pole |
| **Volcano** | Lava exposure, eruption heat, tremor stress |
| **Sulfur** | Corrosive saturation in sulfur fields and sulfur weather |

What's in the build now:

- **Exposure zones** with inner and outer areas that fade in, particles when you enter, and zone **vignettes**.
- **HUD gauges** for each pressure, including a vertical thermal needle gauge, a mixed-hazard panel and zone entry banners.
- **Mitigation rules and sources**, plus exposure modifiers shown as tick strips.
- Companions take exposure too.
- Zone profiles and presets are editable in Genesis Studio → **Exposure Zones**.

## Weather

The GDD locks **10 weather events**. Weather is a director-driven layer on top of the pressures. See the full list in [World and Setting](World-and-Setting#hazards).

- **Base camp rule:** only a **Sulfur Storm** or a **Resonance Supercell** fully pauses base operations and sends companions to shelter in the Command Center. Other weather lowers efficiency or threatens exterior structures, but doesn't pause everything.
- **Status 🟡:** the weather event types, an **environmental crisis HUD mode** (which also pauses facility tasks) and a debug weather-phase command (F11) are in. The **live WeatherDirector storm schedule** isn't finished yet.

## Shelter

- A **deployable shelter** item can be placed from the inventory and has its own menu, timer, storage and camera.
- **Force field doors** keep weather out of built bases (see [Building System](Building-System#doors-and-force-fields)).
- **Planned:** equippable environmental suits, inoculations, caves as shelter, the Architect Engineer's portable habitat, and Command Center rooms for base companions.

## Death and respawn

- A lethal fall or losing all your health triggers ragdoll and the **GAME OVER** screen (UI Toolkit) with three choices: **Bio Gel revive**, **Retry** or **End Game**.
- **Retry** reloads from your save. On Sep 19 a fix made the player stand up at the death spot on retry.
- After respawning there's a short grace window where enemies won't chase or attack you.

## Planned

- Full live weather scheduling, with Resonance Events that can trigger or amplify weather.
- Equippable environmental suit gear.
- An aggregate simulation of up to 22 base companions: sheltering, injury and healing (building damage injures base companions but **never kills** them).
- Purification Hub depth (Saturation and Strain meters).

---

*Sources: code `SurvivalStats`, `Scripts/Survival/Exposure/*`, `IoWeatherEventKind`, `EnvironmentalCrisisHudMode`, `OxygenDeprivationFx`, `QuoraShelter*`, `DMUiToolkitDeath`, `PlayerDeathHandler`; GDD 5.0 A2, A2b, A4, Appendix B.*
