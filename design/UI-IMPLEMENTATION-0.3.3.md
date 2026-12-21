# DEEPDOWN UI Implementation — v0.3.3

## Scope

A presentation-only pass applied locally to the v0.3.2 source package. The source project is versioned as 0.3.3. The GitHub repository still acts as the design/documentation record; the updated game source is supplied separately as a ZIP because the available GitHub write action supports text files, not binary asset uploads.

## Implemented

- Added `src/ui-theme.css` and imported it after the existing stylesheet.
- Added a warm parchment/ink treatment for Field Journal and Inventory.
- Added dark timber/iron workshop cards, brass service tabs and clearer cost areas.
- Added material accents and dynamic modal view metadata for screen-specific headings/emblems.
- Added three 64×64 Cartography Pack PNG emblems: compass, mine and rocks.
- Added `public/assets/ui/ASSET-SOURCES.md` with pack and license provenance.
- Added static portrait-size design previews under `design-previews/`.

## Preserved

The pass does not intentionally change Phaser mining behavior, per-pixel terrain health, Matter debris, terrain save codec, material values, tool damage, workshop recipes, repair costs or progression calculations.

## Verification

- `node --check src/ui.js` — passed.
- `node --check src/main.js` — passed.
- `node --test` — 10/10 tests passed.
- Design previews are handcrafted static UI mockups; they are not captured from a running Vite/game session.
- Production Vite build, Capacitor sync, APK build and physical Android testing remain unverified. The available environment has no installed project dependencies, and the package currently declares Node >=24 while the available runtime is Node 22.

## Known blocker: portrait Android

The provided v0.3.2 source baseline is landscape-first: the mine art is 1672×941, the browser UI asks the player to turn the phone sideways, and the Android orientation patch forces landscape. The DEEPDOWN product brief had called for portrait Android. This pass deliberately leaves the lock unchanged rather than cutting off the existing landscape composition. A proper portrait milestone needs a redesigned mine camera/layout and portrait HUD/control placement, followed by Android device testing.

## Deliverables

- Source package: `DEEPDOWN_Realms_Beneath_v0.3.3_UI_Pass.zip`
- Static previews: `design-previews/ui-field-journal.png`, `design-previews/ui-workshop.png`, and `design-previews/ui-v0.3.3-contact-sheet.png`
