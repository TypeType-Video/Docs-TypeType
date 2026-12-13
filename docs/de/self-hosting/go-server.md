# Go-Server

TypeType Server ist in Go geschrieben: [TypeType-Server](https://github.com/TypeType-Video/TypeType-Server).
Alle neuen Installationen nutzen ihn.

Er ersetzt den Kotlin-Server, der [archiviert](https://github.com/TypeType-Video/TypeType-Server-Kotlin) ist: 1.22.0 ist
die letzte Kotlin-Version und bekommt keine Updates mehr, auch keine Sicherheitskorrekturen. Der Go-Server beantwortet
dieselbe API mit derselben Datenbank, denselben Einstellungen und denselben Secrets, daher funktionieren die Web-App
sowie die Android- und TV-Apps ohne Änderung mit ihm.

## Bevor Sie beginnen {#requirements}

| Ressource | Menge |
| --- | --- |
| Arbeitsspeicher | Etwa 200 MB |
| Speicherplatz | 30 bis 45 MB für das Image |

## Noch auf dem Kotlin-Server? {#install}

Wechseln Sie jetzt: [Zum Go-Server wechseln](./migrate-to-go) erklärt jeden Fall Schritt für Schritt, mit dem Installer,
mit den offiziellen Compose-Dateien oder mit Ihrer eigenen Datei.

## Gut zu wissen {#differences}

- Die Server-Logs gehen in die Ausgabe des Containers (`docker compose logs typetype-server`), nicht in Dateien.
- Das Image enthält ein einziges Programm und keine Shell. `docker exec` mit `sh`, `wget` oder `curl` funktioniert darin
  nicht.
- Der Healthcheck ist `["CMD", "/ko-app/typetype-server", "health"]`. Von außen nutzen Sie `GET /health` auf Port 8080.
