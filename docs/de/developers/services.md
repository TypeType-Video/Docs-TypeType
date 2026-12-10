# Downloader, Recommender und Signals

Drei weitere Repositorys umgeben den Server. Clients rufen sie nie direkt auf.

## Downloader {#downloader}

[TypeType-Downloader](https://github.com/TypeType-Video/TypeType-Downloader) erledigt die Downloads, um die der
Server ihn bittet. Er bekommt einen Job mit den Streams, die der Server schon gewählt hat, lädt sie mit parallelen
HTTP-Range-Anfragen (oder SABR-Segmenten bei YouTube), muxt Audio und Video ohne Neukodierung und legt die Datei auf
der lokalen Platte oder in S3-kompatiblem Speicher wie Garage ab. Er ist in Go geschrieben, mit libavformat über cgo,
und hält seine Jobs in PostgreSQL.

| Methode | Pfad | Zweck |
| --- | --- | --- |
| `POST` | `/jobs` | Einen Job anlegen |
| `GET` | `/jobs/{id}` | Zustand und Fortschritt: `queued`, `running`, `done` oder `failed` |
| `GET` | `/jobs/{id}/events` | Dieselben Updates als Server-Sent Events |
| `GET` | `/jobs/{id}/artifact` | Die fertige Datei |
| `POST` | `/jobs/{id}/cancel` | Einen wartenden oder laufenden Job abbrechen |
| `DELETE` | `/jobs/{id}` | Einen fertigen Job und seine Datei löschen |

Der Server erreicht ihn über `DOWNLOADER_SERVICE_URL` und reicht ihn den Apps unter `/downloader/...` durch; die
Extraktion bleibt im Server.

```sh
gofmt -w cmd internal
go test ./...
go build ./...
```

Er braucht Go, eine C-Toolchain und die Entwicklungsbibliotheken von libavformat, libavcodec und libavutil. Sein
`docker compose up -d --build` startet ihn mit Datenbank und Speicher für die lokale Arbeit.

## Recommender {#recommender}

[TypeType-Recommender](https://github.com/TypeType-Video/TypeType-Recommender) ist ein optionaler, experimenteller
Python-Dienst, der die Startseite ordnet. Der Server schickt ihm, was er für eine Seite braucht, und behält jede
Entscheidung über Daten: Er holt die Videos und wendet Sperren und Familienfilter auf alles an, was zurückkommt. Der
Recommender wählt nur Reihenfolge und Reihen und erklärt jede Reihe.

- Er braucht PostgreSQL mit `pgvector` und etwa 2 GB Speicher; sein Sprachmodell (etwa 1 GB) lädt beim ersten Start
  herunter.
- Ein neuer Algorithmus ist eine Datei in `recommender/algorithms/`. Er sagt, was er liest, legt jede Einstellung
  offen und erklärt jede Reihe, die er erzeugt.
- `docker compose up -d --build` startet ihn auf Port 8190; `uv run pytest` führt die Tests mit einem Ersatz für das
  Modell aus.

[Recommender](/de/self-hosting/recommender) erklärt, wie ein Admin ihn einschaltet.

## Signals {#signals}

[TypeType-Signals](https://github.com/TypeType-Video/TypeType-Signals) ist ein Forschungs-Repository, kein Dienst. Es
untersucht, was eine Empfehlung nützlich macht, und hält jedes Ergebnis als konkretes Beispiel fest. Ein Ergebnis,
das der Offline-Auswertung des Servers standhält, wird zu Code im Server oder zu einem eigenen Dienst. Nichts darin
wählt aus, was eine Person auf TypeType sieht, und die untersuchten Daten verlassen es nie.
