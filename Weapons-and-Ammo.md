# Weapons and Ammo

**Status:** ✅ Current combat shipped (Invector-based) · 🔵 Full combat framework v2 planned, see [Combat Plan](Combat-Plan)

This page covers combat **as it exists in the build today**. The much bigger planned combat design (Momentum, finishers, Sick Stick, five elements, dismemberment) is on the [Combat Plan](Combat-Plan) page and in the [Combat Player Manual](Home#combat-player-manual).

## Melee and ranged

- **Melee** and **ranged** combat run on the Invector shooter/melee stack with Genesis bridges.
- **Ranged weapons** (reworked Jul 3) have pose modes, clamped-cone hip fire and a crosshair that stays on the camera look-at line at every zoom level.
- **Weapon base stats** (Jul 24): each weapon owns its combat stats. Melee: damage, crit, range, cooldown, stamina, knockback. Ranged: damage, accuracy, spread, recoil, fire rate, magazine, reload. **Ammo modifies ballistics, VFX and status only. The weapon owns the damage roll.**
- **Category skills** apply to every weapon of a type: *Blade Training* for all melee, *Marksman Training* and *Weapon Accuracy* for all ranged.
- **Weapon mode switch** menu and a **combat focus** controller.
- **Optics:** binoculars/scope overlay with a crosshair library.
- **Mining laser** combat stack (Jul 25). The mining tool can also fight.

## Ammo

Nine ammo types are defined in code:

| Ammo type | | Ammo type |
|-----------|-|-----------|
| Gunpowder | | Laser |
| Plasma | | Ion |
| Ice | | Fire |
| Electricity | | Explosive |
| Resonance Stabilizer | | |

- **Ammo profiles drive fire rate, burst and recoil** (Sep 12), replacing leftover Invector fields. Each ammo type also has its own recoil profile (Aug 15).
- **Elemental status effects** come from ammo hits: *Burning* (Fire), *Frozen* (Ice), *Shocked* (Electricity), *Corroded* (Plasma) and *Stabilized* (Resonance Stabilizer). By default, Gunpowder, Laser, Ion and Explosive leave no lingering effect. Strength, duration and tick rate are set per ammo item.
- Reloads top up correctly (Sep 7). Weapons remember which ammo was loaded when you swap (Sep 10). Ammo can be loaded into the drawn ranged weapon from the [Hot Cross](Inventory-and-Journal#hot-cross).
- Ammo and ammo effects are authored in [Genesis Studio](Genesis-Studio) → **Ammo Creator** and **Ammo FX**.

## Explosives and effects

- **Grenades** with a cook timer and throw.
- **Laser burn marks** and surface-sticky **hit marks** (Sep 12).
- **Hit VFX and audio** per surface, from a hit catalog. Volumetric smoke.
- **Training dummy** for testing.

## Enemies taking damage

Enemies ragdoll, **disintegrate** and drop an **instanced loot bag**, then respawn on a timer (Jul 6, Aug 19). Floating damage numbers and an engaged-enemy health bar show on the HUD. See [AI and Creatures](AI-and-Creatures).

## VFX and pooling

A shared **pool manager** (Jul 19) recycles objects. Combat hit VFX, one-shot effects, tracers and footstep dust are pooled so fights and blended terrain don't hitch. Pooled VFX return fixes landed Sep 10, and the combat VFX pool was saved on Sep 19.

## Planned (combat plan v2)

- A shared weapon interface for light/heavy/combo, block, parry, finishers, elements and dismemberment.
- **Melee lineup:** Knife, Sword, Baton and the signature **Sick Stick**.
- **Five elements** (Plasma, Cryo, Energy, Laser, Ion) with combos.
- **Weapon upgrades** Mk I–V plus element-specific tracks.

See [Combat Plan](Combat-Plan), plus the manual chapters [Weapons](Weapons), [Elements and Combos](Elements) and [Weapon Upgrades](Weapon-Upgrades).

> **Note:** the combat plan's elements (Plasma, Cryo, Energy, Laser, Ion) and today's ammo types (Plasma, Ice, Electricity, Laser, Ion…) overlap but aren't the same set yet. The plan's audit phase will reconcile them.

---

*Sources: code `Scripts/Combat/*` (AmmoType, StatusEffectType, CombatProjectile, DMAmmoFxProfile, DMIGrenade*, DMILaserBurnMark*, PooledOneShotVfx, TracerVfxCache), `Scripts/Core/PoolManager`, `Scripts/Interaction/*CombatController`; `Combat_Weapon_Base_Stats.md`; git log Jul 3 – Sep 19, 2026.*
