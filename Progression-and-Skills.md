# Progression and Skills

**Status:** ✅ Levels, XP, hex skill tree and achievements shipped · 🔵 Combat skill tree (combat plan) planned

> GDD principle: *"Players should become more knowledgeable instead of simply becoming stronger. Knowledge is progression."* Levels and skills exist alongside that. Learning Io, rescuing Echoes and growing the base camp are progression too.

## Levels and XP

- The level cap is **200**, tuned to about **9 million** cumulative XP.
- **XP sources:** Quests, Crafting, Combat, Exploration, Building, Special items and Achievements.
- **Stat scaling:** max vitals scale with level, and weapon damage gets **+3% per level** above 1.
- **Level gates:** some skills, equipment and recipes need a minimum level, with a "requires level" popup (Aug 15).
- **Level-up** popup and XP toasts (UI Toolkit, Sep 25).
- **Starting level:** a new game starts at **level 1** by design. The code currently starts at level 5 (with 200 AC and starting items); these are **testing values**, to be reset before release.

## Skill tree

- A **hex skill tree** in the Journal's **Skills** tab (Aug 13).
- **5 ranks per node**, with **depth-based level bands and skill point costs** (Sep 4).
- Skill points come from levelling up, plus a starter grant.
- Skills can gate movement abilities, and category skills affect weapons (e.g. *Blade Training*, *Marksman Training*, *Weapon Accuracy*).
- Suit upgrades are defined as their own progression data.

## Achievements

- An achievement registry with categories, trigger types and a starter catalogue.
- **Dynamic achievements** generated from templates.
- Toasts, an unlock popup and a full-screen Achievements window (Journal tab).

## Planned: combat skill tree

The [Combat Plan](Combat-Plan) adds a four-branch combat tree: **Blade** (melee), **Control** (melee utility and the Sick Stick), **Marksman** (ranged) and **Survival** (defence and mobility). Each has about 12–15 nodes, plus Momentum nodes and an **Elemental Mastery** panel. You get 1 point per level from the existing level-up system, and free respec happens at a Terminal or Build Hub. How it fits with the current hex tree is **TBD**. See the manual chapter [Skill Tree](Skill-Tree).

---

*Sources: code `Scripts/Progression/*` (PlayerProgressionManager, ProgressionCurveDefinition MaxLevel 200, XpSource, SkillTreeDepthUtility, ProgressionStatScaler), `Scripts/Achievements/*`; git log Aug 13 – Sep 25, 2026; GDD 5.0 Ch. 1; `DMG_Combat_Plan_v2.md` §19.*
