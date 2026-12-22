# DEEPDOWN — Realms Beneath

**DEEPDOWN is an Android-only, portrait-first 2D fantasy mining game.** Phones are the only player platform. The intended release is an installable Android APK, with touch input, phone-scale menus and local saves.

Desktop computers may be used to edit source, run tests and build the APK. A local browser preview is a development tool only; there is no PC or desktop game release.

## Latest milestone — v0.4.0 Portrait Android Foundation

- The mining environment now uses a tall portrait cave backdrop.
- The existing destructible rock-face texture is rotated visually for portrait display while its underlying pixel coordinates remain unchanged, preserving compatibility with existing mine-save data.
- Touch points are transformed back into the original rock-art coordinate system before mining damage is applied.
- The Android MainActivity orientation patch now locks to portrait.
- The mining HUD has a portrait layout: compact resource strip, five touch navigation buttons, target information and a two-row tool/depth dock.
- Town movement is touch-first: tap a path, resident or workplace.
- Portrait transform and Android-only policy checks have dedicated automated tests.

## Earlier milestones

- **v0.3.3 — Field Ledger UI:** parchment Journal/Inventory, timber-and-brass Workshop and selected CC0 cartography emblems.
- **v0.3.4 — Crystalgrave residents:** Hesta Vale, Bram Copperhand, Mira Fen and Orin Pike with dialogue.
- **v0.3.5 — Frontier Settlement Network:** discoveries reveal routes; establishing outposts triggers resident migration and individual journeys.
- **v0.3.6 — Explorable Crystalgrave:** a Phaser town scene with resident prototypes, schedules, tap-to-walk and workplace interactions.
- **v0.3.8 — Android Playtest Kit:** Capacitor debug-build preparation and GitHub Actions workflow.

## Current boundaries

The v0.4.0 portrait conversion is source-implemented, but a production Vite build, Capacitor sync, APK generation and physical Android test remain unverified. The current Crystalgrave town still uses a landscape environment plate scaled into portrait; a dedicated portrait town map is still needed. Resident sprites are prototypes, and full directional sheets, collision-aware pathfinding and visible transport animation remain future work.

The first content slice is only the beginning of Chapter I. The ten-chapter, ten-hours-per-chapter goal is not complete.

## Current source validation

The source package passes 37 automated tests and JavaScript syntax checks. The Android debug build requires Node.js 22+, JDK 21+ and an installed Android SDK configured through ANDROID_HOME or ANDROID_SDK_ROOT. The development environment used for this milestone has no Android SDK/ADB/Gradle configured and no npm dependency cache, so the Vite/Capacitor/Gradle build and device test are still outstanding.

The latest downloadable source package is version **v0.4.0 Portrait Android Foundation**. This repository documents the design and milestones; it does not contain a verified APK or production-ready game release.
