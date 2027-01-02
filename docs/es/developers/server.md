# Servidor

El servidor es [TypeType-Server](https://github.com/TypeType-Video/TypeType-Server): un único binario estático
de Go que sirve la API, extrae YouTube, Bilibili y NicoNico, mantiene las sesiones de reproducción SABR, guarda las
cuentas y ejecuta los plugins. Tiene licencia AGPL-3.0.

## Organización del código {#layout}

| Ruta | Contenido |
| --- | --- |
| `cmd/typetype-server` | El punto de entrada del servidor |
| `cmd/typetype-plugin` | La herramienta de plugins: validar, probar y ejecutar un plugin, imprimir la referencia del protocolo |
| `internal/api` | Las rutas HTTP, un archivo por área, y el enrutador |
| `internal/auth` | Contraseñas, tokens de acceso y de renovación, OIDC |
| `internal/youtube`, `internal/sabr` | Extracción de YouTube y sesiones SABR |
| `internal/bilibili`, `internal/niconico` | Los demás servicios integrados |
| `internal/plugins` | El motor de plugins WebAssembly, su catálogo y sus acciones de administración |
| `internal/db`, `internal/store` | Esquema, migraciones y acceso a los datos |
| `internal/portability` | Importaciones desde YouTube Takeout y otras apps, y exportaciones de cuenta |
| `internal/recommend`, `internal/recommender` | Recomendaciones de la portada, y el enlace con el recommender opcional |
| `internal/cache` | Acceso a Dragonfly |
| `internal/netguard` | Rechaza las peticiones salientes a direcciones privadas |
| `internal/config` | Variables de entorno |
| `api/` | El contrato OpenAPI que cumple el servidor |

## Compilar y ejecutar {#build}

Necesita Go 1.27, PostgreSQL y Dragonfly.

```sh
go build -o bin/typetype-server ./cmd/typetype-server
DATABASE_URL=jdbc:postgresql://127.0.0.1:5432/typetype DRAGONFLY_URL=redis://127.0.0.1:6379 \
  JWT_SECRET=change-me ALLOWED_ORIGINS=http://localhost:5173 bin/typetype-server
```

El servidor escucha en el puerto 8080 y responde tanto a `/api/...` como a las mismas rutas sin prefijo, así que
funciona detrás del proxy del contenedor web o solo. Compruébelo con `curl http://localhost:8080/instance`.

## Configuración {#configuration}

El servidor lee variables de entorno. [Configuración](/es/self-hosting/configuration) enumera los ajustes del stack;
los que el servidor lee por sí mismo son:

| Variable | Por defecto | Función |
| --- | --- | --- |
| `PORT` | `8080` | Puerto de escucha |
| `DATABASE_URL`, `DATABASE_USER`, `DATABASE_PASSWORD` | `typetype` local | PostgreSQL |
| `DRAGONFLY_URL` | `redis://localhost:6379` | Dragonfly, mediante el protocolo Redis |
| `JWT_SECRET` | aleatorio | Firma los tokens de acceso; sin él, las sesiones terminan en cada reinicio |
| `ALLOWED_ORIGINS` | obligatorio | Orígenes separados por comas que pueden llamar a la API desde un navegador, o `*` |
| `SUBTITLE_SERVICE_URL` | `http://typetype-token:8081` | TypeType-Token |
| `YOUTUBE_TOKEN_SERVICE_URL` | `SUBTITLE_SERVICE_URL` | TypeType-Token para el inicio de sesión de YouTube, si funciona aparte |
| `YOUTUBE_OUTBOUND_PROXY_URL` | | Proxy para cada petición a YouTube |
| `YOUTUBE_HEALTH_CHECK_ENABLED` | `true` | Comprueba al arrancar y en segundo plano que YouTube sigue reproduciendo. `false` lo desactiva: una sesión solo se renueva cuando un vídeo lo necesita |
| `DOWNLOADER_SERVICE_URL` | `http://typetype-downloader:18093` | TypeType-Downloader |
| `PLUGINS_OFFICIAL_INDEX_URL`, `PLUGINS_COMMUNITY_INDEX_URL` | TypeType-Plugins | Índices de plugins |
| `PLUGINS_OUTBOUND_PROXY_URL` | | Proxy para cada petición de un plugin |
| `PLUGINS_CACHE_DIR` | directorio temporal del sistema | Caché de plugins compilados |

## Base de datos y migraciones {#database}

`internal/db/schema.sql` crea las tablas de una base nueva e `internal/db/migrations.sql` actualiza una más antigua, en
orden, en cada arranque. Solo añaden a lo que dejó el servidor Kotlin archivado: tablas y columnas nuevas, nunca un cambio
que le impida leer la base. Un cambio de esquema va al final de
`migrations.sql` y debe poder ejecutarse dos veces (`IF NOT EXISTS`).

## Caché {#cache}

`internal/cache` habla con Dragonfly por el protocolo Redis. Guarda lo que se puede perder: cachés de streams y de
búsqueda, el estado de las sesiones SABR, los códigos de inicio de sesión, los rastros de invitados y los contadores
de límites. Nada de eso tiene que sobrevivir a un reinicio de Dragonfly.

## YouTube y SABR {#youtube}

`internal/youtube` extrae vídeos, canales, búsquedas, comentarios y tendencias. `internal/sabr` lleva las sesiones de
reproducción: pide a [Token](/es/developers/live-and-token#token) los metadatos de la sesión y un PO token, descarga
los segmentos de los formatos que pide el reproductor, guarda una ventana limitada en memoria y se recupera cuando
YouTube corta una sesión. Las rutas están en `internal/api/sabr*.go` y `streams.go`.
[Reproducción y descargas](/es/project/playback) describe todo el camino.

## API y autenticación {#api}

`api/openapi.yaml` es el contrato del que dependen los clientes. Cada ruta se registra en `internal/api` con
`rt.Handle(method, path, handler)` y pasa por una de tres guardas:

| Guarda | Quién puede llamar |
| --- | --- |
| ninguna | Cualquiera; algunas rutas leen igualmente la cuenta si se envía un token |
| `authed` | Una persona con la sesión iniciada, con `Authorization: Bearer <token de acceso>` |
| `adminOnly` | Un administrador |

Un token de acceso dura poco. El token de renovación llega en la cookie `refresh_token`; `POST /auth/refresh` devuelve un
token de acceso nuevo y rota la cookie. Las apps que no pueden guardar cookies lo envían en el cuerpo como
`{"token": ...}`.

Los errores son JSON: `{"error": message, "code": code, "requestId": id}`. El `code` es estable y las apps lo traducen;
el `requestId` aparece en los registros del servidor.

## Cuentas {#accounts}

`internal/auth` guarda los usuarios: contraseñas con hash Argon2id, tokens de acceso, tokens de refresco, OIDC y
perfiles. Una cuenta de invitado (`POST /auth/guest`) tiene ajustes e historial en el servidor, sin contraseña. Otro
dispositivo inicia sesión con un código: llama a `/auth/device/start`, la persona aprueba el código en `/link`, y el
dispositivo recibe sus tokens por `/auth/device/token`.

## Sesiones y presencia {#sessions}

Las apps dicen al servidor quién está conectado y qué se reproduce:

| Ruta | Cuándo |
| --- | --- |
| `POST /sessions/activity` | La app está abierta: cliente, dispositivo, versión |
| `POST /sessions/playback/start` | Empieza un vídeo o un directo |
| `POST /sessions/playback/progress` | Con regularidad durante la reproducción, y en cada pausa, salto o cambio de velocidad |
| `POST /sessions/playback/stop` | La reproducción termina |

El cuerpo lleva `deviceId`, `videoUrl`, `title`, `thumbnail`, `channelName`, `channelUrl`, `positionMs`,
`durationMs` (null en un directo), `paused`, `isLive` y `playbackSpeed`. El servidor lo guarda solo en memoria:
alimenta la vista de administración de sesiones activas, `GET /presence/now-playing` para una clave personal con el
alcance `presence:read`, y los [plugins vinculados a una cuenta](/es/developers/plugins/account-plugins) que la
persona activó. Nada de eso sobrevive a un reinicio.

## Notificaciones {#notifications}

- **Vídeos nuevos.** La lista se construye a partir del feed de suscripciones: los vídeos nuevos de los canales con
  la campana activada. Las marcas de leído se guardan por usuario.
- **Directos de Twitch.** Para un usuario con Twitch vinculado, el servidor pregunta a
  [Live](/es/developers/live-and-token#live) qué canales seguidos están en directo, cada 120 segundos por defecto
  (`TYPE_TYPE_TWITCH_LIVE_NOTIFICATIONS_INTERVAL_SECONDS`), y registra cada directo empezado desde entonces. La
  persona puede desactivarlo, o silenciar un canal.
- **Push.** Los dispositivos registran una dirección UnifiedPush (`POST /notifications/push/devices`). El servidor
  cifra cada mensaje para ese dispositivo (Web Push, RFC 8291), así que el proveedor de push no puede leerlo, y el
  dispositivo confirma la recepción. Los vídeos nuevos se comprueban cada 300 segundos por defecto
  (`TYPE_TYPE_PUSH_NOTIFICATIONS_INTERVAL_SECONDS`); un envío sin confirmar se reintenta a los 30 segundos, tres veces
  como mucho. Los directos de Twitch se envían en cuanto se registran.

## Plugins {#plugins}

`internal/plugins` ejecuta los [plugins](/es/developers/plugins/) en WebAssembly con Extism sobre wazero: el catálogo
y sus índices, la instalación y la aprobación de hosts por el administrador, el sandbox y sus límites,
`tt_http_fetch` detrás de `internal/netguard`, el cortacircuitos que pausa un plugin que falla, la vuelta atrás de
una mala actualización, y el almacenamiento cifrado de lo que las personas dan a los
[plugins vinculados a una cuenta](/es/developers/plugins/account-plugins) (`PLUGIN_SECRET_ENCRYPTION_KEY`, o un
archivo indicado por `PLUGIN_SECRET_ENCRYPTION_KEY_FILE`).

## Red saliente {#network}

El servidor llega a YouTube, Bilibili, NicoNico y a los sitios de los plugins directamente, o mediante
`YOUTUBE_OUTBOUND_PROXY_URL` y `PLUGINS_OUTBOUND_PROXY_URL`. `internal/netguard` revisa las peticiones de los plugins:
un nombre que se resuelve a una dirección privada, de bucle local o de enlace local se rechaza, antes y después de cada
redirección.

## Añadir una ruta {#add-route}

1. Escribir el handler en el archivo de su área en `internal/api`, o en un archivo nuevo para un área nueva, y
   registrarlo en la función `...Routes(rt *Router)` de esa área; la de un área nueva se llama desde `Routes` en
   `server.go`.
2. Envolverlo en la protección que necesita (`authed`, `adminOnly`), y responder a los errores con `httpx.Error` y un
   `code` estable.
3. Describirla, con su `security`, en `api/openapi.yaml` y en el archivo de su área bajo `api/openapi/paths`.
4. Probarla, con la base de datos cuando lee o escribe en una (más abajo).

Las pruebas que necesitan PostgreSQL leen `TEST_DATABASE_URL` y se omiten sin ella. Apúntela a una base desechable,
nunca a una en uso:

```sh
TEST_DATABASE_URL='postgres://typetype:typetype@127.0.0.1:5433/typetype_test?sslmode=disable' go test ./internal/...
```

## Pruebas y convenciones {#tests}

```sh
go vet ./...
go test -race ./...
CGO_ENABLED=0 go build ./cmd/typetype-server
```

- Mantenga la API y el JSON idénticos a lo que esperan los clientes; cambiar una ruta cambia `api/openapi.yaml`.
- Una responsabilidad por archivo; divida un archivo antes de que supere unos cientos de líneas.
- Comente solo lo que el código no puede decir, como un comportamiento de YouTube del que depende el código.
- Sin CGO: la imagen es un binario estático sobre distroless.
