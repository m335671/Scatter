# Scatter

🇫🇷 [Version française](README.fr.md)

A mobile manhunt game to play outdoors with friends. Hunters track fugitives on a real map, inside a shrinking zone. You catch a fugitive by scanning their QR code.

Free, open source, no ads, no purchases. No e-mail needed to play: a username is enough.

## The game

- **Lobby**: the host creates a game and shares a 6-character code (or its QR code). Everyone marks themselves "ready", then the host starts.
- **Roles**: hunter, fugitive or random. The host can also set the number of hunters.
- **Modes**:
  - **Classic**: a caught fugitive becomes a spectator;
  - **Zombie**: a caught fugitive becomes a hunter;
  - **Dispersion**, with either one: everyone starts without a role, and roles are drawn at the end of the head start.
- **Pings**: you see your own team live. The other team only shows up on pings. Hunters see where the fugitives were one minute earlier.
- **Zone**: it shrinks step by step. A fugitive who leaves it is shown live, then eliminated if they do not come back.
- **Radio**: quick messages to your team or to everyone, plus game announcements.
- **Training**: a solo game against bots, with time speed-up.
- **Stats**: kept only on the phone, with export.

The app is in French for now.

## Install

- **Android**: download `scatter-vX.Y.Z.apk` from the [Releases](../../releases) and install it (allow unknown sources).
- **iPhone**: not distributed yet. See [docs/IOS.md](docs/IOS.md) to build and install it yourself.

On first launch, the app asks for the server address and checks that it answers. To play with friends, one person in the group only needs to host the server (see below). The address can be changed later in Profile → Server.

## Structure

| Folder | Contents |
|---|---|
| `packages/shared` | Rules, zod message schemas, shared types and geo helpers. |
| `apps/server` | Node 22 + Socket.IO. Games live in memory, accounts in SQLite (`node:sqlite`). |
| `apps/mobile` | Expo (React Native), MapLibre map with OpenFreeMap tiles. |

## Server

```sh
npm ci
npm run server   # port 3000
npm test         # game engine + end-to-end tests with a real server
```

### Hosting with Docker

Every push to `main` publishes the image `ghcr.io/m335671/scatter:latest`, once the tests pass. On the server, only `docker-compose.yml` is needed:

```sh
docker compose pull && docker compose up -d
curl http://localhost:3022/health
```

- **Update**: run the same command again.
- **Behind a reverse proxy** (Nginx Proxy Manager, NPMPlus…): proxy to `http://<ip>:3022`, with **WebSockets enabled**.
- **Variables**:
  - `KR_PORT`: published port, 3022 by default;
  - `TZ`: time zone.
- **Data**: accounts and the game save live in the `/data` volume.
- **Local image**: `docker build -t scatter -f apps/server/Dockerfile .`

## Building the Android app

```sh
cd apps/mobile
npx expo prebuild --platform android --clean
cd android && ./gradlew assembleRelease -PreactNativeArchitectures=arm64-v8a
# → android/app/build/outputs/apk/release/app-release.apk
```

On Windows:
- **Apostrophe in the path**: build from a path without an apostrophe, as `'` breaks CMake (`git worktree add C:/dev/scatter`).
- **Paths longer than 260 characters**: install CMake 3.31.6 with the SDK Manager, then add `cmake.dir=<sdk>/cmake/3.31.6` to `android/local.properties`. Redo this after every `prebuild --clean`.

An APK built this way is signed with the debug key, which is enough to install it by hand. Release APKs are signed with the Scatter key, known only to the CI. Optional: `EXPO_PUBLIC_SERVER_URL=https://…` at `prebuild` time pre-fills the server screen.

## Publishing a version

```sh
git tag v1.2.0 && git push origin v1.2.0
```

The "App mobile" workflow builds the APK and publishes it in a Release (`scatter-v1.2.0.apk`). The IPA (unsigned, built on macOS) is only built when the workflow is run by hand with `ios` checked.

## License

[GNU AGPL v3](LICENSE), with [additional terms](ADDITIONAL-TERMS.md). You can use, modify and redistribute the code, including to run your own server. In return:

- any modified version must stay under the same license, and its code must be published, including for a server made available over a network;
- it must show "Based on Scatter by m335671" with a link to this repository, in the app and in its README;
- it must use its own name, logo and icons: "Scatter" and its visuals are not licensed.
