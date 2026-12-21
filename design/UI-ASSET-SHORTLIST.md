# DEEPDOWN UI Asset Shortlist

Research notes for the visual redesign. This is a shortlist, not an integration record: no third-party artwork has been copied into the game yet.

## Art direction

A handcrafted miner's expedition journal: warm parchment, aged timber, dark iron, copper/brass fittings, illustrated item art and restrained burgundy accents. Keep the gameplay view clear on portrait Android screens. Avoid flat single-colour panels and generic thin-line HUDs.

## Candidate packs

| Priority | Pack | Intended use | Notes |
|---|---|---|---|
| High | `ui/fantasy-ui-borders` | Ornate window frames, dialogue panels, tabs and buttons | Kenney; CC0-1.0; includes Default and Double PNG variants; source says 284 files. Best candidate for consistent nine-slice framing. |
| High | `ui/pixel-ui-pack` | Pixel-native buttons, panels and 9-slice UI parts | Inspect alongside Fantasy UI Borders; choose one primary frame family to avoid mixing styles. |
| High | `ui/roguelike-rpg-pack` | Inventory, equipment and item presentation | Candidate for item slots and RPG-style interface components; inspect actual samples before adoption. |
| Medium | `ui/cartography-pack` | Expedition map, map markers and journal decorations | Use selectively for field-map and discovery screens. |
| Medium | `ui/kenney-fonts` | Pixel font options | Test legibility at actual Android display sizes before selecting. |
| Medium | `ui/oga-16x16-rpg-items`, `ui/oga-rpg-item-set` | Small item icons | Only adopt if palette, pixel density and outline style match the chosen UI family. |
| Medium | `ui/oga-cave-picturesicons` | Cave/mining pictograms | Potential journal and discovery icons; inspect source art before use. |

## Screen mapping

- **Inventory:** illustrated miner/equipment area, backpack grid, item details on a parchment card, equipment slots framed as physical compartments.
- **Field journal:** open-book layout; tabs for discoveries, minerals, maps, recipes and contracts.
- **Workshop:** timber-and-iron workbench frame, tool preview, upgrade/repair ledger, material costs.
- **Merchant:** catalogue/ledger with item illustrations, price tags and buy/sell states.
- **Mining HUD:** compact, collapsible expedition instruments; health, stamina, tool durability and lantern fuel must remain visually distinct.
- **Mobile controls:** large thumb-friendly hit areas, no decorative frame that reduces the playable viewport.

## Integration rules

1. Do not import the entire 1 GB+ source repository into the production bundle.
2. Inspect each selected pack's `SOURCE.md` and `License.txt`; the repository README describes its collection as CC0, but retain per-pack source records.
3. Prefer PNG spritesheets/atlases and nine-slice panels where appropriate. Preserve pixel edges with nearest-neighbour scaling.
4. Establish a small palette and typography system before building all screens.
5. Keep the game's existing gameplay state and interaction logic; replace presentation, not working systems.
6. Test at the actual portrait Android resolution and check touch target sizes, safe areas and readability.
7. Copy only the final chosen assets into the DEEPDOWN project and record their original pack paths.

## Source references

- Asset collection: https://github.com/Tiddybub/2d-assets
- Fantasy UI Borders: https://github.com/Tiddybub/2d-assets/tree/main/ui/fantasy-ui-borders
- Pixel UI Pack: https://github.com/Tiddybub/2d-assets/tree/main/ui/pixel-ui-pack
- Roguelike/RPG Pack: https://github.com/Tiddybub/2d-assets/tree/main/ui/roguelike-rpg-pack
- Cartography Pack: https://github.com/Tiddybub/2d-assets/tree/main/ui/cartography-pack
- Kenney Fantasy UI Borders source: https://kenney.nl/assets/fantasy-ui-borders

## Current status

Research shortlist created. Asset previews have not yet been visually inspected in this workspace, assets have not been imported into the game, and no playable build has been produced from this redesign.
