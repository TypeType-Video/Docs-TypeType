# Server

The server is [TypeType-Server-Go](https://github.com/TypeType-Video/TypeType-Server-Go): one static Go binary that
serves the API, extracts YouTube, Bilibili and NicoNico, runs the SABR playback sessions, keeps the accounts, and runs
the plugins. It is licensed under AGPL-3.0.

## Code layout {#layout}

| Path | What it holds |
| --- | --- |
| `cmd/typetype-server` | The server entry point |
| `cmd/typetype-plugin` | The plugin tool: validate, test and run a plugin, print the protocol reference |
| `internal/api` | HTTP routes, one file per area, and the router |
| `internal/auth` | Passwords, access and refresh tokens, OIDC |
| `internal/youtube`, `internal/sabr` | YouTube extraction and SABR sessions |
| `internal/bilibili`, `internal/niconico` | The other built-in services |
| `internal/plugins` | The WebAssembly plugin engine, its catalog and its admin actions |
| `internal/db`, `internal/store` | Schema, migrations and data access |
| `internal/cache` | Dragonfly access |
| `internal/netguard` | Refuses outbound requests to private addresses |
| `internal/config` | Environment variables |
| `api/` | The OpenAPI contract the server answers |

## Build and run {#build}

You need Go 1.27, PostgreSQL and Dragonfly.

```sh
go build -o bin/typetype-server ./cmd/typetype-server
DATABASE_URL=jdbc:postgresql://127.0.0.1:5432/typetype DRAGONFLY_URL=redis://127.0.0.1:6379 \
  JWT_SECRET=change-me ALLOWED_ORIGINS=http://localhost:5173 bin/typetype-server
```

The server listens on port 8080 and answers both `/api/...` and the same paths without the prefix, so it works
behind the web container's proxy or alone. Check it with `curl http://localhost:8080/instance`.

## Configuration {#configuration}

The server reads environment variables. [Configuration](/self-hosting/configuration) lists the stack settings; the
ones the server reads itself are:

| Variable | Default | Purpose |
| --- | --- | --- |
| `PORT` | `8080` | Listening port |
| `DATABASE_URL`, `DATABASE_USER`, `DATABASE_PASSWORD` | local `typetype` | PostgreSQL |
| `DRAGONFLY_URL` | `redis://localhost:6379` | Dragonfly, through the Redis protocol |
| `JWT_SECRET` | random | Signs the access tokens; without it, sign-ins end at every restart |
| `ALLOWED_ORIGINS` | required | Comma-separated origins allowed to call the API from a browser, or `*` |
| `SUBTITLE_SERVICE_URL` | `http://typetype-token:8081` | TypeType-Token |
| `YOUTUBE_TOKEN_SERVICE_URL` | `SUBTITLE_SERVICE_URL` | TypeType-Token for YouTube sign-in, when it runs apart |
| `YOUTUBE_OUTBOUND_PROXY_URL` | | Proxy for every request to YouTube |
| `DOWNLOADER_SERVICE_URL` | `http://typetype-downloader:18093` | TypeType-Downloader |
| `PLUGINS_OFFICIAL_INDEX_URL`, `PLUGINS_COMMUNITY_INDEX_URL` | TypeType-Plugins | Plugin indexes |
| `PLUGINS_OUTBOUND_PROXY_URL` | | Proxy for every request a plugin makes |
| `PLUGINS_CACHE_DIR` | system temporary directory | Compiled plugin cache |

## Database and migrations {#database}

`internal/db/schema.sql` creates the tables of a fresh database and `internal/db/migrations.sql` brings an older one
up to date, in order, on every start. They leave the schema exactly as the Kotlin server does, so both servers can
share one database; the Go server only adds its own `go_schema_state` table. A schema change goes at the end of
`migrations.sql` and must be safe to run twice (`IF NOT EXISTS`).

## API and authentication {#api}

`api/openapi.yaml` is the contract the clients rely on. Each route is registered in `internal/api` with
`rt.Handle(method, path, handler)` and wrapped by one of three guards:

| Guard | Who may call |
| --- | --- |
| none | Anyone; some routes still read the account when a token is sent |
| `authed` | A signed-in user, with `Authorization: Bearer <access token>` |
| `adminOnly` | An administrator |

An access token is short-lived. The refresh token comes as the `refresh_token` cookie; `POST /auth/refresh` returns
a new access token and rotates the cookie. Apps that cannot keep cookies send it in the body as `{"token": ...}`.

Errors are JSON: `{"error": message, "code": code, "requestId": id}`. The `code` is stable and the apps translate
it; the `requestId` is in the server logs.

## Outbound network {#network}

The server reaches YouTube, Bilibili, NicoNico and plugin sites directly, or through `YOUTUBE_OUTBOUND_PROXY_URL` and
`PLUGINS_OUTBOUND_PROXY_URL`. Plugin requests are checked by `internal/netguard`: a name that resolves to a private,
loopback or link-local address is refused, before and after every redirect.

## Tests and conventions {#tests}

```sh
go vet ./...
go test -race ./...
CGO_ENABLED=0 go build ./cmd/typetype-server
```

- Keep the API and the JSON identical to what the clients expect; a change to a route changes `api/openapi.yaml`.
- One responsibility per file; split a file before it grows past a few hundred lines.
- Comment only what the code cannot say, such as a behaviour of YouTube the code depends on.
- No CGO: the image is a static binary on distroless.
