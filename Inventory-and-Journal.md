# Inventory and Journal

**Status:** ✅ Shipped (UI Toolkit versions since Aug 31 – Sep 7, 2026)

## Inventory

- **5 × 10 grid.** The bottom rows start locked and open up with **Increase Storage Module** blueprints (Jul 26).
- **Hotbar slots 1–10** are managed in the inventory menu. **Toolbar** tools include the **scanner** and **binoculars**.
- Drag and drop, context menus, item tooltips and hand-built item icons.
- **Equipment** and weapon slots. Items can be equipped, dropped, used or deployed (e.g. the shelter).
- Weapons remember their loaded ammo (`WeaponAmmoState`).

## Hot Cross

The **Hot Cross** is the in-world HUD hotbar: a gold cross with four quadrant icons, sitting to the right of the pilot cluster. It replaced the old 1–10 strip in September 2026.

| Quadrant | Shows |
|----------|-------|
| **Top-left** | Focused weapon (inventory slots 1–4). **Tab** cycles focus, left-click arms |
| **Top-right** | Last used consumable or utility (slots 5–10) |
| **Bottom-left** | Current tool (B = binoculars, N = scanner) |
| **Ammo** | A **loaded-ammo readout** (Sep 12) and an ammo load prompt for the active ranged weapon |

Hot Cross icons come from a dedicated cutout icon registry.

## Journal

The Journal is the main full-screen hub. Its tabs, straight from the code:

**Quests · Inventory · Map · Pets · Craft · Companions (Pioneers) · Character · Recipes · Skills · Echoes · Achievements**

- Tab hotkeys and keyboard/mouse tab clicks were restored on Sep 20. Gamepad navigation is supported.
- **Quests:** a quest manager with quest givers, location triggers, objectives and rewards. Rewards are paid in AC and XP, and the active quest is tracked on the HUD.
- **Map:** the full map with fog of war and markers (see [Exploration and Tools](Exploration-and-Tools)).
- **Journal Craft** is the **recipe library and scroll learning** only. Production for big buildings happens in [Building Control Panels](Building-System#building-control-panels) (GDD lock).

## Crafting

- **Recipes** and **crafting stations** (station-only craft popup, Aug 6), plus a **Blueprints** library in the Journal.
- Some crafting and equipment is gated by level, with a "requires level" popup.
- Recipes and crafting items are authored in [Genesis Studio](Genesis-Studio) → **Crafting**.

## Vendors and storage

- **AC vendors** (Sep 20): shop NPCs with their own stock, pricing and a UI Toolkit shop screen. Each vendor has a **buy log** of pickups, kept separate from shop stock.
- **Aether Credits** are the only currency. Legacy currency naming is still being cleaned out of some older UI (🟡).
- **Camp storage crates** save their contents per crate. The generator can refuel from crates in range.

## Planned or open

- Pet UI folding into the Companions/Echoes tab (design target).
- The combat plan adds weapon upgrade blueprints (Mk I–V) and element upgrades. See [Combat Plan](Combat-Plan).

---

*Sources: code `InventorySystem`, `EquipmentController`, `DMUiToolkitHotCross`, `JournalWindowId`, `QuestManager`, `CraftingManager`, `DMVendor*`, `DMStorageCrate*`; git log Jul 26 – Sep 20, 2026; GDD 5.0 A7, A9, Appendix B.*
