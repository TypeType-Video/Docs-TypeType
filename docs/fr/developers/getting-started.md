# Démarrer

Cette page fait tourner toute la plateforme sur votre machine pour développer : les bases de données et Token dans
des conteneurs, le serveur et l'application web depuis les sources. Tous les ports restent sur `127.0.0.1`.

## Ce qu'il faut {#requirements}

| Outil | Pour |
| --- | --- |
| Docker ou Podman | PostgreSQL, Dragonfly et Token |
| Go 1.27 | Le serveur |
| Bun | L'application web, Token et le lecteur |
| JDK 17 et le SDK Android | Les applications Android et TV, si vous y travaillez |

## 1. Bases de données et Token {#services}

```sh
docker run -d --name tt-postgres -p 127.0.0.1:5433:5432 \
  -e POSTGRES_USER=typetype -e POSTGRES_PASSWORD=typetype -e POSTGRES_DB=typetype postgres:17
docker run -d --name tt-dragonfly -p 127.0.0.1:6380:6379 docker.dragonflydb.io/dragonflydb/dragonfly
docker run -d --name tt-token -p 127.0.0.1:8081:8081 ghcr.io/typetype-video/typetype-token:latest
```

Les ports 5433 et 6380 évitent un PostgreSQL ou un Redis déjà présent sur la machine. Pour travailler sur Token
lui-même, lancez-le depuis [ses sources](/fr/developers/live-and-token#token) sur le port 8081 à la place de l'image.

## 2. Le serveur {#server}

```sh
git clone -b dev https://github.com/TypeType-Video/TypeType-Server-Go
cd TypeType-Server-Go
go build -o bin/typetype-server ./cmd/typetype-server
DATABASE_URL=postgres://127.0.0.1:5433/typetype DATABASE_USER=typetype DATABASE_PASSWORD=typetype \
  DRAGONFLY_URL=redis://127.0.0.1:6380 SUBTITLE_SERVICE_URL=http://127.0.0.1:8081 \
  JWT_SECRET=dev-only-secret ALLOWED_ORIGINS=http://localhost:5173 bin/typetype-server
```

Le premier démarrage crée les tables. `curl http://127.0.0.1:8080/instance` répond quand il est prêt. Le premier
compte créé devient administrateur.

## 3. L'application web {#web}

```sh
git clone -b dev https://github.com/TypeType-Video/TypeType-Frontend
cd TypeType-Frontend
bun install --frozen-lockfile
bun run dev
```

Ouvrez `http://localhost:5173`. Le proxy de développement envoie `/api` au serveur sur le port 8080.

## 4. Les applications {#apps}

Donnez à une application l'adresse de votre machine sur le réseau local, comme `http://192.0.2.10:8080` : un
émulateur ou un téléphone ne peut pas joindre le `127.0.0.1` de votre ordinateur. L'émulateur Android le joint par
`http://10.0.2.2:8080`.

- [Android et TV](/fr/developers/apps) : `./gradlew :app:assembleDebug`, puis installez l'APK.
- [Kodi](/fr/developers/kodi) : installez le dossier de l'extension dans un profil Kodi.
- [iOS et tvOS](/fr/developers/apple) : XcodeGen, puis le simulateur.

## Services optionnels {#optional}

| Service | Quand il vous faut | Page |
| --- | --- | --- |
| Downloader | Les téléchargements | [Downloader](/fr/developers/services#downloader) |
| Live | Twitch | [Live et Token](/fr/developers/live-and-token#live) |
| Recommender | Les recommandations expérimentales | [Recommender](/fr/developers/services#recommender) |

## Nettoyer {#clean-up}

```sh
docker rm -f tt-postgres tt-dragonfly tt-token
```
