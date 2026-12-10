# iOS and tvOS apps

[TypeType-IOS](https://github.com/TypeType-Video/TypeType-IOS) runs on iPhone and iPad, and
[TypeType-tvOS](https://github.com/TypeType-Video/TypeType-tvOS) on Apple TV, both from version 17. They are written in
Swift, licensed under MPL-2.0, use no WebView, and only talk to a TypeType server.

## Code layout {#layout}

| Path | What it holds |
| --- | --- |
| `TypeTypeIOS/App` | App entry and navigation |
| `TypeTypeIOS/Core` | Networking, accounts, storage, models, localization, security |
| `TypeTypeIOS/DesignSystem` | Shared interface components |
| `TypeTypeIOS/Features` | One folder per screen family |
| `TypeTypePlayerKit` | The playback engine, shared by both apps |
| `TypeTypeTV` | The Apple TV app (tvOS repository only) |
| `project.yml` | The XcodeGen project description |

The tvOS repository carries the same `TypeTypeIOS` folder: the Apple TV app shares its networking, accounts and
playback core with the iOS app, and adds its own screens made for the Siri Remote.

## Playback {#playback}

`TypeTypePlayerKit` does not use AVPlayer for YouTube. It reads the fragmented MP4 segments of a SABR session from
the server (`MP4`), turns them into sample buffers (`Media`), and renders them itself (`Player`), with a bounded
buffer policy (`BufferPolicy.swift`). The apps report progress, history and playback sessions to the server like the
other clients.

## Build and test {#build}

You need Xcode and [XcodeGen](https://github.com/yonaskolb/XcodeGen).

```sh
xcodegen generate
open TypeTypeIOS.xcodeproj
xcodebuild -project TypeTypeIOS.xcodeproj -scheme TypeTypeIOSUnit \
  -destination "platform=iOS Simulator,name=iPhone 17" test
```

In the tvOS repository, pick the `TypeTypeTV` scheme and an Apple TV simulator.

## Publication {#publication}

GitHub Actions runs the unit tests and an unsigned build on every push and pull request. In the iOS repository, a
version tag builds the unsigned IPA and its SHA-256 and attaches them to the release; it is signed by whoever
sideloads it.
