# Write a client integration

A client integration is an application that talks to a TypeType server, like the official apps. This page follows
the [Kodi add-on](https://github.com/TypeType-Video/TypeType-Kodi): sign-in with a code, the API calls, playback, and
the position kept on the server. The same steps work for any player or media center.

## 1. Find the API {#instance}

Ask the viewer for the server address only. Try `https://<address>/api/instance`, then `https://<address>/instance`:
the first that answers with `"apiVersion": 1` gives the API base. Every path below is relative to it.

Behind the web container, which is how instances are normally published, the base is always `/api`. The address
without `/api` is only for a client that calls the server port directly, such as `http://localhost:8080`. The server
answers there with and without the prefix, so a client that always uses `/api` works in both cases.

## 2. Sign in with a code {#device-code}

Typing a password with a remote is painful, so the add-on uses a code:

```text
POST auth/device/start   {"deviceName": "Kodi (living room)"}
-> {"deviceCode": "...", "userCode": "ABCD-EFGH", "expiresIn": 600, "interval": 2}
```

Show `userCode` and the page `<instance>/link`, where a signed-in person enters it. Then poll every `interval`
seconds:

```text
POST auth/device/token   {"deviceCode": "..."}
```

| Answer | Meaning |
| --- | --- |
| `200 {"accessToken": ...}` | Approved. The refresh token comes in the `refresh_token` cookie. |
| `400 authorization_pending`, `authorization_scanned` | Keep polling. |
| `400 slow_down` | Poll one second slower. |
| `400 access_denied` | The person refused. |
| `400 expired_token` | The code expired; start again. |
| `403 device_login_disabled` | The admin turned code sign-in off. |

Keep both tokens where only your app can read them. Send `Authorization: Bearer <accessToken>`; on a `401`, call
`POST auth/refresh` with `{"token": "<refresh token>"}`, keep the new access token and the new `refresh_token`
cookie, and retry once. `POST auth/logout` with the cookie ends the session.

## 3. List videos {#lists}

| Menu | Call |
| --- | --- |
| Subscriptions | `GET subscriptions/feed?limit=24&cursor=` -> `videos`, `nextpage` |
| Home | `GET recommendations/home?service=&limit=24&cursor=` -> `items`, `nextCursor`, `hasMore` |
| Trending | `GET trending?service=` |
| History | `GET history?limit=60&offset=` |
| Watch later, favorites | `GET watch-later`, `GET favorites` |
| Playlists | `GET playlists`, then `GET playlists/{id}` |
| Search | `GET search?q=&service=&nextpage=` -> `items`, `channels`, `nextpage` |
| Channel | `POST channel/page` with `{"url": ..., "nextpage": ...}` |
| Services | `GET services` |

`services` lists the built-in services (YouTube `0`, Bilibili `5`, NicoNico `6`) and every plugin service in use,
from id `1000`, with `"kind": "plugin"`, its `capabilities` and whether it is `available`. Pass its `id` as
`service` to search or browse it. Image links that start with `/` are relative to the API base.

## 4. Play {#playback}

Kodi plays one address per video through InputStream Adaptive, so the add-on picks one per service:

| Service | Address |
| --- | --- |
| YouTube | `sabr/manifest/{videoId}?videoItag=&audioItag=`, a static MPD over a SABR session |
| Bilibili | `streams/manifest?url=`, a static MPD over the direct streams |
| NicoNico | `streams/manifest?url=&format=hls`, one HLS master over its separate playlists |
| Plugin | `hlsUrl` from `streams/plugin?url=`, a signed link on the instance |

For YouTube, read the formats from `streams/youtube/sabr?url=` first and choose the itags yourself: by default the
server takes the tallest video, which can be 4K VP9. The add-on takes the tallest under a cap the viewer sets,
H.264 first at equal height, and AAC audio. Send the access token on manifest and segment requests.

## 5. Keep the position {#progress}

- Before playing, `GET progress/{url}` (the video link, percent-encoded as one path segment) gives the saved
  position, or `404`. Offer to resume or start over.
- When playback starts, `POST history` with the video's title, thumbnail, duration and channel, and `progress` in
  seconds.
- While it plays, and when it stops, `PUT progress?url=` with `{"position": <milliseconds>}`. The add-on saves every
  10 seconds.
- Skip both when the account's `GET settings` has `disableWatchHistory`.

## 6. Show errors {#errors}

Every error body has a `code`. When a plugin answered, it also has `plugin.name`: show the message that names it, as
listed in [Errors](/developers/plugins/errors), so the viewer knows the fault is the plugin's or its site's.

## Check it {#check}

The add-on keeps the logic that needs no Kodi (API client, sign-in, stream choice) apart, and tests it with fakes:

```sh
python3 -m unittest discover -s tests -t .
python3 tools/build.py
```

`tools/build.py` writes the add-on zip and a Kodi repository (`addons.xml`, checksums) in `dist/`.

To publish an integration, open a pull request on [TypeType-Plugins](https://github.com/TypeType-Video/TypeType-Plugins)
that adds a file to `integrations/`: see [Publishing](/developers/plugins/publishing#integrations).
