# Server

Der Server ist [TypeType-Server](https://github.com/TypeType-Video/TypeType-Server): eine einzige statische
Go-Binärdatei, die die API bereitstellt, YouTube, Bilibili und NicoNico extrahiert, die SABR-Wiedergabesitzungen
betreibt, die Konten verwaltet und die Plugins ausführt. Sie steht unter der AGPL-3.0.

## Aufbau des Codes {#layout}

| Pfad | Inhalt |
| --- | --- |
| `cmd/typetype-server` | Der Einstiegspunkt des Servers |
| `cmd/typetype-plugin` | Das Plugin-Werkzeug: ein Plugin validieren, testen und ausführen, die Protokollreferenz ausgeben |
| `internal/api` | HTTP-Routen, eine Datei pro Bereich, und der Router |
| `internal/auth` | Passwörter, Zugriffs- und Erneuerungstokens, OIDC |
| `internal/youtube`, `internal/sabr` | YouTube-Extraktion und SABR-Sitzungen |
| `internal/bilibili`, `internal/niconico` | Die anderen eingebauten Dienste |
| `internal/plugins` | Die WebAssembly-Plugin-Engine, ihr Katalog und ihre Admin-Aktionen |
| `internal/db`, `internal/store` | Schema, Migrationen und Datenzugriff |
| `internal/portability` | Importe aus YouTube Takeout und anderen Apps, und Kontoexporte |
| `internal/recommend`, `internal/recommender` | Empfehlungen der Startseite und die Anbindung des optionalen Recommenders |
| `internal/cache` | Zugriff auf Dragonfly |
| `internal/netguard` | Lehnt ausgehende Anfragen an private Adressen ab |
| `internal/config` | Umgebungsvariablen |
| `api/` | Der OpenAPI-Vertrag, den der Server erfüllt |

## Bauen und starten {#build}

Sie brauchen Go 1.27, PostgreSQL und Dragonfly.

```sh
go build -o bin/typetype-server ./cmd/typetype-server
DATABASE_URL=jdbc:postgresql://127.0.0.1:5432/typetype DRAGONFLY_URL=redis://127.0.0.1:6379 \
  JWT_SECRET=change-me ALLOWED_ORIGINS=http://localhost:5173 bin/typetype-server
```

Der Server lauscht auf Port 8080 und beantwortet sowohl `/api/...` als auch dieselben Pfade ohne Präfix; er
funktioniert also hinter dem Proxy des Web-Containers wie auch allein. Prüfen Sie ihn mit
`curl http://localhost:8080/instance`.

## Konfiguration {#configuration}

Der Server liest Umgebungsvariablen. [Konfiguration](/de/self-hosting/configuration) listet die Einstellungen des
Stacks; diese liest der Server selbst:

| Variable | Standard | Zweck |
| --- | --- | --- |
| `PORT` | `8080` | Port, auf dem er lauscht |
| `DATABASE_URL`, `DATABASE_USER`, `DATABASE_PASSWORD` | lokales `typetype` | PostgreSQL |
| `DRAGONFLY_URL` | `redis://localhost:6379` | Dragonfly, über das Redis-Protokoll |
| `JWT_SECRET` | zufällig | Signiert die Zugriffstokens; ohne es enden Anmeldungen bei jedem Neustart |
| `ALLOWED_ORIGINS` | erforderlich | Kommagetrennte Origins, die die API aus einem Browser aufrufen dürfen, oder `*` |
| `SUBTITLE_SERVICE_URL` | `http://typetype-token:8081` | TypeType-Token |
| `YOUTUBE_TOKEN_SERVICE_URL` | `SUBTITLE_SERVICE_URL` | TypeType-Token für die YouTube-Anmeldung, wenn es getrennt läuft |
| `YOUTUBE_OUTBOUND_PROXY_URL` | | Proxy für jede Anfrage an YouTube |
| `YOUTUBE_HEALTH_CHECK_ENABLED` | `true` | Prüft beim Start und im Hintergrund, ob YouTube noch abspielt. `false` schaltet das ab: Sitzungen werden dann nur erneuert, wenn ein Video es braucht |
| `DOWNLOADER_SERVICE_URL` | `http://typetype-downloader:18093` | TypeType-Downloader |
| `PLUGINS_OFFICIAL_INDEX_URL`, `PLUGINS_COMMUNITY_INDEX_URL` | TypeType-Plugins | Plugin-Indizes |
| `PLUGINS_OUTBOUND_PROXY_URL` | | Proxy für jede Anfrage eines Plugins |
| `PLUGINS_CACHE_DIR` | temporäres Verzeichnis des Systems | Cache der kompilierten Plugins |

## Datenbank und Migrationen {#database}

`internal/db/schema.sql` legt die Tabellen einer neuen Datenbank an, und `internal/db/migrations.sql` bringt eine ältere
bei jedem Start der Reihe nach auf den neuesten Stand. Sie ergänzen nur, was der archivierte Kotlin-Server hinterlassen
hat: neue Tabellen und Spalten, nie eine Änderung, mit der er die Datenbank nicht mehr lesen könnte. Eine Schemaänderung gehört ans Ende von `migrations.sql` und muss zweimal ausführbar sein (`IF NOT EXISTS`).

## Cache {#cache}

`internal/cache` spricht mit Dragonfly über das Redis-Protokoll. Dort liegt, was verloren gehen darf: Stream- und
Such-Caches, der Zustand der SABR-Sitzungen, Anmeldecodes, Spuren von Gästen und Zähler für Limits. Nichts davon
muss einen Neustart von Dragonfly überleben.

## YouTube und SABR {#youtube}

`internal/youtube` extrahiert Videos, Kanäle, Suche, Kommentare und Trends. `internal/sabr` führt die
Wiedergabesitzungen: Es holt bei [Token](/de/developers/live-and-token#token) die Sitzungsmetadaten und ein PO-Token,
lädt die Segmente der Formate, die ein Player anfragt, hält ein begrenztes Fenster davon im Speicher und erholt sich,
wenn YouTube eine Sitzung beendet. Die Routen liegen in `internal/api/sabr*.go` und `streams.go`.
[Wiedergabe und Downloads](/de/project/playback) beschreibt den ganzen Weg.

## API und Authentifizierung {#api}

`api/openapi.yaml` ist der Vertrag, auf den sich die Clients verlassen. Jede Route wird in `internal/api` mit
`rt.Handle(method, path, handler)` registriert und von einem von drei Wächtern umschlossen:

| Wächter | Wer aufrufen darf |
| --- | --- |
| keiner | Alle; manche Routen lesen trotzdem das Konto, wenn ein Token mitgeschickt wird |
| `authed` | Eine angemeldete Person, mit `Authorization: Bearer <Zugriffstoken>` |
| `adminOnly` | Ein Administrator |

Ein Zugriffstoken ist kurzlebig. Das Erneuerungstoken kommt als Cookie `refresh_token`; `POST /auth/refresh` gibt ein
neues Zugriffstoken zurück und rotiert das Cookie. Apps, die keine Cookies behalten können, schicken es im Body als
`{"token": ...}`.

Fehler sind JSON: `{"error": message, "code": code, "requestId": id}`. Der `code` ist stabil und wird von den Apps
übersetzt; die `requestId` steht in den Serverprotokollen.

## Konten {#accounts}

`internal/auth` verwaltet die Nutzer: mit Argon2id gehashte Passwörter, Access-Tokens, Refresh-Tokens, OIDC und
Profile. Ein Gastkonto (`POST /auth/guest`) hat Einstellungen und Verlauf auf dem Server, aber kein Passwort. Ein
anderes Gerät meldet sich mit einem Code an: Es ruft `/auth/device/start` auf, die Person bestätigt den Code auf
`/link`, und das Gerät bekommt seine Tokens über `/auth/device/token`.

## Sitzungen und Präsenz {#sessions}

Die Apps melden dem Server, wer verbunden ist und was läuft:

| Route | Wann |
| --- | --- |
| `POST /sessions/activity` | Die App ist offen: Client, Gerät, Version |
| `POST /sessions/playback/start` | Ein Video oder ein Live beginnt |
| `POST /sessions/playback/progress` | Regelmäßig während der Wiedergabe, und bei Pause, Sprung oder neuer Geschwindigkeit |
| `POST /sessions/playback/stop` | Die Wiedergabe endet |

Der Body enthält `deviceId`, `videoUrl`, `title`, `thumbnail`, `channelName`, `channelUrl`, `positionMs`,
`durationMs` (null bei einem Live), `paused`, `isLive` und `playbackSpeed`. Der Server hält ihn nur im Speicher: Er
speist die Admin-Ansicht der aktiven Sitzungen, `GET /presence/now-playing` für einen persönlichen Schlüssel mit dem
Bereich `presence:read`, und die [kontogebundenen Plugins](/de/developers/plugins/account-plugins), die die Person
eingeschaltet hat. Nichts davon übersteht einen Neustart.

## Benachrichtigungen {#notifications}

- **Neue Videos.** Die Liste entsteht aus dem Abo-Feed: neue Videos der Kanäle mit eingeschalteter Glocke.
  Gelesen-Markierungen werden pro Nutzer gespeichert.
- **Twitch-Lives.** Für Nutzer mit verbundenem Twitch-Konto fragt der Server
  [Live](/de/developers/live-and-token#live), welche gefolgten Kanäle live sind, standardmäßig alle 120 Sekunden
  (`TYPE_TYPE_TWITCH_LIVE_NOTIFICATIONS_INTERVAL_SECONDS`), und speichert jeden seither begonnenen Stream. Die Person
  kann das ausschalten oder einzelne Kanäle stummschalten.
- **Push.** Geräte registrieren einen UnifiedPush-Endpunkt (`POST /notifications/push/devices`). Der Server
  verschlüsselt jede Nachricht für dieses Gerät (Web Push, RFC 8291), sodass der Push-Anbieter sie nicht lesen kann,
  und das Gerät bestätigt den Empfang. Neue Videos werden standardmäßig alle 300 Sekunden geprüft
  (`TYPE_TYPE_PUSH_NOTIFICATIONS_INTERVAL_SECONDS`); eine unbestätigte Zustellung wird nach 30 Sekunden wiederholt,
  höchstens dreimal. Twitch-Lives werden gepusht, sobald sie gespeichert sind.

## Plugins {#plugins}

`internal/plugins` führt die [Plugins](/de/developers/plugins/) in WebAssembly mit Extism auf wazero aus: den Katalog
und seine Indizes, die Installation und die Freigabe der Hosts durch den Admin, die Sandbox und ihre Grenzen,
`tt_http_fetch` hinter `internal/netguard`, den Schutzschalter, der ein fehlerhaftes Plugin pausiert, das
Zurückrollen eines schlechten Updates und den verschlüsselten Speicher dessen, was Personen
[kontogebundenen Plugins](/de/developers/plugins/account-plugins) geben (`PLUGIN_SECRET_ENCRYPTION_KEY` oder eine
Datei, die `PLUGIN_SECRET_ENCRYPTION_KEY_FILE` nennt).

## Ausgehendes Netzwerk {#network}

Der Server erreicht YouTube, Bilibili, NicoNico und die Seiten der Plugins direkt oder über
`YOUTUBE_OUTBOUND_PROXY_URL` und `PLUGINS_OUTBOUND_PROXY_URL`. Anfragen von Plugins prüft `internal/netguard`: Ein
Name, der zu einer privaten, Loopback- oder Link-Local-Adresse auflöst, wird abgelehnt, vor und nach jeder Weiterleitung.

## Eine Route hinzufügen {#add-route}

1. Den Handler in die Datei seines Bereichs in `internal/api` schreiben, oder in eine neue Datei für einen neuen
   Bereich, und ihn in der Funktion `...Routes(rt *Router)` dieses Bereichs registrieren; die eines neuen Bereichs
   wird aus `Routes` in `server.go` aufgerufen.
2. Ihn mit dem nötigen Schutz umgeben (`authed`, `adminOnly`) und Fehler mit `httpx.Error` und einem stabilen `code`
   beantworten.
3. Die Route samt `security` in `api/openapi.yaml` und der Datei ihres Bereichs unter `api/openapi/paths`
   beschreiben.
4. Sie testen, mit der Datenbank, wenn sie eine liest oder schreibt (siehe unten).

Tests, die PostgreSQL brauchen, lesen `TEST_DATABASE_URL` und werden ohne sie übersprungen. Richten Sie sie auf
eine Wegwerf-Datenbank, nie auf eine genutzte:

```sh
TEST_DATABASE_URL='postgres://typetype:typetype@127.0.0.1:5433/typetype_test?sslmode=disable' go test ./internal/...
```

## Tests und Konventionen {#tests}

```sh
go vet ./...
go test -race ./...
CGO_ENABLED=0 go build ./cmd/typetype-server
```

- Halten Sie API und JSON genau so, wie die Clients sie erwarten; eine Änderung an einer Route ändert `api/openapi.yaml`.
- Eine Verantwortung pro Datei; teilen Sie eine Datei auf, bevor sie über einige hundert Zeilen wächst.
- Kommentieren Sie nur, was der Code nicht sagen kann, etwa ein Verhalten von YouTube, von dem der Code abhängt.
- Kein CGO: Das Image ist eine statische Binärdatei auf distroless.
