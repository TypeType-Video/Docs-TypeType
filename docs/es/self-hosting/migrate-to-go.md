# Migrar al servidor Go

Esta página pasa una instancia que todavía usa el servidor Kotlin al [servidor Go](./go-server). Las cuentas, las
bibliotecas, las listas, el historial y los ajustes se quedan como están, y todas las aplicaciones siguen funcionando sin
cambios.

::: warning El servidor Kotlin está archivado
La 1.22.0 es su última versión. Ya no recibe actualizaciones, tampoco de seguridad. El servidor Go se llama ahora
simplemente [TypeType-Server](https://github.com/TypeType-Video/TypeType-Server), y el antiguo
[TypeType-Server-Kotlin](https://github.com/TypeType-Video/TypeType-Server-Kotlin).
:::

<div class="tt-diagram" tabindex="0">
<!--@include: @/diagrams/es/05-migrate-to-go.svg-->
</div>

## Elija su caso {#pick}

Lea primero [Antes de empezar](#before) y siga después solo la parte que corresponde a su instalación:

| Cómo usa TypeType | Siga |
| --- | --- |
| Usó el script de instalación | [Con el instalador](#switch) |
| Clonó el repositorio TypeType y ejecuta `docker compose` usted mismo | [Archivos oficiales, a mano](#official-files) |
| Escribió su propio archivo Compose, o usa Portainer, Dockge, Kubernetes... | [Su propio archivo Compose](#own-compose) |
| Compila el servidor desde el código fuente | [Desde el código fuente](#from-source) |

## Antes de empezar {#before}

### Mire qué está funcionando {#check}

```sh
docker compose ps --format '{{.Service}} {{.Image}}'
```

| Imagen del servidor | Significado |
| --- | --- |
| `ghcr.io/typetype-video/typetype-server` | El servidor Kotlin: siga esta página |
| `ghcr.io/typetype-video/typetype-server-go` | Ya es el servidor Go: nada que hacer |

Los nombres de las imágenes no cambiaron al renombrar los repositorios: el servidor Go conserva `-go` al final.

Puede partir de cualquier versión antigua, no hace falta actualizar paso a paso. Las imágenes Go existen desde la 1.21.0:
si fija una versión con `TYPETYPE_VERSION`, elija 1.21.0 o posterior. Use la misma versión para las imágenes web, Token y
Downloader.

### Haga una copia {#backup}

Ejecute esto en la carpeta de su stack. Guarda la base de datos y su configuración:

```sh
mkdir -p backup-before-go
docker compose exec -T postgres pg_dump -U typetype typetype > backup-before-go/typetype.sql
cp .env docker-compose*.yml backup-before-go/
ls -lh backup-before-go
```

Con su propio archivo, cambie `postgres` por el nombre del servicio de su base de datos, y los dos `typetype` por el
usuario y el nombre de su base. Compruebe que `typetype.sql` no está vacío antes de seguir.

::: danger Conserve sus volúmenes
No ejecute nunca `docker compose down -v`: `-v` borra la base de datos. Quédese también en la misma carpeta, porque
Compose nombra los volúmenes a partir de ella.
:::

### Lo que no hace falta tocar {#unchanged}

- La base de datos, la caché, Garage, Token, Downloader y la aplicación web.
- `DATABASE_URL`, aunque empiece por `jdbc:`. El servidor Go la lee tal cual.
- `ALLOWED_ORIGINS`, los ajustes de inicio de sesión (OIDC), su dominio y su proxy inverso. El servidor sigue escuchando
  en el puerto 8080.

## Con el instalador {#switch}

```sh
curl -fsSL https://raw.githubusercontent.com/TypeType-Video/TypeType/main/scripts/install-stack.sh | bash -s -- --server go
```

Si su stack no está en `~/typetype-stack`, añada `--dir /ruta/de/su/stack`. El instalador añade `docker-compose.go.yml` a
sus archivos Compose, crea los secretos que faltan y reinicia el servidor. Conserva esta elección en las actualizaciones
siguientes. Continúe en [Comprobar que funciona](#verify).

## Archivos oficiales, a mano {#official-files}

Para un stack hecho con los archivos del repositorio TypeType, sin el instalador.

### 1. Obtenga los archivos actuales {#official-update}

```sh
git pull
```

`.env` y `docker-compose.override.yml` no se tocan. Si git se niega porque modificó `docker-compose.yml`, pase sus cambios
a `docker-compose.override.yml`, ejecute `git checkout docker-compose.yml` y repita el pull.

Si descargó los archivos sin git, sustituya todos los `docker-compose*.yml` salvo su override, y toda la carpeta
`scripts`, por los de la [rama main](https://github.com/TypeType-Video/TypeType).

### 2. Añada el archivo Go a su stack {#official-env}

El servidor Go es un archivo Compose más, `docker-compose.go.yml`. Añada estas líneas a `.env` para que todos los comandos
`docker compose` lo usen sin `-f`:

```dotenv
COMPOSE_FILE=docker-compose.yml:docker-compose.go.yml
TYPETYPE_SERVER=go
```

Indique todos los archivos que usa, con su override al final:

```dotenv
COMPOSE_FILE=docker-compose.yml:docker-compose.recommender.yml:docker-compose.twitch.yml:docker-compose.go.yml:docker-compose.override.yml
```

Si `.env` tiene `TYPETYPE_VERSION`, ponga la versión que quiera, o deje el valor vacío para seguir la última. Después mire
qué va a ejecutar Compose:

```sh
docker compose config --images
```

La lista debe contener `typetype-server-go`, y ningún `typetype-server` a secas.

### 3. Cree los secretos que faltan {#official-secrets}

```sh
./scripts/run-stack-init.sh
```

Desde la 1.23.0, crea la clave que protege los datos de los [plugins de cuenta](./plugins#accounts). Nunca sustituye un
secreto que ya tiene. Con una parte opcional o un override, indique su archivo para que el script use el mismo stack:

```sh
COMPOSE_RECOMMENDER_FILE=docker-compose.recommender.yml \
COMPOSE_TWITCH_FILE=docker-compose.twitch.yml \
COMPOSE_CUSTOM_FILE=docker-compose.override.yml \
  ./scripts/run-stack-init.sh
```

Deje solo las líneas de los archivos que tiene.

### 4. Arranque {#official-start}

```sh
docker compose pull
docker compose up -d --wait --wait-timeout 180
```

Continúe en [Comprobar que funciona](#verify).

## Su propio archivo Compose {#own-compose}

Para un archivo que escribió o copió usted, sea cual sea la herramienta que lo ejecuta. Solo cambia el servicio del
servidor.

### 1. Cambie la imagen y el healthcheck {#own-image}

```yaml
services:
  typetype-server:
    image: ghcr.io/typetype-video/typetype-server:1.22.0 # [!code --]
    image: ghcr.io/typetype-video/typetype-server-go:1.22.0 # [!code ++]
    healthcheck:
      test: ["CMD-SHELL", "wget -q -O /dev/null http://127.0.0.1:8080/health"] # [!code --]
      test: ["CMD", "/ko-app/typetype-server", "health"] # [!code ++]
```

::: warning Cambie los dos
La imagen Go contiene un solo programa y nada más: ni shell, ni `wget`, ni `curl`. Con el healthcheck antiguo el servidor
funciona bien, pero Docker lo marca como `unhealthy` y nunca arranca la aplicación web que lo espera. Es el error más
habitual.
:::

### 2. Quite lo que era para Java {#own-java}

Borre esto del servicio del servidor si lo tiene:

- `JAVA_TOOL_OPTIONS`, `JAVA_OPTS`, `-Xmx` y otras opciones de Java.
- Un `command` o un `entrypoint` que ejecuta `java`.
- `user: typetype`: ese usuario no existe en la imagen Go.
- Una carpeta montada para recoger archivos de registro. El servidor escribe sus registros en la salida del contenedor.

Puede bajar un límite de memoria pensado para Java. Deje al menos 512 MB para una instancia pequeña.

### 3. Mantenga legibles sus secretos {#own-secrets}

Conserve los mismos valores de `YOUTUBE_SESSION_ENCRYPTION_KEY`, `BILIBILI_SESSION_ENCRYPTION_KEY`,
`TWITCH_TOKEN_ENCRYPTION_KEY` y `JWT_SECRET` si los definió. Con otra clave, habrá que volver a conectar las cuentas de
YouTube, BiliBili o Twitch.

Si da un secreto como archivo (`..._FILE`), el servidor tiene que poder leerlo. La imagen Go funciona con el usuario
`65532`, no con el de la imagen Kotlin. Haga legible el archivo (`chmod 0444`) o ponga su propietario en `user:`:

```yaml
    user: "1000:1000"
```

Un secreto que el servidor no puede leer cuenta como ausente: el servidor arranca, pero la función que lo necesita queda
desactivada.

Desde la 1.23.0, añada una clave para los [plugins de cuenta](./plugins#accounts) y consérvela siempre:

```sh
openssl rand -base64 48 | tr -d '\n'
```

```yaml
    environment:
      PLUGIN_SECRET_ENCRYPTION_KEY: "el valor que acaba de crear"
```

Sin ella, todo lo demás funciona y solo los plugins de cuenta quedan desactivados.

### 4. Arranque {#own-start}

```sh
docker compose pull
docker compose up -d
```

- **Portainer, Dockge y herramientas similares**: haga los mismos cambios en el editor del stack y después actualícelo o
  vuelva a desplegarlo. Edite el stack existente, no cree uno nuevo: arrancaría con una base de datos vacía.
- **Watchtower, Renovate y otros actualizadores**: siguen una etiqueta, nunca un nombre de imagen nuevo. El nombre lo
  tiene que cambiar usted.
- **Kubernetes**: sustituya las sondas por comando por un `httpGet` a la ruta `/health`, puerto `8080`.

### El servicio completo {#own-example}

Un servicio completo para el servidor Go, para comparar con el suyo:

```yaml
services:
  typetype-server:
    image: ghcr.io/typetype-video/typetype-server-go:latest
    environment:
      DATABASE_URL: jdbc:postgresql://postgres:5432/typetype
      DATABASE_USER: typetype
      DATABASE_PASSWORD: su-contrasena
      DRAGONFLY_URL: redis://dragonfly:6379
      ALLOWED_ORIGINS: https://watch.example.com
      SUBTITLE_SERVICE_URL: http://typetype-token:8081
      DOWNLOADER_SERVICE_URL: http://typetype-downloader:18093
      YOUTUBE_SESSION_ENCRYPTION_KEY: la-clave-que-ya-tiene
      PLUGIN_SECRET_ENCRYPTION_KEY: el-valor-del-paso-3
    depends_on:
      postgres:
        condition: service_healthy
    healthcheck:
      test: ["CMD", "/ko-app/typetype-server", "health"]
      interval: 5s
      timeout: 3s
      retries: 12
    restart: unless-stopped
```

## Desde el código fuente {#from-source}

El repositorio llamado `TypeType-Server` contiene ahora el servidor Go, así que `git pull` en un clon antiguo no funciona.
Haga un clon nuevo:

```sh
git clone https://github.com/TypeType-Video/TypeType-Server.git typetype-server-go
cd typetype-server-go
docker build -t my-typetype-server .
```

En una imagen construida con ese `Dockerfile` el programa está en `/typetype-server`, así que el healthcheck es
`["CMD", "/typetype-server", "health"]`. Para compilar sin Docker, consulte [Servidor](/es/developers/server#build).

El código antiguo se puede seguir leyendo en
[TypeType-Server-Kotlin](https://github.com/TypeType-Video/TypeType-Server-Kotlin).

## Comprobar que funciona {#verify}

```sh
docker compose ps
docker compose logs --tail 20 typetype-server
```

1. El servidor está `healthy` y su imagen es `typetype-server-go`.
2. Los registros muestran una línea con `msg=ready`.
3. La aplicación web se abre y su sesión sigue iniciada.
4. Un vídeo se reproduce, y su historial, sus suscripciones y sus listas están ahí.
5. La consola de administración muestra los mismos usuarios y ajustes.

Cuando todo vaya bien, puede borrar la imagen antigua y liberar unos 315 MB. Ponga la versión que tenía:

```sh
docker image rm ghcr.io/typetype-video/typetype-server:1.22.0
```

## Si algo va mal {#problems}

| Lo que ve | Por qué | Qué hacer |
| --- | --- | --- |
| El servidor está `unhealthy` y la aplicación web no arranca | El healthcheck antiguo busca un shell: `exec: "/bin/sh": no such file or directory` | Use el [healthcheck nuevo](#own-image) |
| `manifest unknown` al descargar | No hay imagen Go antes de 1.21.0 ni imagen Kotlin después de 1.22.0 | Ponga en `TYPETYPE_VERSION` una [versión](https://github.com/TypeType-Video/TypeType/releases) que exista |
| Sigue funcionando el servidor Kotlin | Falta `docker-compose.go.yml` en el comando | Defina [`COMPOSE_FILE`](#official-env) en `.env` |
| TypeType pide crear la primera cuenta | Compose creó un volumen nuevo y vacío: otra carpeta u otro nombre de proyecto | Pare el stack, vuelva a la carpeta del antiguo y arranque desde ahí |
| `unable to find user typetype` | `user:` viene de la imagen Kotlin | [Quítelo](#own-java) |
| `ALLOWED_ORIGINS environment variable must be set` | El servidor no recibió ningún entorno | Revise `environment` en el servicio |
| `server stopped` con `failed to connect` | El servidor no llega a la base de datos | Revise `DATABASE_URL`, el usuario, la contraseña y la red |
| Las cuentas de YouTube están desconectadas, o los plugins de cuenta desactivados | Cambió una clave, o su archivo no se puede leer | Vea [Mantenga legibles sus secretos](#own-secrets) |
| `docker exec ... sh` falla | La imagen Go no tiene shell | Lea los registros: `docker compose logs typetype-server` |

¿Sigue bloqueado? [Infórmelo](./reporting-issues) con los registros, sin sus secretos.

## Qué cambia {#changes}

| | Servidor Kotlin | Servidor Go |
| --- | --- | --- |
| Imagen | `typetype-server`, unos 315 MB | `typetype-server-go`, de 30 a 45 MB |
| Memoria en reposo | Unos 330 MB | Unos 40 MB, y unos 200 MB en uso |
| Healthcheck | `wget` en un shell | `/ko-app/typetype-server health` |
| Usuario en el contenedor | `typetype` | `65532`, o el que ponga en `user:` |

- En su primer arranque, el servidor Go añade las tablas que necesita, como `go_schema_state` y las de los plugins. Sus
  datos se quedan donde están.
- Estos ajustes eran del servidor Kotlin y ya no hacen nada. Puede borrarlos: `YOUTUBE_OPENS_PER_MINUTE`,
  `YOUTUBE_SESSION_RENEWAL`, `YOUTUBE_LIVE_PROBE`, `YOUTUBE_REQUEST_LOG`, `STREAM_PREVIEWS`,
  `SABR_INITIALIZATION_RANGE`, `EXTRACTOR_SIMULTANEOUS_REQUESTS_PER_HOST` y `EXTRACTOR_HTTP_VERSION`.

## Volver atrás en una urgencia {#go-back}

El servidor Kotlin sigue pudiendo leer la base de datos después del servidor Go, así que no necesita la copia para esto.
Úselo solo mientras espera una corrección: se queda en 1.22.0 y no recibe actualizaciones de seguridad.

- **Con el instalador**: vuelva a ejecutarlo con `--server kotlin` en lugar de `--server go`.
- **Archivos oficiales**: quite `docker-compose.go.yml` de `COMPOSE_FILE` en `.env`, ponga `TYPETYPE_SERVER=kotlin` y
  `TYPETYPE_SERVER_IMAGE=ghcr.io/typetype-video/typetype-server:1.22.0`, y ejecute `docker compose up -d`.
- **Su propio archivo**: vuelva a poner la imagen antigua, `ghcr.io/typetype-video/typetype-server:1.22.0`, y el
  healthcheck antiguo.

Después, [dígame qué falló](./reporting-issues) para que pueda corregirlo.
