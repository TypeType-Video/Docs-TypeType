# Plugins linked to accounts

Most plugins add a service. A plugin linked to accounts does something else: each user turns it on for themselves,
gives it what it needs (a setting, a token), and the server tells it what that user plays. The plugin then acts for
them on an external service, for example to show what they watch on a status page.

<div class="tt-diagram" tabindex="0">
<!--@include: @/diagrams/en/06-account-plugins.svg-->
</div>

The [template](https://github.com/TypeType-Video/TypeType-Plugin-Template) ships a complete example: build it with
`--features account`. This page follows it.

## What changes for each person {#people}

| Who | What they do |
| --- | --- |
| Admin | Installs the plugin, approves the hosts it may reach and answers each [permission](#permissions) it asks for. |
| User | Opens **Settings > Plugins**, reads what the plugin receives and the sites it can reach, fills in its fields and turns it on. Accepts again when an update asks for more. |
| Plugin | Receives what the admin and the user both allowed, with the fields that user filled in, and nothing else. |

Changing its fields closes the sockets and timers it had open for that user; turning it off also deletes what they
gave it. Guest accounts cannot turn these plugins on.

## What the plugin sees {#data}

Each call carries an `account`:

| Field | What it holds |
| --- | --- |
| `id` | An opaque value, stable for this user and this plugin. Another plugin gets another value; the plugin never learns the user's name, email or server id. |
| `settings` | The fields of type `string` and `bool` the user filled in, as strings (`"true"` for a bool). |
| `secrets` | The fields of type `secret`. |

A secret is encrypted on the server with `PLUGIN_SECRET_ENCRYPTION_KEY`, never shown again to anyone, and only given
to this plugin for this user. Without that key, the server refuses to store secrets
(`plugin_secrets_unavailable`). The plugin never sees other accounts, cookies or TypeType tokens, and
reads the user's history only with the permission below.

## Permissions {#permissions}

| Permission | How the manifest asks | What it gives |
| --- | --- | --- |
| `playback` | `"capabilities": ["playback"]` | What the user plays, as it happens |
| `history` | `"history": true` in `account` | What the user watched before, [page by page](#history) |
| `audio` | `"capabilities": ["audio"]` | The [sound of what the user plays](#sound), a few seconds ahead |
| `local` | `network.local` | A service on the admin's [own network](#local) |

The admin answers each one when installing, and can take it back later from the plugin's row: it stops at once. Each
user then accepts what concerns them. When an update asks for more, the admin is asked first, then each user; until
a user accepts, the plugin gets nothing new about them.

Any of them can be refused, so keep the rest working: without the history, the example still shows the status.

## The manifest {#manifest}

```json
{
  "id": "org.example.status",
  "version": "0.1.0",
  "api": 1,
  "name": "Example status",
  "description": "Shows what you play and what you watched this week on a status page, as an example of a plugin linked to accounts.",
  "license": "MIT-0",
  "capabilities": ["playback"],
  "network": { "fetch": ["status.example.org"] },
  "account": {
    "history": true,
    "settings": [
      { "key": "token", "label": "Status token", "description": "The token your status page gives you.", "type": "secret" },
      { "key": "show_channel", "label": "Show the channel", "type": "bool", "default": true }
    ]
  }
}
```

- `"capabilities": ["playback"]` makes it a plugin linked to accounts. It declares no service function.
- `account.settings` lists at most 8 fields, of type `string`, `bool` or `secret`. Keys are lowercase letters,
  digits and `_`.
- `"history": true` in `account` asks for the watch history. Leave it out if the plugin does not need it.
- `network.fetch` lists the hosts it calls. For these plugins, `tt_http_fetch` also accepts `PUT`, `PATCH` and
  `DELETE`. `network.sockets` lists the hosts it may keep a WebSocket open to.

## Playback events {#events}

The server calls `playback` with `{account, event}` when the user starts, pauses, seeks, changes video or stops, and
once a minute while nothing changes. Calls for one user arrive one at a time and in order.

| Field of `event` | Meaning |
| --- | --- |
| `session` | An opaque value for one playback on one device. Two devices of the same user give two sessions, each with its own stop |
| `state` | `playing`, `paused` or `stopped` |
| `videoUrl`, `title`, `channelName`, `channelUrl`, `thumbnailUrl` | What plays; absent when stopped |
| `positionMs`, `durationMs` | Position and length; no length for a live |
| `isLive` | A live stream |
| `speed` | Playback speed, when the app reports it |
| `at` | When the server received it, in milliseconds since the epoch |

The events come from what the web, Android, TV and Kodi apps report to the server while they play. An app that
stops reporting for 2 minutes counts as stopped. The result of `playback` is ignored; an error report is only
recorded for the admin.

## The example, in Rust {#example}

The status line, from the event and the user's settings:

```rust
pub fn status(acct: &AccountRef, ev: &PlaybackEvent) -> Option<String> {
    if ev.state == STOPPED || ev.title.is_empty() {
        return None;
    }
    let mut line = ev.title.clone();
    if acct.settings.get(SHOW_CHANNEL).is_none_or(|v| v == "true") && !ev.channel_name.is_empty() {
        line = format!("{line} - {}", ev.channel_name);
    }
    if ev.state == PAUSED {
        line.push_str(" (paused)");
    }
    Some(line)
}
```

The request that sends it. The token goes in a header and nowhere else:

```rust
pub fn update(acct: &AccountRef, ev: &PlaybackEvent, week: Option<&Week>) -> Result<FetchRequest, Report> {
    let token = acct.secrets.get(TOKEN).filter(|t| !t.is_empty())
        .ok_or_else(|| Report::new(BAD_INPUT, "no token in the account settings"))?;
    Ok(FetchRequest {
        method: "PUT".into(),
        url: format!("https://{HOST}/api/status"),
        headers: BTreeMap::from([
            ("Authorization".into(), format!("Bearer {token}")),
            ("Content-Type".into(), "application/json".into()),
        ]),
        body: serde_json::json!({ "text": status(acct, ev), "week": week }).to_string(),
        ..Default::default()
    })
}
```

The export the server calls:

```rust
#[plugin_fn]
pub fn playback(Json(req): Json<PlaybackRequest>) -> FnResult<Json<Envelope<Value>>> {
    let week = if req.event.state == STOPPED { None } else { week(&req) };
    let done = update(&req.account, &req.event, week.as_ref()).and_then(|fetch| {
        let Json(resp) = unsafe { tt_http_fetch(Json(fetch)) }
            .map_err(|_| Report::new(UNAVAILABLE, "tt_http_fetch failed"))?;
        outcome(&resp)
    });
    Ok(Json(done.map(|()| serde_json::json!({})).into()))
}
```

`outcome` maps the answer: 2xx is fine, 401 and 403 are `blocked`, anything else `unavailable`. Its detail names
the status, never the request, which holds the token.

## Watch history {#history}

`tt_history` reads what the user watched, newest first. It only works while the plugin runs for that user, and only
ever returns their own history.

| | |
| --- | --- |
| Input | `{cursor, limit}`: 25 items by default, 50 at most. Send the `nextCursor` of the last page for the next one |
| Answer | `{items, nextCursor}`; no `nextCursor` means the end |
| Item | `videoUrl`, `title`, `channelName`, `channelUrl`, `thumbnailUrl`, `durationMs`, `progressMs`, `watchedAt` |
| Limits | 30 pages a minute for a user, 600 for the plugin |

It answers `{"error": {code, detail}}` instead when it cannot: `permission_denied` (the admin or the user refused),
`history_off` (the user keeps no history), `rate_limited`, `bad_request` or `unavailable`. A video the user deletes
is gone from the next pages too.

The example counts the videos of the last 7 days and finds the channel watched most. It stops at the first page that
goes further back:

```rust
pub fn week(now: i64, mut read: impl FnMut(&HistoryRequest) -> HistoryPage) -> Option<Week> {
    let (mut videos, mut channels) = (0, BTreeMap::<String, usize>::new());
    let mut ask = HistoryRequest { limit: PAGE, ..Default::default() };
    for _ in 0..MAX_PAGES {
        let page = read(&ask);
        if page.error.is_some() {
            return None;
        }
        let all = page.items.len();
        let recent = page.items.into_iter().filter(|v| v.watched_at > now - WEEK_MS);
        let before = videos;
        for video in recent {
            videos += 1;
            *channels.entry(video.channel_name).or_default() += 1;
        }
        if page.next_cursor.is_empty() || videos - before < all {
            break;
        }
        ask.cursor = page.next_cursor;
    }
    channels.remove("");
    let most = channels.into_iter().max_by_key(|(_, times)| *times);
    Some(Week { videos, channel: most.map(|(name, _)| name).unwrap_or_default() })
}
```

It keeps the result for 10 minutes with `tt_kv_set`, instead of reading the history again at each event.

## A service on the local network {#local}

A plugin can call a service the admin runs next to TypeType. The address is never in the manifest: the admin types it
as `host:port` in a setting of type `list`.

```json
"network": { "local": ["setting:service"] },
"settings": [{ "key": "service", "label": "Service address (host:port)", "type": "list" }]
```

The plugin reads that setting and calls `http://host:port/...` with `tt_http_fetch`. The admin sees the full address
and approves it like a host; changing it asks again.

- Only that exact name and port. No wildcard, no redirect.
- Refused with `refused_address`, even when approved: the server itself, the services TypeType runs on, cloud metadata
  addresses and public addresses. The name is checked again at each connection.
- An address the admin did not approve, or took back, answers `forbidden_host`.

## The sound of a video {#sound}

A plugin with `"capabilities": ["audio"]` can silence parts of what a user plays. The server calls `audio` with
`{account, clip}` once for each piece of about 10 seconds, before the player needs it, and expects the moments to
silence. Everything else the user hears stays the same, to the byte.

| Field of `clip` | Meaning |
| --- | --- |
| `videoUrl`, `piece` | The video, and the number of this piece in it |
| `startMs`, `endMs` | Where the piece is in the video |
| `leadMs` | How much sound comes before `startMs`, up to 5 seconds the plugin already had, so a word cut between two pieces is heard whole |
| `language` | The language of the sound track, when it is known |
| `waiting` | The player needs this piece now: answer as fast as you can |
| `deadlineMs` | The time left. An answer that comes later is lost |

The plugin never holds the sound. It says where the server sends it, with a `form` in `tt_http_fetch`, which only
works for a [local address](#local): each field is a `{name, value}`, and one of them, `{name, fileName, sound: true}`,
is the piece itself, in AAC.

```rust
#[plugin_fn]
pub fn audio(Json(req): Json<AudioRequest>) -> FnResult<Json<Envelope<AudioAnswer>>> {
    let fetch = FetchRequest {
        method: "POST".into(),
        url: format!("http://{}/v1/audio/transcriptions", service()),
        form: vec![
            FormField { name: "response_format".into(), value: "verbose_json".into(), ..Default::default() },
            FormField { name: "file".into(), file_name: "piece.aac".into(), sound: true, ..Default::default() },
        ],
        ..Default::default()
    };
    let Json(resp) = unsafe { tt_http_fetch(Json(fetch)) }?;
    Ok(Json(moments(&req.clip, &resp).into()))
}
```

It can also read the automatic captions of the video with `tt_captions`, to check what it heard or to answer without the
service. Ask once with `waitMs: 0` as soon as the call starts: the first request for a video makes the server download
them. `ready` stays false until they are there, and when the video has none. Each word has its time, and `[ __ ]`
stands for a word YouTube hides.

The answer is `{"mute": [{"startMs", "endMs"}]}`, on the clock of the video, with at most 200 moments inside the
piece. Cached answers belong in `tt_kv_set`: a piece has the same number and the same times each time it plays.

- YouTube videos and Twitch VODs: no live stream, no clip. Twitch has no captions, so `ready` stays false there.
- A player that waits gets the real sound after 3 seconds. Just before, what the plugin waits for ends with `timeout`,
  so it can still answer with what it has. The same happens at once when too many pieces wait for their turn. An
  error, or an answer that makes no sense, also leaves the real sound: playback never stops because of a plugin.
- After 3 failures in a row, the server stops asking for a minute, then twice as long each time, up to 8 minutes.
- 60 pieces a minute for a user, 600 for the plugin, 2 at once for a session.
- The server writes the sound neither to disk nor to its logs.

Try it on a file: `./typetype-plugin audio plugin.wasm sound.aac` prints the moments, and `-captions file.vtt`
gives the plugin captions to read.

## Sockets and timers {#sockets}

Some services need a connection that stays open. While the plugin runs for a user, it can call these host functions
from the `extism:host/user` namespace. They answer `{"ok": true}` or `{"ok": false, "error": {code, detail}}`.

| Import | Input | Limits |
| --- | --- | --- |
| `tt_socket_open` | `{id, url, headers}` | A `wss://` URL on port 443 of a `network.sockets` host; 2 per user, 200 per plugin |
| `tt_socket_send` | `{id, text}` | 64 KiB per message, 120 a minute |
| `tt_socket_close` | `{id}` | |
| `tt_timer_set` | `{id, delayMs}` | Fires once after 1 s to 15 min; 8 per user |
| `tt_timer_clear` | `{id}` | |

Messages arrive in `socket_message` (`{account, socket, text, tooLarge, dropped, closed, reason}`), at most 256 KiB
each and 120 a minute. Timers call `timer` (`{account, timer}`). When the far end drops a socket, the next open
waits 1 second, doubling up to 5 minutes; `tt_socket_open` answers `too_soon` until then, so set a timer instead of
retrying at once. Sockets and timers belong to the user: they close when the user turns the plugin off, changes its
fields, or stays idle for 10 minutes with nothing open.

## Test it {#test}

```sh
cargo test --features account
cargo build --release --target wasm32-unknown-unknown --features account
```

Give the tool the fields a user would fill in, in a file:

```json
{ "settings": { "show_channel": "true" }, "secrets": { "token": "test-token" } }
```

```sh
./typetype-plugin run -account account.json plugin.wasm playback playing https://example.org/watch/1 "A video"
./typetype-plugin session -account account.json -wait 1m plugin.wasm playing https://example.org/watch/1 "A video"
```

`run` sends one event. `session` keeps the plugin running for one user, so you can watch its sockets and timers;
`-gateway host=127.0.0.1:port` sends the sockets of an approved host to a plain WebSocket server on your machine, and
`-history history.json` gives `tt_history` a list of items to read.
The tool never prints the logs of calls made for an account, even with `-v`.

## Ship it {#ship}

Set `default = ["account"]` under `[features]` in `Cargo.toml`, so the CI and the release build this plugin, then
delete the service example. Publishing works as for any plugin: [Publishing](/developers/plugins/publishing).
