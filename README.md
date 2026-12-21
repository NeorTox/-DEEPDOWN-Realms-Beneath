# DEEPDOWN — Realms Beneath

A design and milestone documentation repository for **DEEPDOWN — Realms Beneath**, an Android-first 2D pixel-art fantasy mining game.

> **Important:** Previews in this repository are static visual concepts, not captures from a verified playable build. The updated game source is distributed separately as a versioned ZIP; this repository remains the project documentation and preview space.

## Core direction

- Detailed pixel-art mining with a Terraria-inspired excavation feel.
- Cozy settlements and crafting influenced by Stardew Valley and Graveyard Keeper.
- Manual, tool-specific mining with durability and material hardness.
- Lighting, visibility, excavation and underground exploration.
- A handcrafted miner's field journal UI using parchment, timber, iron and brass.

## Project milestones

- **v0.3.3 — Field Ledger UI:** parchment Journal/Inventory, timber-and-brass Workshop and selected CC0 cartography emblems. See [UI asset shortlist](design/UI-ASSET-SHORTLIST.md).
- **v0.3.4 — Crystalgrave residents:** Hesta Vale, Bram Copperhand, Mira Fen and Orin Pike with resident dialogue.
- **v0.3.5 — Frontier Settlement Network:** mineral discoveries reveal new town routes; established outposts trigger resident migration. Each NPC has a personal travel system and residents can travel between connected towns. See [Settlement Network design and implementation](design/SETTLEMENT-NETWORK-0.3.5.md).

## Current limitations

The latest source adds the settlement network as a persistent simulation and route-board UI. It does not yet include a walkable overworld, visible NPC locomotion, physical road/rail scenes or autonomous recurring travel circuits. The surface settlement scene and visible vehicle/NPC movement remain a separate milestone.

The current mine scene is still landscape-oriented even though portrait Android was an earlier product goal. A proper portrait conversion requires reworking the mine camera and controls rather than merely changing the orientation flag.

## Status

This repository documents design decisions, assets and milestone scope. It does **not** represent a verified Android APK or production-ready playable release. 25 automated source tests pass for the v0.3.5 settlement/network milestone, but a production build and physical Android-device test remain unverified.
