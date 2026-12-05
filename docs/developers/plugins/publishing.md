# Publishing

A plugin reaches servers through the [TypeType-Plugins](https://github.com/TypeType-Video/TypeType-Plugins) index.
The index pins every version by its sha256, so a release cannot change after it is listed.

## 1. Release {#release}

Set the version in `Cargo.toml`, commit, and push a tag that matches it:

```sh
git tag v1.0.0
git push origin v1.0.0
```

The template's CI then checks that the tag matches the crate version, builds the `.wasm`, runs `validate` and the
manifest tests, creates a GitHub build attestation that ties the file to the tagged commit, and publishes a release
with that one file.

## 2. Add it to the index {#index}

Fork TypeType-Plugins and add `community/<last part of your id>.toml`:

```toml
id = "org.example.myservice"
name = "My service"
description = "One sentence that says what people get."
category = "service"
repository = "https://github.com/you/typetype-plugin-myservice"
author = "you"
license = "GPL-3.0-only"
homepage = "https://example.org"

[[versions]]
version = "1.0.0"
```

Then build the index, which downloads your release, checks it, and writes the generated files:

```sh
python3 tools/build_index.py --tool path/to/typetype-plugin
```

Commit your entry with the generated files and open a pull request. The CI runs the same checks.

For a new version, add another `[[versions]]` block and build again. Keep the older versions: a server on an older
TypeType may still need them.

## Icon {#icon}

Put a square PNG named `icon.png` at the root of your repository: 64 to 512 pixels wide, at most 64 KiB. For another
path, add `icon = "path/to/icon.png"` to your entry. SVG is refused, because it can carry scripts.

The index pins the icon at the commit of your newest release, with its sha256. A server downloads it once, checks the
hash and the format, and serves it itself, so your users' devices never contact GitHub. Without an icon, the catalog
and the service picker show a neutral puzzle piece.

## What is checked {#criteria}

The build fails, and the entry is refused, unless:

- the repository is public and its license is a free SPDX license (GPL, AGPL, LGPL, MPL, EUPL, MIT, Apache, BSD,
  ISC, 0BSD, MIT-0, Unlicense);
- the release has exactly one `.wasm`, under 32 MiB, with a build attestation from that repository at the tagged
  commit;
- the server's engine accepts the manifest, its id and version match the entry, and its manifest tests pass.

I also review the entry by hand and refuse a plugin that asks for more hosts than its service needs, or that works
around a site's paywall or account rules. Official plugins live in TypeType-Video repositories and in `official/`.

## Client integrations {#integrations}

An integration such as the Kodi add-on is listed in `integrations/` with a link instead of versions:

```toml
id = "video.typetype.kodi"
name = "Kodi"
description = "Watch your TypeType server from Kodi: sign in with a code, subscriptions, search, history and playback."
category = "integration"
repository = "https://github.com/TypeType-Video/TypeType-Kodi"
author = "Priveetee"
license = "GPL-3.0-only"
link = "https://github.com/TypeType-Video/TypeType-Kodi#install"
```

The admin console shows it in the catalog with an **Open** button that goes to `link`.
