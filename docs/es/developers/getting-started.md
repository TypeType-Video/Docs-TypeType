# Primeros pasos

Esta página ejecuta toda la plataforma en su máquina para desarrollar: las bases de datos y Token en contenedores, el
servidor y la aplicación web desde el código fuente. Todos los puertos se quedan en `127.0.0.1`.

## Lo que necesita {#requirements}

| Herramienta | Para |
| --- | --- |
| Docker o Podman | PostgreSQL, Dragonfly y Token |
| Go 1.27 | El servidor |
| Bun | La aplicación web, Token y el reproductor |
| JDK 17 y el SDK de Android | Las apps de Android y TV, si trabaja en ellas |

## 1. Bases de datos y Token {#services}

```sh
docker run -d --name tt-postgres -p 127.0.0.1:5433:5432 \
  -e POSTGRES_USER=typetype -e POSTGRES_PASSWORD=typetype -e POSTGRES_DB=typetype postgres:17
docker run -d --name tt-dragonfly -p 127.0.0.1:6380:6379 docker.dragonflydb.io/dragonflydb/dragonfly
docker run -d --name tt-token -p 127.0.0.1:8081:8081 ghcr.io/typetype-video/typetype-token:latest
```

Los puertos 5433 y 6380 evitan un PostgreSQL o un Redis que ya esté en la máquina. Para trabajar en Token, ejecútelo
desde [su código](/es/developers/live-and-token#token) en el puerto 8081 en lugar de la imagen.

## 2. El servidor {#server}

```sh
git clone -b dev https://github.com/TypeType-Video/TypeType-Server-Go
cd TypeType-Server-Go
go build -o bin/typetype-server ./cmd/typetype-server
DATABASE_URL=postgres://127.0.0.1:5433/typetype DATABASE_USER=typetype DATABASE_PASSWORD=typetype \
  DRAGONFLY_URL=redis://127.0.0.1:6380 SUBTITLE_SERVICE_URL=http://127.0.0.1:8081 \
  JWT_SECRET=dev-only-secret ALLOWED_ORIGINS=http://localhost:5173 bin/typetype-server
```

El primer arranque crea las tablas. `curl http://127.0.0.1:8080/instance` responde cuando está listo. La primera
cuenta creada pasa a ser administradora.

## 3. La aplicación web {#web}

```sh
git clone -b dev https://github.com/TypeType-Video/TypeType-Frontend
cd TypeType-Frontend
bun install --frozen-lockfile
bun run dev
```

Abra `http://localhost:5173`. El proxy de desarrollo envía `/api` al servidor en el puerto 8080.

## 4. Las apps {#apps}

Dé a una app la dirección de su máquina en la red local, como `http://192.0.2.10:8080`: un emulador o un teléfono no
puede llegar al `127.0.0.1` de su ordenador. El emulador de Android llega a él en `http://10.0.2.2:8080`.

- [Android y TV](/es/developers/apps): `./gradlew :app:assembleDebug`, y después instale el APK.
- [Kodi](/es/developers/kodi): instale la carpeta del complemento en un perfil de Kodi.
- [iOS y tvOS](/es/developers/apple): XcodeGen, y después el simulador.

## Servicios opcionales {#optional}

| Servicio | Cuándo lo necesita | Página |
| --- | --- | --- |
| Downloader | Las descargas | [Downloader](/es/developers/services#downloader) |
| Live | Twitch | [Live y Token](/es/developers/live-and-token#live) |
| Recommender | Las recomendaciones experimentales | [Recommender](/es/developers/services#recommender) |

## Limpiar {#clean-up}

```sh
docker rm -f tt-postgres tt-dragonfly tt-token
```
