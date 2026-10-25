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

## Weapons (Combat Player Manual)

_Merged from the former [Weapons](Weapons) page on Oct 25, 2026._


Every weapon follows the same rules: damage, speed, reach, resource cost, light/heavy/combo attacks, block, parry, a set of finishers, status effects, an element and a way of cutting (or not cutting) its targets.

### At a glance

| Weapon | Speed | Reach | Best at | Cuts limbs? |
|---|---|---|---|---|
| **Knife** | Fastest | Short | Backstabs, crits on unaware enemies, quick executions | Yes |
| **Sword** | Balanced | Medium | Combos, cleaving groups, parrying | Yes, and **the only weapon that can cut a body in half** |
| **Baton** | Medium | Medium | Stagger, knockdown, interrupts, disarms, breaking shields | **No cutting** |
| **Sick Stick** | Quick swap | Close | Stuns, control, comedy | No |
| **Ranged** | Varies | Long | Weak points, picking targets at range | Depends on element |

### Knife

The fastest weapon you own. Short reach, but it rewards patience: a **backstab bonus**, **high critical chance against unaware enemies**, and **quick executions**. Knife **throw and recall** is planned for later (and unlocks through the Blade branch).

> **Tip:** Knife backstabs only get their bonus while the enemy is **Unaware**. Once the icon changes, switch to something heavier.

### Sword

The all-rounder: **balanced speed, strong combos, cleaving arcs** that hit several enemies, and reliable **parries**. Swords can **dismember**, and they're the **only weapon that can cut an enemy in half**. Pair a sword with **Laser** and attack from behind for a **rear execution** finisher.

### Baton

The baton doesn't cut. It **breaks**. It deals **high stagger and poise damage**, **knocks enemies down**, **interrupts** attacks, **disarms** opponents and **breaks shields**. Baton finishers end in **knockdown and control**.

> **Tip:** Against a shielded or heavily armoured enemy, open with the baton to strip its poise, then switch to a cutting weapon.

### Sick Stick

Your signature control weapon. See [The Sick Stick](Sick-Stick) for everything it can do.

### Ranged weapons

Ranged weapons follow the same rules as melee weapons, using the same damage and element system. The **Marksman** branch improves aim stability, reload speed, weak-point damage, charged shots, quick-draw sidearms, piercing rounds, and bonuses for switching between melee and ranged.

### Out of power or fuel

Powered weapons run on **power** or **plasma fuel** (see [Elements and Combos](Elements)). If you run dry, your weapon still works, but only as a **weak unpowered strike**. Keep an eye on your resources.

---

[← The Sick Stick](Sick-Stick) · [Home](Home) · [Elements and Combos →](Elements)
