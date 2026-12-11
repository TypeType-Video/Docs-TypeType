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
| Admin | Installs the plugin, approves the hosts it may reach and lets it receive what users play. Until then no user can turn it on. |
| User | Opens **Settings > Plugins**, reads what the plugin receives and the sites it can reach, fills in its fields and turns it on. |
| Plugin | Receives the user's playback events, with the fields that user filled in, and nothing else. |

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
(`plugin_secrets_unavailable`). The plugin never sees the user's history, other accounts, cookies or TypeType
tokens.

## The manifest {#manifest}

```json
{
  "id": "org.example.status",
  "version": "0.1.0",
  "api": 1,
  "name": "Example status",
  "description": "Shows what you play on a status page, as an example of a plugin linked to accounts.",
  "license": "MIT-0",
  "capabilities": ["playback"],
  "network": { "fetch": ["status.example.org"] },
  "account": {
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
- `network.fetch` lists the hosts it calls. For these plugins, `tt_http_fetch` also accepts `PUT`, `PATCH` and
  `DELETE`. `network.sockets` lists the hosts it may keep a WebSocket open to.

## Playback events {#events}

The server calls `playback` with `{account, event}` when the user starts, pauses, seeks, changes video or stops, and
once a minute while nothing changes. Calls for one user arrive one at a time and in order.

| Field of `event` | Meaning |
| --- | --- |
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
pub fn update(acct: &AccountRef, ev: &PlaybackEvent) -> Result<FetchRequest, Report> {
    let token = acct.secrets.get(TOKEN).filter(|t| !t.is_empty())
        .ok_or_else(|| Report::new(BAD_INPUT, "no token in the account settings"))?;
    Ok(FetchRequest {
        method: "PUT".into(),
        url: format!("https://{HOST}/api/status"),
        headers: BTreeMap::from([
            ("Authorization".into(), format!("Bearer {token}")),
            ("Content-Type".into(), "application/json".into()),
        ]),
        body: serde_json::json!({ "text": status(acct, ev) }).to_string(),
        ..Default::default()
    })
}
```

The export the server calls:

```rust
#[plugin_fn]
pub fn playback(Json(req): Json<PlaybackRequest>) -> FnResult<Json<Envelope<Value>>> {
    let done = update(&req.account, &req.event).and_then(|fetch| {
        let Json(resp) = unsafe { tt_http_fetch(Json(fetch)) }
            .map_err(|_| Report::new(UNAVAILABLE, "tt_http_fetch failed"))?;
        outcome(&resp)
    });
    Ok(Json(done.map(|()| serde_json::json!({})).into()))
}
```

`outcome` maps the answer: 2xx is fine, 401 and 403 are `blocked`, anything else `unavailable`. Its detail names
the status, never the request, which holds the token.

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
`-gateway host=127.0.0.1:port` sends the sockets of an approved host to a plain WebSocket server on your machine.
The tool never prints the logs of calls made for an account, even with `-v`.

## Ship it {#ship}

Set `default = ["account"]` under `[features]` in `Cargo.toml`, so the CI and the release build this plugin, then
delete the service example. Publishing works as for any plugin: [Publishing](/developers/plugins/publishing).
