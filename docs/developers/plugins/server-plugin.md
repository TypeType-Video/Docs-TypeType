# Write a server plugin

This tutorial follows the [PeerTube plugin](https://github.com/TypeType-Video/TypeType-Plugin-PeerTube) from an
empty repository to a service in every app. It is written in Rust with the Extism PDK; any language that builds
WebAssembly with Extism works, but the template and the examples are Rust.

You need Rust with the `wasm32-unknown-unknown` target, Go 1.27 for the test tool, and a TypeType server where you
are an admin.

## 1. Start from the template {#template}

Create a repository from [TypeType-Plugin-Template](https://github.com/TypeType-Video/TypeType-Plugin-Template)
(**Use this template** on GitHub) and clone it. It already answers `search` and `video` with fake videos, has the
protocol types in `src/protocol.rs`, tests, and a CI that builds, checks and releases the plugin.

```sh
rustup target add wasm32-unknown-unknown
cargo test
```

Rename the crate in `Cargo.toml`, in `CRATE` of `.github/workflows/release.yml` and in the `.wasm` path of
`.woodpecker/ci.yaml`, then set the manifest in `src/lib.rs`. The release workflow stays on GitHub Actions:
only they sign the build attestation the index checks. The Woodpecker file runs the same checks on every
push; port it to your own CI or delete it.

## 2. Write the manifest {#manifest}

The manifest says who the plugin is, what it answers, and what it may reach. PeerTube is federated: the admin picks
the instances, so the hosts come from a setting.

```rust
"capabilities": ["search", "video", "channel", "comments", "trending"],
"network": {"fetch": ["setting:instances"], "media": ["*"], "urls": ["setting:instances"]},
"settings": [{
    "key": "instances",
    "label": "Instances",
    "type": "list",
    "default": ["framatube.org", "tilvids.com"]
}],
"tests": [
    {"function": "search", "input": {"query": "peertube"}, "nonEmpty": true},
    {"function": "trending", "input": {}, "nonEmpty": true}
]
```

- `fetch` lists the hosts the plugin calls, here whatever instances the admin chose.
- `media` is `*` because a federated video's files can live on any instance; the admin sees it as "any public site".
- `urls` are the hosts whose links this plugin opens: a link to one of the instances goes to PeerTube.
- `tests` run before the server activates a version. They must pass against the real service.

The [protocol reference](/developers/plugins/protocol#manifest) lists every field and limit.

## 3. Call the site through the host {#fetch}

A plugin has no network of its own. It asks the server with `tt_http_fetch`, or `tt_http_fetch_all` for up to eight
requests at once. PeerTube keeps that behind a small trait, so the service logic is tested without the host:

```rust
pub trait Http {
    fn get(&self, url: &str) -> Result<String, Report>;
    fn get_all(&self, urls: &[String], timeout_ms: u32) -> Vec<Result<String, Report>>;
}
```

`src/host.rs` implements it with the host functions; `src/service_tests.rs` with canned answers. A search asks every
instance at once with `get_all` and a 6 s limit per instance, so a slow instance is left out instead of holding the
page.

## 4. Say who is at fault {#errors}

Every failure becomes one report code. The apps turn it into a message that names the plugin or its site:

```rust
pub fn status(url: &str, code: u16) -> Result<(), Report> {
    match code {
        200..=299 => Ok(()),
        400 | 404 | 410 => Err(Report::new(NOT_FOUND, format!("{url}: HTTP {code}"))),
        401 | 403 | 451 => Err(Report::new(BLOCKED, format!("{url}: HTTP {code}"))),
        _ => Err(Report::new(UNAVAILABLE, format!("{url}: HTTP {code}"))),
    }
}
```

A host error (`timeout`, `network`, `too_large`) is `unavailable` too. The detail is only for the admin: put the
URL and the status in it. [Errors](/developers/plugins/errors) shows what each code becomes.

## 5. Map the site to the protocol {#map}

- `src/links.rs` reads the links PeerTube shows (`/w/<id>`, `/videos/watch/<id>`, `/c/<handle>`, `/a/<handle>`)
  and backs `resolve_url`, which tells the server whether a link is a video or a channel.
- `src/api.rs` holds the PeerTube JSON it reads; `src/map.rs` turns it into the protocol types.
- `video` returns the HLS playlist PeerTube offers in `streams.hls`, or its files in `streams.files`, with the
  captions as `subtitles`. With neither, it reports `unavailable` and says why.
- Paging is an opaque string: return `nextPage`, and the server gives it back for the next page.

## 6. Test it {#test}

```sh
cargo test
cargo build --release --target wasm32-unknown-unknown
```

Then run the `.wasm` in the server's engine, with its limits, using the `typetype-plugin` tool
([Testing](/developers/plugins/testing) shows how to get it):

```sh
WASM=target/wasm32-unknown-unknown/release/typetype_plugin_peertube.wasm
./typetype-plugin validate $WASM
./typetype-plugin test $WASM
echo '{"instances": ["framatube.org"]}' > settings.json
./typetype-plugin run -settings settings.json $WASM search blender
```

```text
loaded video.typetype.peertube 1.0.0 in 201ms
search took 404ms
```

## 7. Try it on your server {#try}

In the admin console, a plugin from the index installs with one click. A build of your own can be sent to
`POST /admin/plugins/upload` with `{"wasm": "<base64>"}`: the first answer is `409 plugin_approval_required` with the
hosts to approve, and sending the same body with `"approve": <that policy>` activates it. Its service then shows in
the source picker of every app.

## 8. Publish it {#publish}

Push a `v<version>` tag that matches `Cargo.toml`. The CI attests the build and publishes the release, then you add
the plugin to the index: see [Publishing](/developers/plugins/publishing).
