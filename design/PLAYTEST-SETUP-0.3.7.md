# Playtest setup — v0.3.7

The v0.3.7 package is a source project, not an APK. Node.js 22+ and npm 10+ are the supported baseline.

## Desktop browser

```bash
npm install
npm run dev -- --host 0.0.0.0
```

Open the Vite URL printed in the terminal (normally http://localhost:5173). For a phone on the same Wi-Fi network, open the computer's LAN IP at port 5173. This is a development preview.

## Production web build

```bash
npm run build
npm run preview -- --host 0.0.0.0
```

## Android

Android Studio, a supported JDK and Android SDK are required:

```bash
npm install
npx cap add android
npm run mobile:sync
npm run mobile:open
```

No APK is included. Production build and device testing are not yet verified. Crystalgrave uses prototype NPC sprites and authored movement points; full pathfinding, directional sprite sheets and the other town scenes remain future work. The mine remains landscape-oriented pending a proper portrait redesign.
