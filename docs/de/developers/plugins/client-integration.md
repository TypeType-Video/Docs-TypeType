# Eine Client-Integration schreiben

Eine Client-Integration ist eine Anwendung, die wie die offiziellen Apps mit einem TypeType-Server spricht. Diese Seite
folgt dem [Kodi-Add-on](https://github.com/TypeType-Video/TypeType-Kodi): Anmeldung per Code, API-Aufrufe, Wiedergabe
und die auf dem Server gespeicherte Position. Dieselben Schritte gelten für jeden Player oder jedes Mediacenter.

## 1. Die API finden {#instance}

Fragen Sie den Zuschauer nur nach der Serveradresse. Versuchen Sie `https://<adresse>/api/instance`, dann
`https://<adresse>/instance`: Die erste, die mit `"apiVersion": 1` antwortet, liefert die API-Basis. Jeder Pfad unten
ist relativ zu ihr.

Hinter dem Web-Container, dem normalen Weg, eine Instanz zu veröffentlichen, ist die Basis immer `/api`. Die Adresse
ohne `/api` ist nur für einen Client, der den Server-Port direkt aufruft, etwa `http://localhost:8080`. Der Server
antwortet dort mit und ohne Präfix; ein Client, der immer `/api` nutzt, funktioniert also in beiden Fällen.

## 2. Mit einem Code anmelden {#device-code}

Ein Passwort mit der Fernbedienung einzutippen ist mühsam, deshalb nutzt das Add-on einen Code:

```text
POST auth/device/start   {"deviceName": "Kodi (Wohnzimmer)"}
-> {"deviceCode": "...", "userCode": "ABCD-EFGH", "expiresIn": 600, "interval": 2}
```

Zeigen Sie `userCode` und die Seite `<instanz>/link`, auf der eine angemeldete Person ihn eingibt. Fragen Sie dann alle
`interval` Sekunden nach:

```text
POST auth/device/token   {"deviceCode": "..."}
```

| Antwort | Bedeutung |
| --- | --- |
| `200 {"accessToken": ...}` | Bestätigt. Das Erneuerungstoken kommt im Cookie `refresh_token`. |
| `400 authorization_pending`, `authorization_scanned` | Weiter nachfragen. |
| `400 slow_down` | Eine Sekunde langsamer nachfragen. |
| `400 access_denied` | Die Person hat abgelehnt. |
| `400 expired_token` | Der Code ist abgelaufen; neu beginnen. |
| `403 device_login_disabled` | Der Admin hat die Anmeldung per Code abgeschaltet. |

Bewahren Sie beide Tokens dort auf, wo nur Ihre App sie lesen kann. Senden Sie `Authorization: Bearer <accessToken>`;
bei einem `401` rufen Sie `POST auth/refresh` mit `{"token": "<Erneuerungstoken>"}` auf, behalten das neue
Zugriffstoken und das neue Cookie `refresh_token` und versuchen es einmal erneut. `POST auth/logout` mit dem Cookie
beendet die Sitzung.

## 3. Videos auflisten {#lists}

| Menü | Aufruf |
| --- | --- |
| Abos | `GET subscriptions/feed?limit=24&cursor=` -> `videos`, `nextpage` |
| Start | `GET recommendations/home?service=&limit=24&cursor=` -> `items`, `nextCursor`, `hasMore` |
| Trends | `GET trending?service=` |
| Verlauf | `GET history?limit=60&offset=` |
| Später ansehen, Favoriten | `GET watch-later`, `GET favorites` |
| Playlists | `GET playlists`, dann `GET playlists/{id}` |
| Suche | `GET search?q=&service=&nextpage=` -> `items`, `channels`, `nextpage` |
| Kanal | `POST channel/page` mit `{"url": ..., "nextpage": ...}` |
| Dienste | `GET services` |

`services` listet die eingebauten Dienste (YouTube `0`, Bilibili `5`, NicoNico `6`) und jeden genutzten Plugin-Dienst ab
der ID `1000`, mit `"kind": "plugin"`, seinen `capabilities` und ob er `available` ist. Übergeben Sie seine `id` als
`service`, um darin zu suchen oder zu stöbern. Bildlinks, die mit `/` beginnen, sind relativ zur API-Basis.

## 4. Abspielen {#playback}

Kodi spielt pro Video eine Adresse über InputStream Adaptive ab, also wählt das Add-on eine pro Dienst:

| Dienst | Adresse |
| --- | --- |
| YouTube | `sabr/manifest/{videoId}?videoItag=&audioItag=`, ein statisches MPD über eine SABR-Sitzung |
| Bilibili | `streams/manifest?url=`, ein statisches MPD über die direkten Streams |
| NicoNico | `streams/manifest?url=&format=hls`, ein einziger HLS-Master über die getrennten Playlists |
| Plugin | `hlsUrl` aus `streams/plugin?url=`, ein signierter Link der Instanz |

Lesen Sie für YouTube zuerst die Formate aus `streams/youtube/sabr?url=` und wählen Sie die itags selbst: Standardmäßig
nimmt der Server das höchste Video, das 4K-VP9 sein kann. Das Add-on nimmt das höchste unter einer Grenze, die der
Zuschauer festlegt, bei gleicher Höhe zuerst H.264, und AAC-Audio. Senden Sie das Zugriffstoken bei Manifest- und
Segmentanfragen mit.

## 5. Die Position behalten {#progress}

- Vor dem Abspielen liefert `GET progress/{url}` (der Videolink, prozentkodiert als ein einziges Pfadsegment) die
  gespeicherte Position oder `404`. Bieten Sie an, fortzusetzen oder neu zu beginnen.
- Beim Start der Wiedergabe `POST history` mit Titel, Vorschaubild, Dauer und Kanal des Videos und `progress` in
  Sekunden.
- Während der Wiedergabe und beim Stopp `PUT progress?url=` mit `{"position": <Millisekunden>}`. Das Add-on speichert
  alle 10 Sekunden.
- Lassen Sie beides weg, wenn `GET settings` des Kontos `disableWatchHistory` enthält.

## 6. Fehler anzeigen {#errors}

Jeder Fehler-Body hat einen `code`. Wenn ein Plugin geantwortet hat, enthält er auch `plugin.name`: Zeigen Sie die
Meldung, die es nennt, wie unter [Fehler](/de/developers/plugins/errors) aufgeführt, damit der Zuschauer weiß, dass der
Fehler beim Plugin oder seiner Seite liegt.

## Prüfen {#check}

Das Add-on hält die Logik, die Kodi nicht braucht (API-Client, Anmeldung, Stream-Wahl), getrennt und testet sie mit
Fakes:

```sh
python3 -m unittest discover -s tests -t .
python3 tools/build.py
```

`tools/build.py` schreibt das ZIP des Add-ons und ein Kodi-Repository (`addons.xml`, Prüfsummen) nach `dist/`.

Um eine Integration zu veröffentlichen, öffnen Sie einen Pull Request auf
[TypeType-Plugins](https://github.com/TypeType-Video/TypeType-Plugins), der eine Datei in `integrations/` hinzufügt:
siehe [Veröffentlichen](/de/developers/plugins/publishing#integrations).
