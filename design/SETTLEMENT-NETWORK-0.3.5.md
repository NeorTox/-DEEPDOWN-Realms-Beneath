# DEEPDOWN v0.3.5 — Frontier Settlement Network

This implementation milestone extends the four Crystalgrave residents into a persistent multi-town network.

## Discovery and migration

Mining a previously unseen material reveals a route to a settlement. Revealing a route does not silently create a town: the player establishes the outpost from the Residents → Routes & Migration board, and its assigned resident then travels from their current settlement. The resident's permanent home changes when the timed migration journey completes.

| New settlement | Reveal find | Connected from | Migrating resident |
|---|---|---|---|
| Mossreach | Copper | Crystalgrave via Old Forest Track | Mira Fen |
| Ironhollow | Iron | Crystalgrave via Copper Ridge Road | Bram Copperhand |
| Lantern Hollow | Aether crystal | Ironhollow via Number Seven Deep Line | Orin Pike |
| Sunvale Crossing | Gold | Mossreach via South Merchant Way | Hesta Vale |

A parent settlement must be connected before the dependent outpost can be established.

## Resident-owned travel systems

- Hesta: two-horse post coach for mail, supplies and town-hall rounds.
- Bram: reinforced mule-drawn ore wagon for tools, ingots and heavy freight.
- Mira: pack goat and handcart along narrow greenway paths, with foraging stops.
- Orin: hand-braked mine trolley on restored underground rails and service lifts.

Each route has a resident-specific travel duration. Players can also send residents between connected towns using the route board. Travel includes departure/arrival times, ETA and a persistent in-transit state; residents do not teleport.

## Time and persistence

The simulation clock advances at one in-game minute per real second while the game scene is active. NPC home/current locations, revealed/established towns, clock state and journeys are stored alongside the local expedition save. Legacy v1 saves initialize the new network at Crystalgrave.

## Current limits

The network, migration and journey state are implemented in the UI/data simulation. Visible walking NPC sprites, physical town scenes, roads, wagons, pack goats, rail trolley animations, autonomous recurring travel circuits and a complete overworld map are not part of this milestone yet. The project still needs a proper surface-world scene layer to render residents travelling in the actual world.

## Validation

The v0.3.5 source package passes 24 automated tests, including migration arrival, route prerequisites, resident-specific travel duration, journey persistence and UI wiring. A production Vite build and Android APK/device test are not verified in this environment.
