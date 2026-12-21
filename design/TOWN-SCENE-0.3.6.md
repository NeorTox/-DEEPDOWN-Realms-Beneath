# Explorable Crystalgrave town — v0.3.6

## Player flow

- Select **Town** on the mining HUD to enter Crystalgrave Outpost.
- Tap an open path to move the orange-suited miner; WASD and arrow keys are also supported.
- Approach Hesta, Bram, Mira or Orin to open their dialogue.
- Visit the settlement hall, forge, herbalist hut or Orin's cabin to interact with the associated resident/service.
- Visit the mine entrance marker or press **Return to Mine** to leave the town.

## Resident behaviour

The scene reads resident home/current locations and activities from the saved settlement network. Residents currently based in Crystalgrave are rendered in town. A resident travelling outward from Crystalgrave remains visible moving toward the town gate until the journey is completed. Schedule changes move residents between authored home, work and rounds positions.

## Runtime assets

- The Crystalgrave surface environment is a separate background image.
- Four distinct runtime character models are built as small frame-based pixel-style sprites, each with a three-frame walk cycle.
- The player miner is a separate orange-suited model.
- Building markers, resident nameplates, and UI labels are Phaser objects, not baked into the environment artwork.

## Limitations

This is the first explorable town slice. Movement is direct to authored points and does not yet avoid building footprints. It does not include finished hand-painted character sprite sheets, directional walking, dedicated work animations, building interiors, physical transport vehicles, or complete road/rail pathfinding. Other towns do not yet have rendered scenes. The source passes 28 automated tests and syntax checks; a Vite production build and Android runtime test have not been verified.
