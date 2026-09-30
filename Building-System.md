# Building System

**Status (as of Sep 30, 2026):** ✅ Core build mode shipped (Sep 25–28, 2026) · 🟡 Building Control Panels partial · 🔵 Blueprint scanning, full materialization and full facilities planned

The building system lets you expand your base camp piece by piece. The design aims for snappy, modular construction with a clear valid/invalid hologram. Finished major structures are run through in-world **Building Control Panels**.

## Build mode (shipped)

- **Hold B** to turn build mode on or off. A tap of B stays the binoculars shortcut. (The design doc maps the same tap/hold split to Left Shoulder on gamepad.)
- The **build hotbar** (UI Toolkit) shows the pieces in the selected style. The **up** panel lets you pick a style library (Stone, Iron, Silicate) or a building you already know. Equipment such as the storage crate has its own **Tab** menu entry.
- **Mouse wheel** or the side arrows cycle pieces. The hotbar shows **10 slots** at a time.
- **Left Alt + scroll** rotates the piece. Free pieces turn by a yaw step; grid-locked pieces turn in 90° steps.
- **Hold left-click** to build. A small **build bar** (a ring in the centre of the screen) fills, then the cost is paid and the piece appears. Let go early and nothing is spent. The hold time is set in Building Studio → Preview Ghosts (0.5 s in the current profile).
- The **ghost** preview snaps to a **4 m lattice** (edge, top and outer-corner snapping). It's **red** when you can't afford the piece (you don't have enough of the style's cost item in your inventory or nearby storage) or the spot isn't valid.
- **Hold right-click** to destroy a built piece. The cost is **refunded**.
- Each piece plays a **creation effect** when it's built. Look and sound are tuned in Building Studio.
- Build mode closes cleanly on New Game / Load, and a scene cleaner removes leftover previews.

## Styles and kits

Each **style library** is a full set of pieces, and each style pays with its own resource:

| Style | Paid with |
|-------|-----------|
| **Stone** | Rock |
| **Iron** | Iron Ore |
| **Silicate** | Silicate Ore |

Library sizes in the current build: Stone 69 piece ids, Iron 65, Silicate 65.

Some parts have their own custom cost instead. For example, the storage crate uses Iron Ore plus Metal Scrap, and the Build Hub currently has a placeholder cost of Iron Ore and Metal Scrap.

**Kit contents** (built up over three phases, Sep 25–26):

- **Base kit:** foundations (including half-cell foundations), walls, floors, slopes, window walls, door frames, doors.
- **Phase 2 (+24 pieces):** pillars, columns, beams, ridge cap, steps, balcony, lid, ladder, new walls, stairs, roofs, each with its own snap rules.
- **Phase 3:** double doors, **8 m gates**, half-cell foundations.
- **Ramps** and **surface items** (small lights and decorations that stick to the face of a built piece): a wall light, three ceiling lights, a banner, a poster and a sign.

> **Design vs code:** The scope plan lists more tiers: **Steel** and **Amalgam** (a steel + silicate mix), gated by building skill ranks, with in-place tier upgrades. These are **planned**. The shipped code has Stone, Iron and Silicate, and skill gating isn't in yet (TBD).

## Mesh upgrades and finishes

- **8-piece mesh upgrade (Sep 28):** hand-modelled upgrade meshes replace the blockout geometry for **every style**. They're aligned to the 4 m module, keep multiple material slots, and handle window glass properly.
- **Finishes:** each style has **three** finished materials. The first is the default, and **Right Alt** cycles through them (this was the M key before Sep 28).

| Style | Finishes |
|-------|----------|
| Stone | cut, rough 1, rough |
| Iron | plate, brushed, trim |
| Silicate | crystal, smooth, trim |
- Built pieces get a "built" tint, and Building Studio has a **Built Tints** section.

## Doors and force fields

- **Doors:** press **E** (with build mode off) to swing a door 90° on its hinge. Double doors and gates split into leaves that swing away from you.
- **Force field doors:** three variants (single door, double door and hatch lid). Each is a solid field that stops **bullets, enemies and weather**. It switches off while you or a companion walks through, then closes again, with a ripple, glow pulse and electric crackle. Corner blocks have glowing strips that are **red with no power** and **green when a generator powers the field**. With no power, the field is off.
- **Pentashield:** a planned force field upgrade. Details **TBD** (not in the docs or code yet).

