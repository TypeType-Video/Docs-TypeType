# Erste Schritte

Diese Seite startet die ganze Plattform zum Entwickeln auf Ihrem Rechner: die Datenbanken und Token in Containern,
Server und Web-App aus den Quellen. Alle Ports bleiben auf `127.0.0.1`.

## Was Sie brauchen {#requirements}

| Werkzeug | Wofür |
| --- | --- |
| Docker oder Podman | PostgreSQL, Dragonfly und Token |
| Go 1.27 | Der Server |
| Bun | Die Web-App, Token und der Player |
| JDK 17 und das Android SDK | Die Android- und TV-Apps, wenn Sie daran arbeiten |

## 1. Datenbanken und Token {#services}

```sh
docker run -d --name tt-postgres -p 127.0.0.1:5433:5432 \
  -e POSTGRES_USER=typetype -e POSTGRES_PASSWORD=typetype -e POSTGRES_DB=typetype postgres:17
docker run -d --name tt-dragonfly -p 127.0.0.1:6380:6379 docker.dragonflydb.io/dragonflydb/dragonfly
docker run -d --name tt-token -p 127.0.0.1:8081:8081 ghcr.io/typetype-video/typetype-token:latest
```

Die Ports 5433 und 6380 gehen einem PostgreSQL oder Redis aus dem Weg, das schon auf dem Rechner läuft. Um an Token
selbst zu arbeiten, starten Sie es statt des Images aus [seinen Quellen](/de/developers/live-and-token#token) auf
Port 8081.

## 2. Der Server {#server}

```sh
git clone -b dev https://github.com/TypeType-Video/TypeType-Server-Go
cd TypeType-Server-Go
go build -o bin/typetype-server ./cmd/typetype-server
DATABASE_URL=postgres://127.0.0.1:5433/typetype DATABASE_USER=typetype DATABASE_PASSWORD=typetype \
  DRAGONFLY_URL=redis://127.0.0.1:6380 SUBTITLE_SERVICE_URL=http://127.0.0.1:8081 \
  JWT_SECRET=dev-only-secret ALLOWED_ORIGINS=http://localhost:5173 bin/typetype-server
```

Der erste Start legt die Tabellen an. `curl http://127.0.0.1:8080/instance` antwortet, sobald er bereit ist. Das
erste angelegte Konto wird Administrator.

## 3. Die Web-App {#web}

```sh
git clone -b dev https://github.com/TypeType-Video/TypeType-Frontend
cd TypeType-Frontend
bun install --frozen-lockfile
bun run dev
```

Öffnen Sie `http://localhost:5173`. Der Entwicklungs-Proxy leitet `/api` an den Server auf Port 8080.

## 4. Die Apps {#apps}

Geben Sie einer App die Adresse Ihres Rechners im lokalen Netz, etwa `http://192.0.2.10:8080`, denn ein Emulator oder
ein Telefon erreicht `127.0.0.1` Ihres Computers nicht. Der Android-Emulator erreicht ihn unter
`http://10.0.2.2:8080`.

- [Android und TV](/de/developers/apps): `./gradlew :app:assembleDebug`, dann das APK installieren.
- [Kodi](/de/developers/kodi): den Add-on-Ordner in einem Kodi-Profil installieren.
- [iOS und tvOS](/de/developers/apple): XcodeGen, dann der Simulator.

## Optionale Dienste {#optional}

| Dienst | Wann Sie ihn brauchen | Seite |
| --- | --- | --- |
| Downloader | Downloads | [Downloader](/de/developers/services#downloader) |
| Live | Twitch | [Live und Token](/de/developers/live-and-token#live) |
| Recommender | Die experimentellen Empfehlungen | [Recommender](/de/developers/services#recommender) |

## Aufräumen {#clean-up}

```sh
docker rm -f tt-postgres tt-dragonfly tt-token
```
