# Testing

A plugin is tested at three levels: its own unit tests, the server's engine with the `typetype-plugin` tool, and a
real server.

## Unit tests {#unit}

Keep the site logic behind a small interface, as the template and the PeerTube plugin do, and test it on the host
with canned answers:

```sh
cargo test
```

These tests run in milliseconds and need no network.

## The typetype-plugin tool {#tool}

`typetype-plugin` loads a `.wasm` in the same engine as the server, with the same limits, sandbox and network rules.
Build it from the server source:

```sh
git clone --depth 1 --branch dev https://github.com/TypeType-Video/TypeType-Server-Go server
(cd server && go build -o ../typetype-plugin ./cmd/typetype-plugin)
```

| Command | What it does |
| --- | --- |
| `typetype-plugin validate plugin.wasm` | Loads the plugin and checks its manifest and limits |
| `typetype-plugin test plugin.wasm` | Runs the manifest tests against the real site |
| `typetype-plugin run plugin.wasm <function> <arguments>` | Calls one function and prints its answer |
| `typetype-plugin protocol` | Prints the [protocol reference](/developers/plugins/protocol) |

`run` takes `search <query> [page]`, `video <url>`, `channel <url> [page]`, `comments <url> [page]`,
`trending [page]`, `resolve <url>` or `playback <playing|paused|stopped> [video url] [title]`. These flags apply to
`validate`, `test` and `run`:

- `-settings settings.json` gives the settings an admin would set, such as `{"instances": ["framatube.org"]}`.
- `-account account.json` gives the fields a user would fill in, `{"settings": {...}, "secrets": {...}}`, to a
  [plugin linked to accounts](/developers/plugins/account-plugins#test).
- `-v` prints the plugin's logs, except those of calls made for an account.

`session` runs a plugin linked to accounts for one user for a while (`-wait`, 30 s by default), so its sockets and
timers can work.

```sh
./typetype-plugin run -settings settings.json plugin.wasm resolve https://framatube.org/w/abc
```

```text
resolve took 3ms
{
  "kind": "video"
}
```

The tool prints how long loading and each call took; the server stops a call after 10 seconds.

## On a server {#server}

Run a server of your own (see [Server](/developers/server#build)) and send the build with
`POST /admin/plugins/upload`, as [Write a server plugin](/developers/plugins/server-plugin#try) shows. Then check it
in the apps: search, a video, a channel, comments, the trending page, and a link pasted in the search box. Stop the
site's network or ask for a video that does not exist to see your [errors](/developers/plugins/errors) as a viewer
would.

## In CI {#ci}

The template's CI runs clippy and the unit tests, builds the `.wasm`, then runs `validate` and `test` with the tool
built from the server's `dev` branch, so a protocol change shows up before your users meet it.
