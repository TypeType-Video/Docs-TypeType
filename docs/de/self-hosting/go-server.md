# Go-Server (Beta)

TypeType Server läuft in Go: [TypeType-Server](https://github.com/TypeType-Video/TypeType-Server).
Neue Installationen nutzen ihn standardmäßig; er ist in der Beta. Er beantwortet dieselbe API mit derselben Datenbank,
denselben Einstellungen und denselben Secrets wie der Kotlin-Server, daher funktionieren die Web-App sowie
die Android- und TV-Apps ohne Änderung mit ihm. Installationen, die vor dieser Umstellung entstanden sind,
behalten den Kotlin-Server, bis Sie wechseln.

## Bevor Sie beginnen {#requirements}

| Ressource | Menge |
| --- | --- |
| Arbeitsspeicher | Etwa 200 MB |
| Speicherplatz | Etwa 30 MB für das Image |

Was sich an Ihrem Stack ändert: Der Container `typetype-server` verwendet das Go-Image. Beim ersten
Start fügt er der Datenbank eine Tabelle hinzu, `go_schema_state`, und lässt alles andere unverändert.

Sichern Sie zuerst die Datenbank ([Backups](./maintenance#database)), wenn die Instanz in Gebrauch ist.

## Eine ältere Installation auf den Go-Server umstellen {#install}

Wenn Ihre Instanz noch mit dem Kotlin-Server läuft, empfehle ich, jetzt mit der Migration zu beginnen:
Der Go-Server ist schneller, und Ihre Rückmeldungen helfen, ihn fertigzustellen.

```sh
curl -fsSL https://raw.githubusercontent.com/TypeType-Video/TypeType/main/scripts/install-stack.sh | bash -s -- --server go
```

Der Installer behält diese Wahl bei späteren Updates. Der Go-Server folgt `--version` und `--rc`
wie die anderen Images. Seine Images tragen die TypeType-Version seit 1.21.0, daher behält ein Stack,
der auf eine ältere Version festgelegt ist, den Kotlin-Server. Mit `--beta` folgt er seinen Beta-Images.

## Den Kotlin-Server verwenden {#switch-back}

```sh
curl -fsSL https://raw.githubusercontent.com/TypeType-Video/TypeType/main/scripts/install-stack.sh | bash -s -- --server kotlin
```

Das funktioniert bei einer neuen wie bei einer bestehenden Installation, und das Installationsprogramm
behält diese Wahl bei späteren Updates. Was der Go-Server geschrieben hat, bleibt für den Kotlin-Server lesbar.

## Von Hand {#install-by-hand}

Fügen Sie `docker-compose.go.yml` zu den Compose-Dateien hinzu, die Sie bereits verwenden:

```sh
docker compose -f docker-compose.yml -f docker-compose.go.yml --env-file .env up -d typetype-server
```

## Gut zu wissen {#differences}

- Die Server-Logs gehen in die Ausgabe des Containers (`docker compose logs typetype-server`), nicht in Dateien.
