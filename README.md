# DEEPDOWN — Realms Beneath

A design and milestone documentation repository for **DEEPDOWN — Realms Beneath**, an Android-first 2D pixel-art fantasy mining game.

> **Important:** Images in this repository are static visual concepts, not captures from a verified running build. The latest game source is distributed separately as a versioned ZIP because the available GitHub write action supports text files, not binary source uploads.

## Core direction

- Detailed pixel-art mining with a Terraria-inspired excavation feel.
- Cozy settlements and crafting influenced by Stardew Valley and Graveyard Keeper.
- Manual, tool-specific mining with durability and material hardness.
- Lighting, visibility, excavation and underground exploration.
- A handcrafted miner's field-journal interface using parchment, timber, iron and brass.

## Project milestones

- **v0.3.3 — Field Ledger UI:** parchment Journal/Inventory, timber-and-brass Workshop and selected CC0 cartography emblems. See [UI asset shortlist](design/UI-ASSET-SHORTLIST.md).
- **v0.3.4 — Crystalgrave residents:** Hesta Vale, Bram Copperhand, Mira Fen and Orin Pike with individual dialogue.
- **v0.3.5 — Frontier Settlement Network:** mineral discoveries reveal routes; establishing outposts triggers resident migration and player-scheduled travel. See [Settlement Network](design/SETTLEMENT-NETWORK-0.3.5.md).
- **v0.3.6 — Explorable Crystalgrave:** a separate Phaser town scene, generated Crystalgrave environment, four distinct prototype resident models with walk cycles, schedule-driven movement, tap-to-walk/keyboard movement, resident dialogue and service interactions. See [Town Scene milestone](design/TOWN-SCENE-0.3.6.md).

## Current boundaries

The v0.3.6 town scene is a first playable slice. It uses authored movement points rather than collision-aware pathfinding; resident models are prototype pixel-style sprites rather than finished production sprite sheets. Only Crystalgrave has a rendered town scene. Other settlements remain in the saved network simulation, and their own town maps, animated vehicles, roads/rails and visible travel scenes are still future work.

The mine scene remains landscape-oriented even though portrait Android was an earlier product goal. A proper portrait conversion requires reworking the mine camera and controls rather than merely changing the orientation flag.

## Status

The v0.3.6 source package passes 28 automated tests and JavaScript syntax checks. A Vite production build, Capacitor sync, APK build and physical Android-device test are not verified in this environment. This repository documents project milestones and does not represent a production-ready playable release.
