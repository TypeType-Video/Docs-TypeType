# Configuration

The supported stack reads deployment choices from `.env`. The installer creates and
updates this file for you. For a manual installation, copy `.env.example`, replace
the values called out below, and keep the file out of source control.

Not every internal service variable belongs in `.env`: the central Compose file
derives internal URLs and passes only supported settings to each container. Use a
Compose override when building a custom topology.

## Web and diagnostic ports {#ports}

| Variable | Default | Purpose |
| --- | --- | --- |
| `HOST_PORT_WEB` | `8082` | Public web container; nginx serves the app, API, WebSockets, SABR, and downloads |
| `HOST_BIND_SERVER` | `127.0.0.1` | Host address for the Server diagnostic port |
| `HOST_PORT_SERVER` | `8080` | Server diagnostic and direct API port |
| `HOST_BIND_TOKEN` | `127.0.0.1` | Host address for the Token diagnostic port |
| `HOST_PORT_TOKEN` | `8081` | Token health and version port |
| `HOST_BIND_GARAGE_S3` | `127.0.0.1` | Host address for Garage provisioning and diagnostics |
| `HOST_PORT_GARAGE_S3` | `3900` | Garage S3 port |

Only `HOST_PORT_WEB` needs public ingress. Keep the other host bindings on loopback
unless a specific trusted network needs them. Downloader, PostgreSQL, and Dragonfly
have no stable host port in the supported Compose file.

Beta uses the corresponding `HOST_PORT_*_BETA` and `HOST_BIND_*_BETA` values. See
[Beta and main](./beta-and-main).

## Allowed browser origins

| Variable | Default | Purpose |
| --- | --- | --- |
| `ALLOWED_ORIGINS` | localhost development URLs | Comma-separated browser origins allowed to call Server |

An origin is the scheme, host, and optional port, without a path or trailing slash:

```dotenv
ALLOWED_ORIGINS=https://watch.example.com,http://192.0.2.10:8082
```

The browser origin must match exactly. A page can load normally while registration,
login, or other API actions fail with an empty `403` if this value is wrong. After a
change, recreate Server:

```sh
docker compose up -d --force-recreate typetype-server
```

