# DEEPDOWN UI Asset Shortlist

Research and implementation notes for the visual redesign.

## Art direction

A handcrafted miner's expedition journal: warm parchment and ink for records, aged timber and dark iron for equipment, copper/brass for controls, restrained burgundy accents, and detailed item emblems. The mine view stays visually dominant; the HUD remains compact and touch-friendly.

## Visual inspection and selection

| Pack | Decision | Intended use | Notes |
|---|---|---|---|
| `ui/cartography-pack` | **Selected and imported** | Journal/map emblems and discovery motifs | Kenney; CC0-1.0. Three small 64×64 PNGs (compass, mine, rocks) are included in the v0.3.3 local source package. |
| `ui/fantasy-ui-borders` | Inspected; not used as primary frame | Possible future ornate frame details | Sample is a sparse monochrome frame, less aligned with the current material-ledger direction. Kenney; CC0-1.0. |
| `ui/pixel-ui-pack` | Inspected; not selected | Possible utility controls | Generic multicolour blue UI family does not match the DEEPDOWN palette. Kenney; CC0-1.0. |
| `ui/roguelike-rpg-pack` | Inspected; not selected | Possible world/terrain pieces | Preview is largely terrain/building tiles rather than the desired journal/inventory interface. Kenney; CC0-1.0. |
| `ui/mobile-controls` | Inspected; not imported | Possible control reference | Generic dark virtual-control layout; no art imported. Kenney; CC0-1.0. |
| `ui/oga-16x16-rpg-items` | Inspected; not imported | Candidate inventory icons | CC0 source; sprite palette/scale should be integrated only after a cohesive item-art pass. |
| `ui/oga-rpg-item-set` | Source inspected; not imported | Candidate inventory icons | CC0 source; not part of the v0.3.3 package. |
| `ui/kenney-fonts` | Not yet evaluated | Candidate pixel fonts | Requires Android-size legibility comparison before adoption. |

## Screen mapping

- **Inventory:** expedition-pack label, parchment listing, mineral-state accents and item emblems. Future pass: illustrated miner/equipment portrait and backpack compartment art.
- **Field journal:** paper-ledger surface, compass/mining emblems, discovery-state rows. Future pass: open-book spread, map pages, minerals/recipes/contracts.
- **Workshop:** dark timber service cards, brass tabs/actions and clear cost blocks.
- **Merchant:** catalogue/ledger with item illustrations and price tags (not redesigned in this pass).
- **Mining HUD:** keep controls compact and recognisable; no gameplay logic changes in the UI pass.
- **Mobile controls:** retain thumb-friendly hit areas and preserve playable viewport.

## Integration rules

1. Do not import the entire 1 GB+ source repository into production.
2. Retain each selected pack's `SOURCE.md` and `License.txt` provenance; the imported icon source is documented in `public/assets/ui/ASSET-SOURCES.md`.
3. Preserve pixel edges with nearest-neighbour scaling and use nine-slice framing only where it matches the chosen visual style.
4. Keep a small palette and typography system across all screens.
5. Keep the game's existing gameplay state and interaction logic; replace presentation, not working systems.
6. Validate portrait Android only after the scene is deliberately re-composed for portrait. Do not change only the orientation lock while retaining a landscape mine canvas.

## Source references

- Asset collection: https://github.com/Tiddybub/2d-assets
- Cartography Pack: https://github.com/Tiddybub/2d-assets/tree/main/ui/cartography-pack
- Kenney Cartography Pack: https://kenney.nl/assets/cartography-pack
- Fantasy UI Borders (inspected, not selected): https://github.com/Tiddybub/2d-assets/tree/main/ui/fantasy-ui-borders
- Pixel UI Pack (inspected, not selected): https://github.com/Tiddybub/2d-assets/tree/main/ui/pixel-ui-pack
- Roguelike RPG Pack (inspected, not selected): https://github.com/Tiddybub/2d-assets/tree/main/ui/roguelike-rpg-pack

## Current status

The v0.3.3 UI pass imports three CC0 Cartography Pack emblems and adds the Field Ledger CSS layer for Journal, Inventory and Workshop. The visual previews are handcrafted static mockups, not runtime screenshots. The current source baseline is still landscape-locked, which conflicts with the broader portrait-Android brief; portrait conversion remains a separate scene-layout task. Automated tests pass 10/10. A Vite production build, Android APK and physical-device test have not been completed.
