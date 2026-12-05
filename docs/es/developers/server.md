# Servidor

El servidor es [TypeType-Server-Go](https://github.com/TypeType-Video/TypeType-Server-Go): un único binario estático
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
| `DOWNLOADER_SERVICE_URL` | `http://typetype-downloader:18093` | TypeType-Downloader |
| `PLUGINS_OFFICIAL_INDEX_URL`, `PLUGINS_COMMUNITY_INDEX_URL` | TypeType-Plugins | Índices de plugins |
| `PLUGINS_OUTBOUND_PROXY_URL` | | Proxy para cada petición de un plugin |
| `PLUGINS_CACHE_DIR` | directorio temporal del sistema | Caché de plugins compilados |

## Base de datos y migraciones {#database}

`internal/db/schema.sql` crea las tablas de una base nueva e `internal/db/migrations.sql` actualiza una más antigua, en
orden, en cada arranque. Ambos dejan el esquema exactamente como el servidor Kotlin, así que los dos servidores pueden
compartir una base; el servidor Go solo añade su propia tabla `go_schema_state`. Un cambio de esquema va al final de
`migrations.sql` y debe poder ejecutarse dos veces (`IF NOT EXISTS`).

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

## Red saliente {#network}

El servidor llega a YouTube, Bilibili, NicoNico y a los sitios de los plugins directamente, o mediante
`YOUTUBE_OUTBOUND_PROXY_URL` y `PLUGINS_OUTBOUND_PROXY_URL`. `internal/netguard` revisa las peticiones de los plugins:
un nombre que se resuelve a una dirección privada, de bucle local o de enlace local se rechaza, antes y después de cada
redirección.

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