This diagnostic was confirmed through
[hulmgulm's first-admin report](https://github.com/TypeType-Video/TypeType/discussions/151).

## Account sessions

| Variable | Default | Purpose |
| --- | --- | --- |
| `AUTH_SESSION_TTL_DAYS` | `30` | Refresh-session lifetime in days, clamped to `1`–`365` |
| `AUTH_ALLOW_INSECURE_COOKIES` | `false` | Allows refresh cookies over plain HTTP with `SameSite=Lax` |

Access tokens always last one hour. A valid refresh session renews them silently, so
`AUTH_SESSION_TTL_DAYS` controls how long an account can remain signed in without a
new login.

Keep `AUTH_ALLOW_INSECURE_COOKIES=false` for HTTPS and every public deployment. Set
it to `true` only when a trusted local-only instance must run over plain HTTP. This
weakens transport security; see [Session lifetime](./authentication#session-lifetime).

Recreate Server after changing either value:

```sh
docker compose up -d --force-recreate typetype-server
```

## Database and cache

The bundled PostgreSQL service uses these values:

| Variable | Default | Purpose |
| --- | --- | --- |
| `POSTGRES_DB` | `typetype` | Main application database |
| `POSTGRES_USER` | `typetype` | PostgreSQL user |
| `POSTGRES_PASSWORD` | `typetype` | PostgreSQL password; replace for a real deployment |
| `DRAGONFLY_URL` | `redis://dragonfly:6379` | Server cache URL |
| `DRAGONFLY_MAX_MEMORY` | `2gb` | Memory the cache may use. Full, it forgets its oldest entries instead of refusing new ones. |
| `DRAGONFLY_THREADS` | `4` | Cache threads. Dragonfly needs 256 MB of `DRAGONFLY_MAX_MEMORY` per thread and does not start with less. |

`POSTGRES_DB`, `POSTGRES_USER`, and `POSTGRES_PASSWORD` are the stack-level source of
truth. Compose derives Server's `DATABASE_*` values and Downloader's `DB_URL` from
them. Change the PostgreSQL values once rather than duplicating a password across
several service-specific variables.

Choose these values before the first start. After PostgreSQL has initialised its
volume, changing `.env` alone does not change the password of the existing database
role.

This arrangement follows the inconsistency identified by
[arcoast in discussion #123](https://github.com/TypeType-Video/TypeType/discussions/123).

For an external database, set `DATABASE_URL`, `DATABASE_USER`, and
`DATABASE_PASSWORD` for Server and `DB_URL`, `DB_USER`, and `DB_PASSWORD` for
Downloader with a Compose override. Both URLs use the JDBC form, for example
`jdbc:postgresql://db.example:5432/typetype_downloader`; the user and password stay
in their own variables.
The Downloader needs its own `typetype_downloader` database in the current design.

## Downloads and Garage

| Variable | Default | Purpose |
| --- | --- | --- |
| `DOWNLOADER_S3_ACCESS_KEY` | placeholder | Garage access key; must start with `GK` |
| `DOWNLOADER_S3_SECRET_KEY` | placeholder | Garage access-key secret |
| `GARAGE_RPC_SECRET` | placeholder | 32-byte hexadecimal Garage cluster RPC secret |

The installer generates all three values and provisions the bucket. A script-free
install must replace the placeholders and complete
[Manual setup, Part 2](./docker-compose#part-2-object-storage-for-downloads).

The bundled Downloader uses `http://garage:3900` for both its S3 client and presigned
artifact URL. Server recognises that internal hostname and proxies the finished file
to the browser. There is no required `DOWNLOADER_S3_PUBLIC_ENDPOINT` variable in the
supported `.env`.

`GARAGE_RPC_SECRET` generation was added after
[arcoast raised the missing secret in discussion #130](https://github.com/TypeType-Video/TypeType/discussions/130).

## Bundled and custom service configuration

The web image owns the supported nginx configuration. The central stack does not
mount `nginx.conf` from the host, so proxy fixes arrive with normal web image
updates.

The `garage-config` init service writes Garage's default configuration to the
`garage_config` named volume only when that volume does not already contain a
configuration. Existing contents are never overwritten. During migration from an
older stack, the installer stages the previous host `garage.toml` and the init
service imports it on first use.

Keep deliberate nginx or Garage changes in separate files and mount them through
`docker-compose.override.yml`. The installer preserves the override and does not
replace unmanaged configuration files. See
[Custom nginx or Garage configuration](./docker-compose#custom-nginx-or-garage-configuration)
for an example.

## YouTube and Token

Token stays enabled because YouTube playback uses its PO-token, decoder, subtitle,
and SABR endpoints. Viewers connect a YouTube account from the **Login** page with a
code entered at `google.com/device`; see [Connect YouTube](/guide/accounts#connect-youtube).
That sign-in needs Token and `YOUTUBE_SESSION_ENCRYPTION_KEY`, which the installer
generates.

| Variable | Default | Purpose |
| --- | --- | --- |
| `YOUTUBE_OUTBOUND_PROXY_URL` | empty | Optional outbound proxy used for YouTube traffic |
| `YOUTUBE_HEALTH_CHECK_ENABLED` | `true` | Checks at startup and in the background that YouTube still plays. `false` turns them off: sessions are then renewed only when a video asks for it |

The former remote browser sign-in has been removed from the web app and Server. The
supported Compose file still passes the `YOUTUBE_REMOTE_LOGIN_*` variables and the
installer still generates `YOUTUBE_REMOTE_LOGIN_INTERNAL_TOKEN`; leave them as they
are. Changing them does not bring the remote sign-in back.

Custom Compose stacks that rename the `typetype-token` service must set Server's
current internal endpoint variable, `SUBTITLE_SERVICE_URL`, or keep
`typetype-token` as a network alias. See
[Custom Token service names](./security#custom-token-service-names).

## YouTube request limits {#youtube-request-limits}

An instance reaches YouTube through one address, and YouTube refuses an address that
asks too much: opened videos start failing with "Sign in to confirm you're not a
bot", for more than ten minutes. Search, channel pages and video pages tolerate far
more than opening videos does.

Server reads these values from its own environment. The supported Compose file does
not pass them: set them with a Compose override on `typetype-server`.

| Variable | Default | Purpose |
| --- | --- | --- |
| `SUBSCRIPTION_FEED_MAX_CONCURRENT_FETCHES` | `20` | Channel pages asked at once when a subscription feed is built; can only be lowered |
| `SUBSCRIPTION_FEED_FRESHNESS_SECONDS` | `720` | How often Server refreshes the feed of a viewer who reads it, from 300 seconds to one day |
| `SUBSCRIPTION_FEED_ACTIVE_WINDOW_SECONDS` | `3600` | How long after a viewer last opened their feed Server keeps refreshing it, from 300 seconds to seven days |

```yaml
services:
  typetype-server:
    environment:
      SUBSCRIPTION_FEED_FRESHNESS_SECONDS: "1800"
```

Save it as `docker-compose.override.yml` in the stack directory, then recreate Server:

```sh
docker compose up -d --force-recreate typetype-server
```

Server never asks YouTube for the text of a subtitle track on its own; that address
is the one YouTube guards most closely.

Reading a subscription feed does not start a refresh. Every minute, Server refreshes
in the background the feeds of viewers who opened theirs within the active window,
once they are older than the freshness value plus a small per-viewer offset. Only a
viewer with no feed at all gets one built on the spot.

## When YouTube refuses your address {#youtube-exits}

YouTube can refuse the address an instance comes out of. Videos then fail for everyone until the address changes or
YouTube relents. From 1.23.0, two optional settings help. Like the ones above, set them with a Compose override on
`typetype-server`.

### Change the VPN server automatically {#youtube-egress}

If Server and Token already reach YouTube through a [gluetun](https://github.com/qdm12/gluetun) VPN
(`YOUTUBE_OUTBOUND_PROXY_URL` on both), Server can ask gluetun to move to another VPN server when YouTube refuses the
current one.

| Variable | Purpose |
| --- | --- |
| `YOUTUBE_EGRESS_GLUETUN_URL` | Address of the gluetun control server, for example `http://gluetun:8000` |
| `YOUTUBE_EGRESS_GLUETUN_API_KEY` | Its API key, or `YOUTUBE_EGRESS_GLUETUN_API_KEY_FILE` for a file |
| `YOUTUBE_EGRESS_GLUETUN_SERVERS` | Optional, comma-separated: names of the VPN servers to choose from, as in gluetun's `SERVER_NAMES`. Empty, gluetun reconnects to one of its choice. |

```yaml
services:
  typetype-server:
    environment:
      YOUTUBE_EGRESS_GLUETUN_URL: http://gluetun:8000
      YOUTUBE_EGRESS_GLUETUN_API_KEY: your-control-server-key
      YOUTUBE_EGRESS_GLUETUN_SERVERS: "CH#10,NL#25,SE#7"
```

gluetun must accept these four calls, in its `/gluetun/auth/config.toml`:

```toml
[[roles]]
name = "typetype"
routes = ["GET /v1/vpn/status", "PUT /v1/vpn/status", "PUT /v1/vpn/settings", "GET /v1/publicip/ip"]
auth = "apikey"
apikey = "your-control-server-key"
```

The server moves at most once every ten minutes and keeps a VPN server only when YouTube accepts it. With a list, it skips
the ones refused within the hour and goes back to the last good one when none works. Meanwhile, players say that the
server is switching to another connection, and videos start by themselves afterwards.

Without these settings nothing moves by itself: players say that YouTube is blocking the server.

### A second way out for comments and search {#youtube-comments-exit}

YouTube sometimes refuses only the comments or the searches of an address, while videos still play.
`YOUTUBE_COMMENTS_FALLBACK_PROXY_URL` gives Server a second proxy, used for comments and searches when the first address is
refused.

## Recommender {#recommender}

The optional recommender has its own page, with its requirements and every setting:
[Recommender](./recommender).

## YouTube secrets {#secrets-handled-automatically}

| Variable | Purpose |
| --- | --- |
| `YOUTUBE_REMOTE_LOGIN_INTERNAL_TOKEN` | Generated and passed to Server and Token; the remote sign-in that used it has been removed |
| `YOUTUBE_SESSION_ENCRYPTION_KEY` | Encrypts stored YouTube session credentials |

The `typetype-secrets` init container writes these to a private named volume. Empty
values and the `SET_ME_...` placeholders cause a value to be generated on first
start. Supplying a real value in `.env` replaces the generated file.

Do not rotate `YOUTUBE_SESSION_ENCRYPTION_KEY` casually: existing stored YouTube
sessions cannot be decrypted with a different key.

## OIDC

OIDC variables are supported by Server but are not part of the base `.env.example`.
Add them through a Compose override as documented in
[Authentication (OIDC)](./authentication). The supported Server variables are:

- `OIDC_ISSUER` (or `OIDC_ISSUER_URL`);
- `OIDC_CLIENT_ID`;
- `OIDC_CLIENT_SECRET`;
- optional `OIDC_DISCOVERY_URL`, `OIDC_SCOPES`, and `OIDC_PROVIDER_NAME`.

## Image overrides

Leave these empty to follow the normal stable or beta image tags:

| Stable | Beta |
| --- | --- |
| `TYPETYPE_WEB_IMAGE` | `TYPETYPE_WEB_BETA_IMAGE` |
| `TYPETYPE_GO_SERVER_IMAGE` | `TYPETYPE_GO_SERVER_IMAGE` |
| `TYPETYPE_DOWNLOADER_IMAGE` | `TYPETYPE_DOWNLOADER_BETA_IMAGE` |
| `TYPETYPE_TOKEN_IMAGE` | `TYPETYPE_TOKEN_BETA_IMAGE` |
| `TYPETYPE_RECOMMENDER_IMAGE` | `TYPETYPE_RECOMMENDER_IMAGE` |

Set them to immutable `ghcr.io/...@sha256:...` references for a rollback or a pinned
deployment. See [Roll back an update](./rollback).

## Bug reports

| Variable | Default | Purpose |
| --- | --- | --- |
| `GITHUB_REPO` | `TypeType-Video/TypeType` | Repository targeted by the in-app report link |
| `GITHUB_ISSUE_TEMPLATE` | `bug_report_backend.md` | Template filename appended to the in-app report link |

::: warning Current central-tracker mismatch
The shipped repository target and template do not currently match:
`bug_report_backend.md` exists in TypeType-Server, not in the central TypeType
repository. The central chooser does provide `bug_report.yml`, but that file is a
structured Issue Form whose fields use their own query IDs; the in-app generator
sends one Markdown `body`. Replacing the filename with `bug_report.yml` is therefore
not an equivalent fix for the diagnostic prefill.
:::

When targeting a fork or another repository, use a template compatible with the URL
that its issue flow expects. See the current limitation and manual reporting path in
[Reporting issues](./reporting-issues#from-inside-the-app).

## Validate the resolved configuration

Compose can show the final service graph without starting it:

```sh
docker compose config -q
docker compose config
```

The second command expands variables, so do not paste its output publicly without
removing passwords and secrets.

## Source references

- [Current `.env.example`](https://github.com/TypeType-Video/TypeType/blob/main/.env.example)
- [Stable Compose environment](https://github.com/TypeType-Video/TypeType/blob/main/docker-compose.yml)
- [Server environment loading](https://github.com/TypeType-Video/TypeType-Server/blob/dev/internal/config/config.go)
- [YouTube sign-in routes](https://github.com/TypeType-Video/TypeType-Server/blob/dev/internal/api/youtube_session.go)
