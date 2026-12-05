# Entwickler

Dieser Bereich richtet sich an alle, die TypeType verändern oder darauf aufbauen: den Server, die Apps, die
Wiedergabe-Engine und Plugins. Wer eine Instanz betreibt, findet alles unter [Selbst hosten](/de/self-hosting/introduction);
wer Videos schaut, im [Benutzerhandbuch](/de/guide/).

## Die Komponenten {#components}

| Komponente | Repository | Sprache | Aufgabe |
| --- | --- | --- | --- |
| Server | [TypeType-Server-Go](https://github.com/TypeType-Video/TypeType-Server-Go) | Go | API, Extraktion, Wiedergabesitzungen, Konten, Plugins |
| Token | [TypeType-Token](https://github.com/TypeType-Video/TypeType-Token) | TypeScript (Bun) | YouTube-PO-Tokens, Player-Entschlüsselung, Metadaten der SABR-Sitzungen |
| Web-App | [TypeType-Frontend](https://github.com/TypeType-Video/TypeType-Frontend) | TypeScript (React) | Die Website, ihr Player, die Admin-Konsole |
| Player | [TypeType-Player](https://github.com/TypeType-Video/TypeType-Player) | TypeScript | `@typetype/mse`, die SABR-Wiedergabe-Engine der Web-App |
| TV-App | [TypeType-TV](https://github.com/TypeType-Video/TypeType-TV) | Kotlin | Android-TV-Client |
| Android-App | [TypeType-Android](https://github.com/TypeType-Video/TypeType-Android) | Kotlin | Client für Smartphone und Tablet |
| Live | [TypeType-Live](https://github.com/TypeType-Video/TypeType-Live) | Go | Twitch-Streams und -Chat |
| Kodi-Add-on | [TypeType-Kodi](https://github.com/TypeType-Video/TypeType-Kodi) | Python | Kodi-Client |
| Plugins | [TypeType-Plugins](https://github.com/TypeType-Video/TypeType-Plugins) | TOML-Index | Die Liste der Plugins, die ein Server installieren kann |

Der Kotlin-Server, [TypeType-Server](https://github.com/TypeType-Video/TypeType-Server), betreibt noch ältere
Installationen. Der Go-Server beantwortet dieselbe API mit derselben Datenbank, daher funktioniert jeder Client mit
beiden; neue Arbeit landet in Go.

## Wie sie miteinander sprechen {#how-they-talk}

```mermaid
flowchart LR
    W[Web-App] -->|/api| S[Server]
    TV[TV, Android, Kodi] -->|/api| S
    S --> P[(PostgreSQL)]
    S --> D[(Dragonfly)]
    S -->|Tokens, Entschlüsselung| T[Token]
    S -->|Twitch| L[Live]
    S -->|WebAssembly| X[Plugins]
    S -->|Extraktion, Medien| Y[YouTube, Bilibili, NicoNico]
```

Clients sprechen nur mit dem Server, nie mit YouTube oder einer anderen Seite. Der Server hält Konten und
Einstellungen in PostgreSQL und kurzlebigen Zustand (SABR-Sitzungen, Caches, Anmeldecodes) in Dragonfly.

## Eine YouTube-Wiedergabe {#youtube-playback}

1. Der Client fragt `/streams/youtube/sabr?url=` nach dem Video: Titel, Formate und ihre itags.
2. Der Server holt die Sitzungsmetadaten und ein PO-Token von Token und öffnet dann eine SABR-Sitzung mit YouTube.
3. Die Web-App spielt sie mit `@typetype/mse`, die TV-App mit ihrer eigenen Media3-SABR-Quelle. Beide laden die
   Initialisierungs- und Mediensegmente der gewählten itags vom Server, der sie von YouTube weiterleitet.
4. Player, die nur eine Adresse öffnen, wie Kodi, verwenden `/sabr/manifest/{videoId}`: ein statisches MPD über
   dieselbe Sitzung.

[Wiedergabe und Downloads](/de/project/playback) beschreibt Sitzung, Puffer und Fehlerbehandlung im Detail.

## Eine Bilibili- oder NicoNico-Wiedergabe {#provider-playback}

Der Server extrahiert die direkten Streams und gibt sie über `/media/`-Links zurück, die er weiterleitet, sodass die
Adresse des Zuschauers die Seite nie erreicht. Web- und TV-App spielen Video- und Audiospur zusammen ab. Kodi verwendet
`/streams/manifest?url=`: ein statisches MPD über die direkten Streams, oder mit `format=hls` einen einzigen HLS-Master
über die getrennten Playlists von NicoNico.

## Konten und Synchronisierung {#accounts}

Jeder Client meldet sich beim selben Server an, mit Passwort, OIDC oder einem Code von einem anderen angemeldeten Gerät
(`/auth/device/start`, dann `/link?code=` im Web). Verlauf, Fortschritt, Abos, Playlists und Einstellungen liegen auf
dem Server, sodass ein auf dem Fernseher begonnenes Video im Web weiterläuft. Ein Client speichert seine Position mit
`PUT /progress?url=` und seinen Verlauf mit `POST /history`.

## Wie es weitergeht {#next}

- [Server](/de/developers/server), [Web-App](/de/developers/frontend), [Player](/de/developers/player),
  [TV- und Android-Apps](/de/developers/apps), [Live und Token](/de/developers/live-and-token).
- [Plugins](/de/developers/plugins/): einen Dienst zum Server hinzufügen oder einen neuen Client bauen.
- [Mitwirken](/de/developers/contributing): Branches, Commits, Pull Requests und Releases.
