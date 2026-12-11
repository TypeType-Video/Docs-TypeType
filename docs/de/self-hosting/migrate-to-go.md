# Zum Go-Server wechseln

Diese Seite stellt eine Instanz, die noch den Kotlin-Server nutzt, auf den [Go-Server](./go-server) um. Der Go-Server
beantwortet dieselbe API mit derselben Datenbank, denselben Einstellungen und Geheimnissen: Konten, Bibliotheken und
Anmeldesitzungen bleiben, wie sie sind, und jede App funktioniert ohne Änderung weiter.

<div class="tt-diagram" tabindex="0">
<!--@include: @/diagrams/de/05-migrate-to-go.svg-->
</div>

## Prüfen, was läuft {#check}

```sh
docker compose ps --format '{{.Service}} {{.Image}}' typetype-server
```

Ein Image namens `typetype-server-go` bedeutet, dass die Instanz schon den Go-Server nutzt; dann ist nichts zu tun.
Ein Image namens `typetype-server` ist der Kotlin-Server.

Der Go-Server trägt die TypeType-Version ab 1.21.0. Ein Stack, der mit `TYPETYPE_VERSION` auf eine ältere Version
festgelegt ist, aktualisiert zuerst auf 1.21.0 oder neuer ([Aktualisieren](./maintenance#updating)).

## 1. Sichern {#backup}

Sichern Sie die Datenbank vor dem Wechsel, wie unter [Backups](./maintenance#database). Der Go-Server fügt nur eine
Tabelle hinzu, `go_schema_state`, aber mit einer Sicherung kommen Sie genau zum vorherigen Stand zurück.

## 2. Wechseln {#switch}

```sh
curl -fsSL https://raw.githubusercontent.com/TypeType-Video/TypeType/main/scripts/install-stack.sh | bash -s -- --server go
```

Der Installer fügt `docker-compose.go.yml` zu Ihren Compose-Dateien hinzu, legt das Geheimnis an, das die Daten
kontogebundener Plugins verschlüsselt, und startet den Server neu. Er behält diese Wahl bei späteren Updates, mit
`--version`, `--rc` und `--beta` gleichermaßen.

Von Hand fügen Sie die Datei zu den Compose-Dateien hinzu, die Sie schon nutzen:

```sh
docker compose -f docker-compose.yml -f docker-compose.go.yml --env-file .env up -d typetype-server
```

## 3. Prüfen {#verify}

- `docker compose ps typetype-server` zeigt den Server als gesund.
- Die Web-App öffnet sich, und Sie sind noch angemeldet.
- Ein Video spielt, und Verlauf und Abos sind da.
- Die Admin-Konsole zeigt dieselben Nutzer und Einstellungen.

## Was sich ändert {#changes}

- Protokolle gehen in die Ausgabe des Containers: `docker compose logs typetype-server`. Der Kotlin-Server schrieb
  Dateien.
- Der Server braucht etwa 200 MB Speicher, weit weniger als der Java-Server.
- Einstellungen, die nur der Kotlin-Server las, etwa seine Java-Speicheroptionen, wirken nicht mehr.

## Zurückwechseln {#go-back}

```sh
curl -fsSL https://raw.githubusercontent.com/TypeType-Video/TypeType/main/scripts/install-stack.sh | bash -s -- --server kotlin
```

Was der Go-Server geschrieben hat, bleibt für den Kotlin-Server lesbar. Wenn etwas schiefging, stellen Sie die
Sicherung aus Schritt 1 wieder her und [melden Sie es](./reporting-issues).
