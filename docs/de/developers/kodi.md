# Kodi-Add-on

[TypeType-Kodi](https://github.com/TypeType-Video/TypeType-Kodi) ist ein Video-Add-on für Kodi in Python, für Kodi 21
(Omega) oder neuer. Wie die anderen Apps spricht es nur mit einem TypeType-Server.

## Aufbau des Codes {#layout}

| Pfad | Inhalt |
| --- | --- |
| `main.py` | Der Einstiegspunkt, den Kodi für jeden Bildschirm aufruft |
| `resources/lib/typetype/routes.py` | Die Bildschirme: Start, Suche, Abos, Bibliothek, Kanäle |
| `resources/lib/typetype/client.py`, `session.py` | API-Aufrufe, Tokens und ihre Erneuerung |
| `resources/lib/typetype/device_login.py` | Anmeldung mit einem Code |
| `resources/lib/typetype/streams.py` | Das Manifest, das Kodi abspielt |
| `resources/lib/typetype/player.py`, `presence.py` | Fortschritt, Verlauf und was läuft, an den Server gemeldet |
| `resources/lib/typetype/store.py` | Die eigenen Einstellungen und Tokens des Add-ons |
| `tests` | Unit-Tests mit Ersatz für die Kodi-Module |
| `tools` | Textdateien und der Bau des Repositorys |

## Wie es abspielt {#playback}

Kodi öffnet eine Adresse pro Video, daher gibt das Add-on InputStream Adaptive ein Manifest des Servers:
`/sabr/manifest/{videoId}` für YouTube und `/streams/manifest?url=` für Bilibili und NicoNico. Die Einstellung für
die höchste Qualität (standardmäßig 1080p) begrenzt die angefragte Auflösung, und bei gleicher Auflösung bevorzugt es
H.264, das kleine Boxen in Hardware dekodieren.

Während ein Video läuft, speichert das Add-on die Position (`PUT /progress`), fügt es dem Verlauf hinzu und meldet
Start, Fortschritt, Pause, Sprung, Geschwindigkeit und Stopp an `/sessions/playback/*`, Lives eingeschlossen.

## Anmeldung {#sign-in}

Das Add-on holt bei `/auth/device/start` einen Code, zeigt ihn mit einem Link und fragt `/auth/device/token` ab, bis
die Person ihn im Web bestätigt. Ohne Anmeldung funktionieren Suche und Stöbern, und die Bibliothek bleibt leer. Der
Admin des Servers muss die Anmeldung mit Code erlauben.

## Entwickeln {#develop}

```sh
python3 -m unittest discover -s tests -t .
python3 tools/strings.py
python3 tools/build.py
```

`tools/strings.py` schreibt die englische und französische Textdatei aus einer Tabelle; ein neuer Text gehört dorthin.
`tools/build.py` schreibt `dist/`: das Add-on-Zip, das Zip des Repository-Add-ons, `addons.xml` und die Prüfsummen,
die Kodi prüft. Die CI führt sie auf Woodpecker aus und prüft, dass die Textdateien aktuell sind. Ein Push auf `main`
veröffentlicht das Repository, aus dem Kodi installiert, auf GitHub Pages.

Um eine Änderung auszuprobieren, packen Sie den Add-on-Ordner als Zip und nutzen **Aus ZIP-Datei installieren** in
einem Kodi-Profil, das nur für Tests dient.
