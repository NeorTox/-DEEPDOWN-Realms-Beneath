# Portrait Android Foundation — v0.4.0

## Mine composition

The new portrait cave background is 941×1672. The existing 1672×941 destructible rock-face texture is presented at 90 degrees clockwise while remaining stored and edited in its original art coordinate space.

## Save compatibility

The health/material arrays remain in their original ART_W × ART_H order. Existing local excavation data does not need to be transposed when loading the portrait display. This is a visual/input transform only: material lookup, pixel damage, removal and save encoding continue using the original source coordinates.

## Touch controls and HUD

- Drag gestures mine along a continuous path.
- Short taps create a wide mining strike.
- The resource strip and five navigation actions occupy the upper phone area.
- The target panel is compact and the bottom dock groups depth, tool condition and tool selection.
- Town movement uses tap-to-walk and tap-to-interact; keyboard movement has been removed from the town scene.

## Android orientation

The Android MainActivity patch sets screenOrientation to portrait. The mobile:sync command applies this patch after Capacitor sync. The debug build script checks for Node.js 22+, JDK 21+ and Android SDK environment variables before attempting installation/build.

## Validation

- 37/37 automated tests pass.
- JavaScript syntax checks pass.
- The portrait orientation patch was exercised against a temporary AndroidManifest fixture and produced the expected portrait lock.
- The portrait mining layout preview is static artwork composited from the portrait background and rotated destructible face, not a screenshot from a running game.
- Production Vite build, Capacitor sync, Gradle APK and physical-device testing remain unverified because this workspace lacks Android SDK/ADB/Gradle and the npm dependency cache is empty.

## Known gaps

- The Crystalgrave town environment is still a landscape plate scaled to portrait; author a dedicated tall town map and align resident/workplace positions to it.
- Resident models are prototypes; final directional sprite sheets and work animations are future work.
- Collision-aware town pathfinding, visible caravans, pack-animal movement and mining-trolley journeys remain future work.
- The final 10-chapter content target is not yet complete.
