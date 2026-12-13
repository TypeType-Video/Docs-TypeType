# Entwickler

Dieser Bereich richtet sich an alle, die TypeType verändern oder darauf aufbauen: den Server, die Apps, die
Wiedergabe-Engine und Plugins. Wer eine Instanz betreibt, findet alles unter [Selbst hosten](/de/self-hosting/introduction);
wer Videos schaut, im [Benutzerhandbuch](/de/guide/).

## Die Komponenten {#components}

| Komponente | Repository | Sprache | Aufgabe |
| --- | --- | --- | --- |
| Server | [TypeType-Server](https://github.com/TypeType-Video/TypeType-Server) | Go | API, Extraktion, Wiedergabesitzungen, Konten, Plugins |
| Token | [TypeType-Token](https://github.com/TypeType-Video/TypeType-Token) | TypeScript (Bun) | YouTube-PO-Tokens, Player-Entschlüsselung, Metadaten der SABR-Sitzungen |
| Web-App | [TypeType-Frontend](https://github.com/TypeType-Video/TypeType-Frontend) | TypeScript (React) | Die Website, ihr Player, die Admin-Konsole |
| Player | [TypeType-Player](https://github.com/TypeType-Video/TypeType-Player) | TypeScript | `@typetype/mse`, die SABR-Wiedergabe-Engine der Web-App |
| TV-App | [TypeType-TV](https://github.com/TypeType-Video/TypeType-TV) | Kotlin | Android-TV-Client |
| Android-App | [TypeType-Android](https://github.com/TypeType-Video/TypeType-Android) | Kotlin | Client für Smartphone und Tablet |
| Live | [TypeType-Live](https://github.com/TypeType-Video/TypeType-Live) | Go | Twitch-Streams und -Chat |
| Kodi-Add-on | [TypeType-Kodi](https://github.com/TypeType-Video/TypeType-Kodi) | Python | Kodi-Client |
| iOS-App | [TypeType-IOS](https://github.com/TypeType-Video/TypeType-IOS) | Swift | iPhone- und iPad-Client |
| tvOS-App | [TypeType-tvOS](https://github.com/TypeType-Video/TypeType-tvOS) | Swift | Apple-TV-Client |
| Downloader | [TypeType-Downloader](https://github.com/TypeType-Video/TypeType-Downloader) | Go | Download-Jobs, Muxing, Speicher |
| Recommender | [TypeType-Recommender](https://github.com/TypeType-Video/TypeType-Recommender) | Python | Optionale Sortierung der Startseite, experimentell |
| Signals | [TypeType-Signals](https://github.com/TypeType-Video/TypeType-Signals) | Forschung | Studien für die Empfehlungen, kein Dienst |
| Stack | [TypeType](https://github.com/TypeType-Video/TypeType) | Compose, shell | Die Compose-Dateien, der Installer und das Release-Skript |
| Plugins | [TypeType-Plugins](https://github.com/TypeType-Video/TypeType-Plugins) | TOML-Index | Die Liste der Plugins, die ein Server installieren kann |

Der Kotlin-Server, [TypeType-Server-Kotlin](https://github.com/TypeType-Video/TypeType-Server-Kotlin), betreibt noch ältere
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
    S -->|Jobs| DL[Downloader]
    S -.->|optional| R[Recommender]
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

## Glossar {#glossary}

| Begriff | Bedeutung |
| --- | --- |
| SABR | Das Streaming-Protokoll von YouTube: Der Player fragt mit dem Zustand seines Puffers nach dem nächsten Stück, statt feste Segmentadressen zu laden. |
| SABR-Sitzung | Was der Server pro Wiedergabe hält (`/sabr/playback/*`): das Video, seine Formate, die Position und den Wiedergabezustand, den YouTube zurückgab. |
| PO-Token | Proof-of-Origin-Token, das YouTube bei jeder Wiedergabe verlangt. Token erzeugt es, der Server hängt es an. |
| Attestierung | Die Prüfung, mit der YouTube PO-Tokens ausgibt. Schlägt sie fehl, liefert YouTube kurze Vorschauen oder verweigert das Video. |
| itag | Die Nummer, die YouTube jedem Format gibt (Auflösung, Codec, Audio oder Video). |
| Gerätecode | Anmeldung auf einem Fernseher oder in Kodi mit einem Code, der auf einem angemeldeten Telefon oder Computer bestätigt wird. |
| Plugin | Ein WebAssembly-Modul, das der Server ausführt, um einen Dienst hinzuzufügen oder für ein Konto zu handeln; es läuft nie in einem Client. |
| Kontogebundenes Plugin | Ein Plugin, das erfährt, was eine Person abspielt, nachdem sie es eingeschaltet und mit einem Geheimnis verbunden hat. |
| RC | Release Candidate: die nächste Version, zum Testen veröffentlicht, bevor sie ein Release wird. |

## Wie es weitergeht {#next}

- [Erste Schritte](/de/developers/getting-started): der ganze Stack auf Ihrem Rechner.
- [Server](/de/developers/server), [API-Referenz](/de/developers/api), [Web-App](/de/developers/frontend),
  [Player](/de/developers/player), [Live und Token](/de/developers/live-and-token),
  [Downloader, Recommender und Signals](/de/developers/services).
- [TV- und Android-Apps](/de/developers/apps), [iOS- und tvOS-Apps](/de/developers/apple),
  [Kodi-Add-on](/de/developers/kodi).
- [Plugins](/de/developers/plugins/): einen Dienst zum Server hinzufügen, für ein Konto handeln oder einen neuen Client
  schreiben.
- [Mitwirken](/de/developers/contributing): Branches, Commits, CI, Pull Requests und Releases.
- [Sicherheit und Datenschutz](/de/developers/security): was jede Komponente speichert und sendet.
