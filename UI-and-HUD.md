# UI and HUD

**Status:** ✅ UI Toolkit HUD, menus and overlays shipped (Aug 31 – Sep 2026) · 🟡 uGUI cutover cleanup ongoing

## UI Toolkit only

All player-facing UI is built with **Unity UI Toolkit** (UXML/USS plus `DMUiToolkit*` runtime scripts). The project rule is **no new uGUI**. Older uGUI pieces stay on disk until the cutover is finished. The HUD, Journal and overlays moved to UI Toolkit on Aug 31, 2026, and menus and settings followed on Sep 1.

## HUD

- **Pilot cluster:** vitals (health, energy, stamina, oxygen), XP under the hotbar, and the exposure/hazard gauges, including one thermal meter and a mixed-hazard panel.
- **[Hot Cross](Inventory-and-Journal#hot-cross):** weapons, consumables, tools and loaded ammo.
- **Minimap and compass:** the minimap zooms (hold M + scroll), shows aggroed enemies with a short flash (they stay solid for a while after leaving combat), and has a compass bearing.
- **Combat:** a reticle aligned to camera aim, an engaged-enemy health bar, floating damage numbers, a damage overlay and hit flashes.
- **Companions and pets:** companion health and pet chrome.
- **World chrome:** pickup reticle, proximity dots with a growing "stem" to nearby pickups, a world ammo panel, and hover/interact prompts.
- **Building hotbar** in build mode (see [Building System](Building-System)).
- **Zone vignettes**, zone entry banners and an **environmental crisis** HUD mode.
- Toasts for XP, pickups, AC rewards and achievements. Level-up and "requires level" popups.
- **Tilde (~)** hides gameplay chrome.

## Screens

UI Toolkit screens in `Assets/UI Toolkit/Screens`:

| Screen | Purpose |
|--------|---------|
| MainMenu, GameStart, SaveSlots, LoadingOverlay | Title, new game, save slots with previews, loading |
| Settings, Controls | Graphics/audio/gameplay settings, KBM and gamepad control sheets |
| Hud, PilotCluster, HotCross, Hazards, ZoneVignette, DamageOverlay | Gameplay HUD |
| Journal (+ InventoryContext) | Journal hub and its tabs |
| Craft, Crate, Vendor, Generator | Crafting, storage, shops, generator fuel panel |
| DialogueQuest, ActiveQuest, AcReward, LevelUp | Dialogue/quests, tracker, rewards |
| DeathOverlay | GAME OVER: Bio Gel revive / Retry / End Game |
| Hovercraft, HoverInteract, OpticsOverlay, PickupReticle, WorldAmmo, WorldMenus, PetChrome | Vehicles, optics and world interaction |
| DevPanel | Developer commands |

The shared theme is `Themes/DarkMatterGenesis.uss`.

## Settings

- Unity 6 **HDRP** quality tiers with platform graphics profiles and **DLSS** support. Ray tracing is optional and off by default per `System_Requirements.md`.
- **Apply** snapshots the live run and stays on Settings, paused. **Continue** restores that snapshot. Real saves are only made on Continue.

## Accessibility

A colour-blind-safe option for the planned finisher signal is part of the [Combat Plan](Combat-Plan). Other accessibility features are **TBD**.

---

*Sources: `Assets/UI Toolkit/Runtime/*`, `Assets/UI Toolkit/Screens/*`, `Assets/_Project/Scripts/UI/*`; `AGENTS.md` (UI Toolkit lock); git log Aug 31 – Sep 20, 2026; GDD 5.0 A1, A9, Appendix B.*
