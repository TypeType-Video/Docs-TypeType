# Developers

This section is for people who change TypeType or build on it: the server, the apps, the playback engine, and
plugins. Operators who run an instance want [Self-hosting](/self-hosting/introduction); viewers want the
[User guide](/guide/).

## The components {#components}

| Component | Repository | Language | Role |
| --- | --- | --- | --- |
| Server | [TypeType-Server-Go](https://github.com/TypeType-Video/TypeType-Server-Go) | Go | API, extraction, playback sessions, accounts, plugins |
| Token | [TypeType-Token](https://github.com/TypeType-Video/TypeType-Token) | TypeScript (Bun) | YouTube PO tokens, player decoding, SABR session metadata |
| Web app | [TypeType-Frontend](https://github.com/TypeType-Video/TypeType-Frontend) | TypeScript (React) | The site, its player, the admin console |
| Player | [TypeType-Player](https://github.com/TypeType-Video/TypeType-Player) | TypeScript | `@typetype/mse`, the SABR playback engine of the web app |
| TV app | [TypeType-TV](https://github.com/TypeType-Video/TypeType-TV) | Kotlin | Android TV client |
| Android app | [TypeType-Android](https://github.com/TypeType-Video/TypeType-Android) | Kotlin | Phone and tablet client |
| Live | [TypeType-Live](https://github.com/TypeType-Video/TypeType-Live) | Go | Twitch streams and chat |
| Kodi add-on | [TypeType-Kodi](https://github.com/TypeType-Video/TypeType-Kodi) | Python | Kodi client |
| Plugins | [TypeType-Plugins](https://github.com/TypeType-Video/TypeType-Plugins) | TOML index | The list of plugins a server can install |

The Kotlin server, [TypeType-Server](https://github.com/TypeType-Video/TypeType-Server), still runs older installs.
The Go server answers the same API with the same database, so every client works with both; new work lands in Go.

## How they talk {#how-they-talk}

```mermaid
flowchart LR
    W[Web app] -->|/api| S[Server]
    TV[TV, Android, Kodi] -->|/api| S
    S --> P[(PostgreSQL)]
    S --> D[(Dragonfly)]
    S -->|tokens, decoding| T[Token]
    S -->|Twitch| L[Live]
    S -->|WebAssembly| X[Plugins]
    S -->|extraction, media| Y[YouTube, Bilibili, NicoNico]
```

Clients only talk to the server, never to YouTube or another site. The server keeps accounts and settings in
PostgreSQL and short-lived state (SABR sessions, caches, sign-in codes) in Dragonfly.

## A YouTube playback {#youtube-playback}

1. The client asks `/streams/youtube/sabr?url=` for the video: title, formats and their itags.
2. The server gets the session metadata and a PO token from Token, then opens a SABR session with YouTube.
3. The web app plays it with `@typetype/mse`; the TV app with its own Media3 SABR source. Both fetch the
   initialization and media segments of the chosen itags from the server, which streams them from YouTube.
4. Players that open one address, such as Kodi, use `/sabr/manifest/{videoId}`: a static MPD over the same session.

[Playback & downloads](/project/playback) describes the session, the buffers and the recovery in detail.

## A Bilibili or NicoNico playback {#provider-playback}

The server extracts the direct streams and returns them through `/media/` links it relays, so the viewer's address
never reaches the site. The web and TV apps play the video and audio tracks together. Kodi uses
`/streams/manifest?url=`: a static MPD over the direct streams, or with `format=hls` one HLS master over NicoNico's
separate playlists.

## Accounts and synchronization {#accounts}

Every client signs in to the same server, with a password, OIDC, or a code from another signed-in device
(`/auth/device/start`, then `/link?code=` on the web). History, progress, subscriptions, playlists and settings live on
the server, so a video started on the TV resumes on the web. A client saves its position with `PUT /progress?url=`
and its history with `POST /history`.

## Where to go next {#next}

- [Server](/developers/server), [Web app](/developers/frontend), [Player](/developers/player),
  [TV and Android apps](/developers/apps), [Live and Token](/developers/live-and-token).
- [Plugins](/developers/plugins/): add a service to the server, or a new client.
- [Contributing](/developers/contributing): branches, commits, pull requests and releases.