## Build Hub

- Every building piece has to sit fully **inside a Build Hub's zone**. By default the zone is a box **50 m wide and 50 m tall** centred on the hub, and it grows **25 m each way per upgrade level**.
- The zone shows as a translucent grid box only while build mode is on.
- You can move equipment (including the hub), but the zone stays anchored where the hub was first placed.

## Generator and power

- The **base generator** burns **Plasma Fuel** (1 unit every few minutes of play, tunable in Studio). Press **E** to open its fuel panel. Refuelling takes fuel from your inventory first, then from storage crates in range. You can also switch the generator off.
- **Base power:** each base has a **power square** (100 m by default) centred on its first foundation. A fuelled generator powers everything in that square: **force fields, lights and equipment**. Anything that draws power adds to the generator's fuel burn.
- **Powered lights:** lights and glowing materials on built pieces switch off or dim when the base has no power.

## Building Control Panels

Locked GDD design: each major structure has an in-world terminal (**E**) that opens the Building Control UI, with tabs **Overview | Companions | Production | Craft | Changes**. You assign base companions and set production and craft queues. Queues keep running while you're away on expeditions and **pause during Sulfur Storms and Resonance Supercells**.

**Status 🟡:** the terminal, 5-tab UI shell, companion assignment and production queue ticking are in. The Craft and Changes tabs are lighter than designed, and the full base-22 storm/factory simulation isn't built.

## Building Studio (tools)

Authoring lives in [Genesis Studio](Genesis-Studio) under **Building** (`Tools → Dark Matter Genesis → Buildings → Building Studio`). It has sections for **Library** (style libraries with tabs), **Placement**, **Snap & Grid**, **Preview Ghosts**, **Creation Effects** (including force fields), **Doors** and **Built Tints**. Editor builders generate the kits, force fields, generator, Build Hub, storage crate and surface items.

## Saving

Placed pieces are saved through the main save system (manual slots, Continue and autosave), along with surface item attachments, generator fuel and on/off state, and Build Hub level and zone anchor. See [Save System](Save-System).

## Planned

From the Building System Scope Plan and GDD A7:

- **Learn blueprints** by scanning wrecks or vital machines, finding blueprint pickups, or completing quests.
- **Full materialization:** place a ghost first, then resources drain while you hold, and the piece "un-dissolves" into place. Today's short build bar pays the full cost at the end of the hold instead.
- **Complete-structure kits** (Command Center seed, Survival Shelter, Crafting Station) and **vital machines** (power cell socket, O₂ scrubber, fabricator).
- **Key facilities:** Command Center, Purification Hub, Geothermal Harvester, Echo Reclamation Chamber, Resonance Beacon, Probe Uplink, Geothermal Stabilizer, Medical Facility, Science Labs.
- **Attachment modules:** generators, power grids, automated gathering, logistics, comms, defence, mining.
- **Further tiers** (Steel, Amalgam), skill gates and in-place upgrades.
- **Force field Pentashield** upgrade (TBD).

## Design docs vs build

The project's own docs were synced to the build on **Sep 30, 2026** (Building System Scope Plan §19 and the tickets file). Ticket status: **6 done, 11 in progress, 24 backlog**. Differences the scope plan keeps as its design target:

- The plan asks for a **1 m grid**. The build uses a **4 m lattice** with edge, top and outer-corner snapping.
- The plan builds with the **multitool**. The build uses **Hold B** and the build hotbar.
- The plan drains resources **during** the hold. The build pays **when the hold completes**.
- Build bounds: the plan uses the v1.6 fences. The build uses the **Build Hub** zone (whether fences also apply is TBD).
- The gamepad build-mode hold (Left Shoulder) is in the design but not found in the build-mode code (TBD).

---

*Sources: code in `Assets/_Project/Scripts/Building` and `Editor/Building` (DMBuildingMode, DMBuildingPlacementController, DMBuildingStyleLibrary, DMBuildingCatalog, DMForceField, DMBaseGenerator, DMBasePower, DMBuildHub, DMBuildingDoor, DMBuildingSaveRuntime, DMBuildingMeshUpgrades); git log Sep 25–28, 2026; `DMG_Building_System_Scope_Plan.md`; GDD 5.0 A7.*
