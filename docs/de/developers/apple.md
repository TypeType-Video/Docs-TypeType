# iOS- und tvOS-Apps

[TypeType-IOS](https://github.com/TypeType-Video/TypeType-IOS) läuft auf iPhone und iPad,
[TypeType-tvOS](https://github.com/TypeType-Video/TypeType-tvOS) auf Apple TV, beide ab Version 17. Sie sind in Swift
geschrieben, stehen unter MPL-2.0, nutzen keine WebView und sprechen nur mit einem TypeType-Server.

## Aufbau des Codes {#layout}

| Pfad | Inhalt |
| --- | --- |
| `TypeTypeIOS/App` | Einstiegspunkt und Navigation |
| `TypeTypeIOS/Core` | Netzwerk, Konten, Speicher, Modelle, Übersetzungen, Sicherheit |
| `TypeTypeIOS/DesignSystem` | Gemeinsame Oberflächenkomponenten |
| `TypeTypeIOS/Features` | Ein Ordner pro Bildschirmfamilie |
| `TypeTypePlayerKit` | Die Wiedergabe-Engine, die beide Apps teilen |
| `TypeTypeTV` | Die Apple-TV-App (nur im tvOS-Repository) |
| `project.yml` | Die Projektbeschreibung für XcodeGen |

Das tvOS-Repository enthält denselben Ordner `TypeTypeIOS`: Die Apple-TV-App teilt Netzwerk, Konten und
Wiedergabekern mit der iOS-App und ergänzt eigene Bildschirme für die Siri Remote.

## Wiedergabe {#playback}

`TypeTypePlayerKit` nutzt AVPlayer nicht für YouTube. Es liest die fragmentierten MP4-Segmente einer SABR-Sitzung vom
Server (`MP4`), macht daraus Sample Buffers (`Media`) und rendert sie selbst (`Player`), mit einer begrenzten
Pufferregel (`BufferPolicy.swift`). Die Apps melden Fortschritt, Verlauf und Wiedergabesitzungen an den Server wie die
anderen Clients.

## Bauen und testen {#build}

Sie brauchen Xcode und [XcodeGen](https://github.com/yonaskolb/XcodeGen).

```sh
xcodegen generate
open TypeTypeIOS.xcodeproj
xcodebuild -project TypeTypeIOS.xcodeproj -scheme TypeTypeIOSUnit \
  -destination "platform=iOS Simulator,name=iPhone 17" test
```

Im tvOS-Repository wählen Sie das Schema `TypeTypeTV` und einen Apple-TV-Simulator.

## Veröffentlichung {#publication}

GitHub Actions führt bei jedem Push und Pull Request die Unit-Tests und einen unsignierten Build aus. Im
iOS-Repository baut ein Versions-Tag das unsignierte IPA und seine SHA-256-Summe und hängt sie an das Release; signiert
wird es von der Person, die es sideloadet.
