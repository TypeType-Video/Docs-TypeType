# Server

The server is [TypeType-Server](https://github.com/TypeType-Video/TypeType-Server): one static Go binary that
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
| `internal/portability` | Imports from YouTube Takeout and other apps, and account exports |
| `internal/recommend`, `internal/recommender` | Home recommendations, and the link to the optional recommender |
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
| `YOUTUBE_HEALTH_CHECK_ENABLED` | `true` | Checks at startup and in the background that YouTube still plays. `false` turns them off: sessions are then renewed only when a video asks for it |
| `DOWNLOADER_SERVICE_URL` | `http://typetype-downloader:18093` | TypeType-Downloader |
| `PLUGINS_OFFICIAL_INDEX_URL`, `PLUGINS_COMMUNITY_INDEX_URL` | TypeType-Plugins | Plugin indexes |
| `PLUGINS_OUTBOUND_PROXY_URL` | | Proxy for every request a plugin makes |
| `PLUGINS_CACHE_DIR` | system temporary directory | Compiled plugin cache |

## Database and migrations {#database}

`internal/db/schema.sql` creates the tables of a fresh database and `internal/db/migrations.sql` brings an older one
up to date, in order, on every start. They only add to what the archived Kotlin server left: new tables and columns, never
a change that would stop it from reading the database. A schema change goes at the end of `migrations.sql` and must be safe
to run twice (`IF NOT EXISTS`).

## Cache {#cache}

`internal/cache` reaches Dragonfly through the Redis protocol. It holds what may be lost: stream and search caches,
SABR session state, sign-in codes, guest traces and rate counters. Nothing there has to survive a Dragonfly
restart.

## YouTube and SABR {#youtube}

`internal/youtube` extracts videos, channels, search, comments and trending pages. `internal/sabr` runs the playback
sessions: it asks [Token](/developers/live-and-token#token) for the session metadata and a PO token, pulls the
segments of the formats a player asks for, keeps a bounded window of them in memory, and recovers when YouTube ends
a session. The routes are in `internal/api/sabr*.go` and `streams.go`. [Playback & downloads](/project/playback)
describes the whole path.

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

## Accounts {#accounts}

`internal/auth` keeps the users: passwords hashed with Argon2id, access tokens, refresh tokens, OIDC and profiles.
A guest account (`POST /auth/guest`) has settings and history on the server but no password. Another device signs in
with a code: it calls `/auth/device/start`, the person approves the code on `/link`, and the device gets its tokens
from `/auth/device/token`.

## Sessions and presence {#sessions}

The apps tell the server who is connected and what plays:

| Route | When |
| --- | --- |
| `POST /sessions/activity` | The app is open: client, device, version |
| `POST /sessions/playback/start` | A video or a live starts |
| `POST /sessions/playback/progress` | Regularly while it plays, and on pause, seek or speed change |
| `POST /sessions/playback/stop` | Playback ends |

The playback body carries `deviceId`, `videoUrl`, `title`, `thumbnail`, `channelName`, `channelUrl`, `positionMs`,
`durationMs` (null for a live), `paused`, `isLive` and `playbackSpeed`. The server keeps it in memory only: it feeds
the admin view of active sessions, `GET /presence/now-playing` for a personal key with the `presence:read` scope, and
the [plugins linked to accounts](/developers/plugins/account-plugins) the user turned on. Nothing of it survives a
restart.

## Notifications {#notifications}

- **New videos.** The notification list is built from the subscription feed: new videos of the channels whose bell
  is on. Read marks are stored per user.
- **Twitch lives.** For a user with a linked Twitch account, the server asks [Live](/developers/live-and-token#live)
  which followed channels are live, every 120 seconds by default
  (`TYPE_TYPE_TWITCH_LIVE_NOTIFICATIONS_INTERVAL_SECONDS`), and records each stream that started since. A user can
  turn this off, or mute one channel.
- **Push.** Devices register a UnifiedPush endpoint (`POST /notifications/push/devices`). The server encrypts each
  message for that device (Web Push, RFC 8291), so the push provider cannot read it, and the device acknowledges it.
  New videos are checked every 300 seconds by default (`TYPE_TYPE_PUSH_NOTIFICATIONS_INTERVAL_SECONDS`); a delivery
  not acknowledged is retried after 30 seconds, three times at most. Twitch lives are pushed as soon as they are
  recorded.

## Plugins {#plugins}

`internal/plugins` runs the [plugins](/developers/plugins/) in WebAssembly with Extism on wazero: the catalog and
its indexes, installation and the admin's approval of hosts, the sandbox and its limits, `tt_http_fetch` behind
`internal/netguard`, the circuit breaker that pauses a failing plugin, the rollback of a bad update, and the
encrypted store of what users give [plugins linked to accounts](/developers/plugins/account-plugins)
(`PLUGIN_SECRET_ENCRYPTION_KEY`, or a file named by `PLUGIN_SECRET_ENCRYPTION_KEY_FILE`).

## Outbound network {#network}

The server reaches YouTube, Bilibili, NicoNico and plugin sites directly, or through `YOUTUBE_OUTBOUND_PROXY_URL` and
`PLUGINS_OUTBOUND_PROXY_URL`. Plugin requests are checked by `internal/netguard`: a name that resolves to a private,
loopback or link-local address is refused, before and after every redirect.

## Add a route {#add-route}

1. Write the handler in the file of its area in `internal/api`, or a new file for a new area, and register it in
   that area's `...Routes(rt *Router)` function; a new area's function is called from `Routes` in `server.go`.
2. Wrap it in the guard it needs (`authed`, `adminOnly`), and answer errors with `httpx.Error` and a stable `code`.
3. Describe it, with its `security`, in `api/openapi.yaml` and the file of its area under
   `api/openapi/paths`.
4. Test it, with the database when it reads or writes one (below).

## Tests and conventions {#tests}

```sh
go vet ./...
go test -race ./...
CGO_ENABLED=0 go build ./cmd/typetype-server
```

Tests that need PostgreSQL read `TEST_DATABASE_URL` and are skipped without it. Point it at a throwaway database,
never at one in use:

```sh
TEST_DATABASE_URL='postgres://typetype:typetype@127.0.0.1:5433/typetype_test?sslmode=disable' go test ./internal/...
```

- Keep the API and the JSON identical to what the clients expect; a change to a route changes `api/openapi.yaml`.
- One responsibility per file; split a file before it grows past a few hundred lines.
- Comment only what the code cannot say, such as a behaviour of YouTube the code depends on.
- No CGO: the image is a static binary on distroless.
