# Getting started

This page runs the whole platform on your machine for development: the databases and Token in containers, the
server and the web app from source. Every port stays on `127.0.0.1`.

## What you need {#requirements}

| Tool | For |
| --- | --- |
| Docker or Podman | PostgreSQL, Dragonfly and Token |
| Go 1.27 | The server |
| Bun | The web app, Token and the player |
| JDK 17 and the Android SDK | The Android and TV apps, if you work on them |

## 1. Databases and Token {#services}

```sh
docker run -d --name tt-postgres -p 127.0.0.1:5433:5432 \
  -e POSTGRES_USER=typetype -e POSTGRES_PASSWORD=typetype -e POSTGRES_DB=typetype postgres:17
docker run -d --name tt-dragonfly -p 127.0.0.1:6380:6379 docker.dragonflydb.io/dragonflydb/dragonfly
docker run -d --name tt-token -p 127.0.0.1:8081:8081 ghcr.io/typetype-video/typetype-token:latest
```

The ports 5433 and 6380 keep away from a PostgreSQL or Redis already on the machine. To work on Token itself, run it
from [its source](/developers/live-and-token#token) on port 8081 instead of the image.

## 2. The server {#server}

```sh
git clone -b dev https://github.com/TypeType-Video/TypeType-Server-Go
cd TypeType-Server-Go
go build -o bin/typetype-server ./cmd/typetype-server
DATABASE_URL=postgres://127.0.0.1:5433/typetype DATABASE_USER=typetype DATABASE_PASSWORD=typetype \
  DRAGONFLY_URL=redis://127.0.0.1:6380 SUBTITLE_SERVICE_URL=http://127.0.0.1:8081 \
  JWT_SECRET=dev-only-secret ALLOWED_ORIGINS=http://localhost:5173 bin/typetype-server
```

The first start creates the tables. `curl http://127.0.0.1:8080/instance` answers when it is ready. The first account
you create becomes the administrator.

## 3. The web app {#web}

```sh
git clone -b dev https://github.com/TypeType-Video/TypeType-Frontend
cd TypeType-Frontend
bun install --frozen-lockfile
bun run dev
```

Open `http://localhost:5173`. The development proxy sends `/api` to the server on port 8080.

## 4. The apps {#apps}

Point an app at your machine's address on the local network, such as `http://192.0.2.10:8080`, since an emulator or
a phone cannot reach `127.0.0.1` of your computer. The Android emulator reaches it at `http://10.0.2.2:8080`.

- [Android and TV](/developers/apps): `./gradlew :app:assembleDebug`, then install the APK.
- [Kodi](/developers/kodi): install the add-on folder in a Kodi profile.
- [iOS and tvOS](/developers/apple): XcodeGen, then the simulator.

## Optional services {#optional}

| Service | When you need it | Page |
| --- | --- | --- |
| Downloader | Downloads | [Downloader](/developers/services#downloader) |
| Live | Twitch | [Live and Token](/developers/live-and-token#live) |
| Recommender | The experimental recommendations | [Recommender](/developers/services#recommender) |

## Clean up {#clean-up}

```sh
docker rm -f tt-postgres tt-dragonfly tt-token
```
