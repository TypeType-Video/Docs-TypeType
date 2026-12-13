# Developers

This section is for people who change TypeType or build on it: the server, the apps, the playback engine, and
plugins. Operators who run an instance want [Self-hosting](/self-hosting/introduction); viewers want the
[User guide](/guide/).

## The components {#components}

| Component | Repository | Language | Role |
| --- | --- | --- | --- |
| Server | [TypeType-Server](https://github.com/TypeType-Video/TypeType-Server) | Go | API, extraction, playback sessions, accounts, plugins |
| Token | [TypeType-Token](https://github.com/TypeType-Video/TypeType-Token) | TypeScript (Bun) | YouTube PO tokens, player decoding, SABR session metadata |
| Web app | [TypeType-Frontend](https://github.com/TypeType-Video/TypeType-Frontend) | TypeScript (React) | The site, its player, the admin console |
| Player | [TypeType-Player](https://github.com/TypeType-Video/TypeType-Player) | TypeScript | `@typetype/mse`, the SABR playback engine of the web app |
| TV app | [TypeType-TV](https://github.com/TypeType-Video/TypeType-TV) | Kotlin | Android TV client |
| Android app | [TypeType-Android](https://github.com/TypeType-Video/TypeType-Android) | Kotlin | Phone and tablet client |
| Live | [TypeType-Live](https://github.com/TypeType-Video/TypeType-Live) | Go | Twitch streams and chat |
| Kodi add-on | [TypeType-Kodi](https://github.com/TypeType-Video/TypeType-Kodi) | Python | Kodi client |
| iOS app | [TypeType-IOS](https://github.com/TypeType-Video/TypeType-IOS) | Swift | iPhone and iPad client |
| tvOS app | [TypeType-tvOS](https://github.com/TypeType-Video/TypeType-tvOS) | Swift | Apple TV client |
| Downloader | [TypeType-Downloader](https://github.com/TypeType-Video/TypeType-Downloader) | Go | Download jobs, muxing, storage |
| Recommender | [TypeType-Recommender](https://github.com/TypeType-Video/TypeType-Recommender) | Python | Optional home page ordering, experimental |
| Signals | [TypeType-Signals](https://github.com/TypeType-Video/TypeType-Signals) | Research | Studies for the recommendations, not a service |
| Stack | [TypeType](https://github.com/TypeType-Video/TypeType) | Compose, shell | The Compose files, the installer and the release script |
| Plugins | [TypeType-Plugins](https://github.com/TypeType-Video/TypeType-Plugins) | TOML index | The list of plugins a server can install |

The Kotlin server, [TypeType-Server-Kotlin](https://github.com/TypeType-Video/TypeType-Server-Kotlin), still runs older installs.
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
    S -->|jobs| DL[Downloader]
    S -.->|optional| R[Recommender]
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

## Glossary {#glossary}

| Term | Meaning |
| --- | --- |
| SABR | YouTube's streaming protocol: the player asks for the next stretch of media with its buffer state, instead of fixed segment addresses. |
| SABR session | What the server keeps per playback (`/sabr/playback/*`): the video, its formats, the position and the playback state YouTube returned. |
| PO token | Proof of Origin token that YouTube asks for with each playback. Token makes it; the server attaches it. |
| Attestation | The check YouTube runs to issue PO tokens. When it fails, YouTube serves short previews or refuses the video. |
| itag | The number YouTube gives each format (resolution, codec, audio or video). |
| Device code | Sign-in on a TV or Kodi with a code approved from a signed-in phone or computer. |
| Plugin | A WebAssembly module the server runs to add a service or to act for an account; it never runs in a client. |
| Account plugin | A plugin that receives what someone plays, after they turn it on and link it with a secret. |
| RC | Release candidate: the next version, published for testing before it becomes a release. |

## Where to go next {#next}

- [Getting started](/developers/getting-started): the whole stack on your machine.
- [Server](/developers/server), [API reference](/developers/api), [Web app](/developers/frontend),
  [Player](/developers/player), [Live and Token](/developers/live-and-token),
  [Downloader, Recommender and Signals](/developers/services).
- [TV and Android apps](/developers/apps), [iOS and tvOS apps](/developers/apple), [Kodi add-on](/developers/kodi).
- [Plugins](/developers/plugins/): add a service to the server, act for an account, or write a new client.
- [Contributing](/developers/contributing): branches, commits, CI, pull requests and releases.
- [Security and privacy](/developers/security): what each component stores and sends.
