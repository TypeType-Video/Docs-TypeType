# Kodi add-on

[TypeType-Kodi](https://github.com/TypeType-Video/TypeType-Kodi) is a Kodi video add-on in Python, for Kodi 21
(Omega) or later. Like the other apps, it only talks to a TypeType server.

## Code layout {#layout}

| Path | What it holds |
| --- | --- |
| `main.py` | The entry point Kodi calls for each screen |
| `resources/lib/typetype/routes.py` | The screens: home, search, subscriptions, library, channels |
| `resources/lib/typetype/client.py`, `session.py` | API calls, tokens and their refresh |
| `resources/lib/typetype/device_login.py` | Sign-in with a code |
| `resources/lib/typetype/streams.py` | The manifest Kodi plays |
| `resources/lib/typetype/player.py`, `presence.py` | Progress, history and what plays, reported to the server |
| `resources/lib/typetype/store.py` | The add-on's own settings and tokens |
| `tests` | Unit tests with fakes for Kodi's modules |
| `tools` | String files and the repository build |

## How it plays {#playback}

Kodi opens one address per video, so the add-on gives InputStream Adaptive a manifest from the server:
`/sabr/manifest/{videoId}` for YouTube, and `/streams/manifest?url=` for Bilibili and NicoNico. The maximum quality
setting (1080p by default) caps the resolution it asks for, and at equal resolution it prefers H.264, which small
boxes decode in hardware.

While a video plays, the add-on saves its position (`PUT /progress`), adds it to the history, and reports start,
progress, pause, seek, speed and stop to `/sessions/playback/*`, lives included.

## Sign-in {#sign-in}

The add-on asks `/auth/device/start` for a code, shows it with a link, and polls `/auth/device/token` until the person
approves it on the web. Without signing in, search and browsing work, and the library stays empty. The server's
admin must allow signing in with a code.

## Develop {#develop}

```sh
python3 -m unittest discover -s tests -t .
python3 tools/strings.py
python3 tools/build.py
```

`tools/strings.py` writes the English and French string files from one table; a new text goes there.
`tools/build.py` writes `dist/`: the add-on zip, the repository add-on zip, `addons.xml` and the checksums Kodi
checks. The CI runs these on Woodpecker and checks that the string files are up to date. A push to `main` publishes
the repository Kodi installs from, on GitHub Pages.

To try a change, zip the add-on folder and use **Install from zip file** in a Kodi profile kept for tests.
