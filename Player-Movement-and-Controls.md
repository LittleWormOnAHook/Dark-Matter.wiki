# Player Movement and Controls

**Status:** ✅ Shipped (movement, climbing, jetpack, landing) · 🟡 Gamepad polish in progress

## Foundation

The player is a third-person character built on the **Invector** controller, with Genesis bridges for input, damage, survival, weapons and ammo. It has custom recoil and camera handling (Invector's arcade camera kick is suppressed in favour of a subtle custom nudge). There's also a camera collision overlay and aim handling that keeps the crosshair and shots on the look-at line at every zoom level.

## Gaits

Three on-foot gaits (shipped Sep 11, 2026):

| Gait | Keyboard | Gamepad |
|------|----------|---------|
| **Walk** (default, slow) | No modifier | Left stick |
| **Jog** | Hold **Shift** | **L3** toggles a jog latch |
| **Sprint burst** (+20% over run) | **Double-tap Shift** and hold | TBD |

Speeds are tuned in [Genesis Studio](Genesis-Studio) → Survival → **Walk / Run / Sprint**. Movement unlocks can also be gated by skills.

## Jump and landing

The landing director picks a landing based on how far you fell:

1. **Short hop:** a light landing.
2. **High fall (under lethal):** a hard landing that costs health (up to 50% in the damage band).
3. **Lethal fall:** a bounce, then **ragdoll**, then the Retry / End screen. Falls of about **20 m** ragdoll.

Jetpack use gives a grace window, so a lethal-height landing counts as a hard landing instead. Jump "falling" gates were fixed on Sep 19. Landing is tuned in Genesis Studio → **Jump/Landing**.

## Climb, dash, jetpack

- **Free-cling climbing** with mantle and grab (Aug 30 – Sep 6), baked climb probes, hand IK and step/slope assist.
- **Dash** with a "hero land" (Aug 29).
- **Jetpack:** press Space while airborne to boost and move from jumping into flight. Fuel is shown in the HUD, and there's thruster audio and VFX. Profiles and presets live in Genesis Studio.

## Input schemes

- **Keyboard and mouse** is primary on PC. **Gamepad** is optional on PC and Mac, and required on Xbox and PlayStation.
- The game detects whether you're using keyboard/mouse or a gamepad and switches cleanly (Invector's generic input is muted on gamepad).
- A **controller fix pack** landed Sep 20 (menu navigation, journal gamepad navigation, input routing).
- The main menu has a **Controls** reference panel with separate keyboard/mouse and gamepad sheets, and bindings are editable in Genesis Studio → **Controls / Bindings**.
- Platforms: **PC and Mac first**, Xbox and PlayStation later.

## Handy keys (current build)

| Action | Key |
|--------|-----|
| Build mode | Hold **B** |
| Build a piece (build mode) | Hold **left-click** (build bar fills) |
| Destroy a piece (build mode) | Hold **right-click** (refunds the cost) |
| Rotate a piece (build mode) | **Left Alt** + scroll |
| Cycle finishes (build mode) | **Right Alt** |
| Binoculars | Tap **B** |
| Scanner | **N** |
| Interact / doors / generator | **E** |
| Cycle weapon focus (Hot Cross) | **Tab** |
| Minimap zoom | Hold **M** + scroll |
| Hide gameplay HUD | **~** (tilde) |

Other bindings: see the in-game Controls panel.

See also: [Survival](Survival) · [UI and HUD](UI-and-HUD) · [Weapons and Ammo](Weapons-and-Ammo)

---

*Sources: code `DMLocomotionGaitController`, `DMLandingDirector`, `DMClimbController`, `DMDashController`, `DMJetpackController`, `DMInputSchemeRouter`, `DMUiToolkitHotCross`, `DMBuildingMode`; git log Aug 28 – Sep 20, 2026; GDD 5.0 A9.*
