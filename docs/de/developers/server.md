# Server

Der Server ist [TypeType-Server-Go](https://github.com/TypeType-Video/TypeType-Server-Go): eine einzige statische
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
| `DOWNLOADER_SERVICE_URL` | `http://typetype-downloader:18093` | TypeType-Downloader |
| `PLUGINS_OFFICIAL_INDEX_URL`, `PLUGINS_COMMUNITY_INDEX_URL` | TypeType-Plugins | Plugin-Indizes |
| `PLUGINS_OUTBOUND_PROXY_URL` | | Proxy für jede Anfrage eines Plugins |
| `PLUGINS_CACHE_DIR` | temporäres Verzeichnis des Systems | Cache der kompilierten Plugins |

## Datenbank und Migrationen {#database}

`internal/db/schema.sql` legt die Tabellen einer neuen Datenbank an, und `internal/db/migrations.sql` bringt eine ältere
bei jedem Start der Reihe nach auf den neuesten Stand. Beide hinterlassen das Schema genau so wie der Kotlin-Server,
sodass sich beide Server eine Datenbank teilen können; der Go-Server fügt nur seine eigene Tabelle `go_schema_state`
hinzu. Eine Schemaänderung gehört ans Ende von `migrations.sql` und muss zweimal ausführbar sein (`IF NOT EXISTS`).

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

## Ausgehendes Netzwerk {#network}

Der Server erreicht YouTube, Bilibili, NicoNico und die Seiten der Plugins direkt oder über
`YOUTUBE_OUTBOUND_PROXY_URL` und `PLUGINS_OUTBOUND_PROXY_URL`. Anfragen von Plugins prüft `internal/netguard`: Ein
Name, der zu einer privaten, Loopback- oder Link-Local-Adresse auflöst, wird abgelehnt, vor und nach jeder Weiterleitung.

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
