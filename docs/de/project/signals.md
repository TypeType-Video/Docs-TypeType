# Signals, der Empfehlungsdienst

[TypeType Signals](https://github.com/TypeType-Video/TypeType-Signals) ist der optionale Dienst, der die Startseiten-Algorithmen
enthält. Diese Seite erklärt, wie er mit Server zusammenspielt und wie ein Algorithmus
geschrieben wird. Was Nutzer sehen, steht unter
[Den eigenen Algorithmus wählen](/de/guide/algorithm); wie man ihn betreibt, unter
[Empfehlungsdienst](/de/self-hosting/recommender).

## Wer macht was {#roles}

| | TypeType-Server | Signals |
| --- | --- | --- |
| Konten, Sitzungen, Nutzerdaten | Ist dafür zuständig | Hat keine: Eine Anfrage nennt nie einen Nutzer |
| Mit YouTube sprechen | Holt jedes Video, über seine Extraktion und seinen Cache | Tut das nie |
| Blockieren, Familienfilter | Wendet sie auf alles an, was zurückkommt | Kann sie nicht umgehen |
| Videos auswählen und ordnen | Fällt auf seine eingebaute Startseite zurück | Ist für die Algorithmen zuständig |
| Was aufbewahrt wird | Auswahl, Korrekturen, Rückmeldungen, aufgebaute Seiten | Vektoren öffentlicher Videotitel und öffentlicher Videokatalog; zeitweilige Verlaufsmomentaufnahmen unter einem Schlüssel |

Server ist der einzige Aufrufer des Dienstes. Fehlt der Dienst, ist er langsam oder
schlägt er fehl, liefert Server seine eingebaute Startseite aus; eine Startseite geht
also nie kaputt.

## Eine Startseite, Schritt für Schritt {#flow}

```text
browser ── GET /recommendations/home ─▶ Server
Server  ── POST /v1/history (once, when the history changed) ─▶ Signals
Server  ── POST /v1/plan (snapshot) ─▶ Signals
Server  ◀─ the sources to fetch ───── Signals
Server:    fetches those sources, filters the candidates
Server  ── POST /v1/rank (plan id, candidates) ─▶ Signals
Server  ◀─ rows, reasons, trace ───── Signals
Server:    filters the rows again, keeps the page, serves it in slices
browser ◀─ rows ───────────────────── Server
```

1. **Momentaufnahme.** Server beschreibt die Person, ohne sie zu nennen: den
   Algorithmus, den sie gewählt hat, und seine Einstellungen, Uhrzeit und Sprache,
   ihre Abonnements und nur die Datenkategorien, die der Algorithmus angibt und die
   die Person erlaubt. Ein langer Verlauf wird einmal unter einem Schlüssel gesendet
   und danach über diesen Schlüssel benannt.
2. **Plan.** Der Algorithmus antwortet mit den Quellen, die er möchte: dem
   Abonnement-Feed, den Videos neben einem bestimmten Video, den Videos eines Kanals,
   einer Suche, den Trends oder bestimmten Videos zum Fortsetzen. Jede Quelle trägt
   den Grund, aus dem sie verlangt wurde.
3. **Abruf.** Server holt die Quellen über seinen gemeinsamen Cache und zählt jedes
   Video, das er beim Anbieter öffnen muss, gegen die Grenze der Instanz.
4. **Rangfolge.** Der Algorithmus bewertet die Kandidaten und ordnet sie in Reihen an.
   Reihen benennen Videos nur über ihre URL: Der Dienst kann kein Video auf den
   Bildschirm bringen, das Server nicht geholt und gefiltert hat.
5. **Zweiter Filter.** Server wendet Blockierung und Familienfilter erneut auf die
   Reihen an. Ein Fehler in einem Algorithmus kann kein blockiertes Video anzeigen.

Eine Seite, die innerhalb der Frist von Server nicht fertig ist, wird für diesen
Besuch durch die eingebaute Startseite ersetzt und für den nächsten weiter aufgebaut.

## Die nächsten Shorts, Schritt für Schritt {#shorts}

Für Shorts gibt es nur einen Hin- und Rückweg, weil gerade jemand scrollt: Server wartet
höchstens 150 ms.

```text
app     ── POST /recommendations/shorts/next (what was just played) ─▶ Server
Server:    keeps the viewings, gathers Shorts it already has
Server  ── POST /v1/shorts/next (viewings, candidates) ─▶ Signals
Server  ◀─ Shorts in order, reasons, what to fetch ────── Signals
Server:    filters them again, completes the page if some are missing
app     ◀─ Shorts ─────────────────────────────────────── Server
Server:    fetches what Signals asked for, for the next request
```

1. **Eine Anfrage enthält alles.** Höchstens die letzten 300 angesehenen Shorts und bis
   zu 300 Shorts, die Server schon vorrätig hat. Signals merkt sich zwischen zwei
   Anfragen nichts: Was es über die Person gelernt hat, steht in `memory`, das Server
   aufbewahrt und unverändert zurückschickt. Ein Neustart mitten in einem Besuch ändert
   deshalb nichts. `key` ist die Nummer, die Server einem Short gibt.
2. **Signals wählt und ordnet.** Shorts werden über ihre URL benannt, nur aus den
   erhaltenen. Ein Short, den es nicht erhalten hat, wird ignoriert.
3. **Signals sagt, was geholt werden soll.** Die verlangten Themen und Kanäle dienen der
   *nächsten* Anfrage, über gemeinsame Regale und unter derselben Grenze für Anfragen an
   den Anbieter. Bei einem Kanal fragt Server YouTube auch, was es nach dessen neuestem
   Short abspielt. Beim Scrollen wartet niemand auf den Anbieter.
4. **Server hat das letzte Wort.** Gesehenes, Blockiertes, Ausgeblendetes und
   Unerlaubtes wird nach Signals entfernt, und die eigene Auswahl von Server füllt auf,
   was fehlt.
5. **Manche Shorts werden angesehen.** Ein Titel sagt oft wenig: Signals nennt einige
   Shorts in `pictures`, und Server schickt ihm von jedem drei kleine Bilder, einmal für
   alle. Signals behält Zahlen darüber, wie sie aussehen, nie die Bilder.
   `RECOMMENDER_PICTURES=0` schaltet das ab.

Eine Anfrage sieht so aus:

```json
{
  "now": 1798365600000,
  "seed": 42,
  "limit": 6,
  "watches": [
    { "key": 101, "title": "Hand cut dovetail", "channel_url": "https://www.youtube.com/channel/UCa",
      "subject": "woodworking", "duration_s": 32, "watched_s": 41, "at": 1798365540000 },
    { "key": 102, "title": "Easy bread", "channel_url": "https://www.youtube.com/channel/UCb",
      "subject": "bread", "duration_s": 25, "watched_s": 1.2, "refused": true, "at": 1798365572000 }
  ],
  "finished": [],
  "recent": [],
  "candidates": [
    { "key": 103, "url": "https://www.youtube.com/shorts/aaaaaaaaaaa", "title": "A Japanese joint",
      "channel_url": "https://www.youtube.com/channel/UCc", "subject": "woodworking",
      "gain": 0.8, "views": 120000, "uploaded": 1798000000000 }
  ],
  "interests": ["joinery"],
  "hidden": [],
  "channels": ["https://www.youtube.com/channel/UCd"],
  "memory": ""
}
```

Und ihre Antwort. `kind` ist `taste`, `subject`, `channel`, `followed` oder `discovery`:

```json
{
  "videos": [
    { "url": "https://www.youtube.com/shorts/aaaaaaaaaaa",
      "reason": { "kind": "subject", "about": "woodworking" } }
  ],
  "subjects": ["woodworking", "joinery", "dovetail", "hand"],
  "channels": ["https://www.youtube.com/channel/UCa", "https://www.youtube.com/channel/UCd"],
  "pictures": ["https://www.youtube.com/shorts/aaaaaaaaaaa"]
}
```

Etwa alle zwanzig angesehenen Shorts enthält die Antwort auch ein neues `memory`, das das alte
ersetzt.

Fehlt Signals, ist es ausgeschaltet, zu spät oder fehlerhaft, wählt Server die Seite
selbst. Nach drei Fehlern in Folge lässt er Signals eine Minute in Ruhe und versucht es
dann mit einer einzigen Anfrage. Eine Version von Signals ohne diese Route bleibt zehn
Minuten in Ruhe. Server hält währenddessen sein eigenes Bild vom Geschmack der Person
aktuell, damit seine Auswahl ab der ersten Seite gut ist.

Die angesehenen Shorts und dieses Gedächtnis werden nur für Personen behalten, die Signals nutzen und es ihre
Shorts lesen lassen. Sie verschwinden, wenn die Person das aus Shorts Gelernte löscht oder
Signals ausschaltet.

## Eine Startseite ohne Musik {#music}

Eine Person kann Musik in ihren Kontoeinstellungen von ihrer Startseite fernhalten.
Server entscheidet, was Musik ist; Signals lässt sie aus der Seite heraus und füllt den
Platz mit dem Rest.

1. **Server sagt, was Musik ist.** Ein Titel, der wie Musik geschrieben ist (offizielles
   Video, Lyrics, Mix, Live-Auftritt), ist Musik. Sonst entscheidet die Kategorie, die
   YouTube nannte, als jemand auf der Instanz das Video öffnete, dann das, was YouTube
   über die anderen Videos des Kanals sagte, dann das Künstlerabzeichen des Kanals.
   Reaktionen, Unterricht und Dokumentationen über Musik sind keine Musik.
2. **Die Momentaufnahme trägt die Wahl.** `overrides.hide_music` ist `true`, und jedes
   angesehene Video des Verlaufs trägt `music: true`, wenn es Musik ist. Der
   Signals-Algorithmus geht dann von den anderen Interessen der Person aus: keine Videos
   neben einem angesehenen Lied, keine Suche zu einem Thema aus Musik, kein Katalog
   eines Kanals, der wegen seiner Musik angesehen wurde.
3. **Kandidaten sind markiert.** Jeder Kandidat, der Musik ist, trägt `music: true`. Der
   Algorithmus lässt sie aus, bevor er die Reihen füllt, mit `music` als Grund in der
   Spur: Die Seite ist so lang wie ohne die Einstellung.
4. **Das Fortsetzen bleibt unberührt.** Die Reihen, die fortsetzen oder erneut
   abspielen, was die Person angesehen hat, behalten ihre Musik.
5. **Server hat das letzte Wort.** Er entfernt aus der Antwort jede Musik, die außerhalb
   dieser beiden Reihen geblieben ist: Eine Version von Signals, die die Einstellung
   nicht kennt, kann sie nicht zeigen.

Ausblenden ist nicht Blockieren: Musik lässt sich weiterhin abspielen und bleibt in der
Suche, im Abo-Feed, im Verlauf, in Playlists und in den Videos neben dem gerade
angesehenen. Ohne Signals lässt die eingebaute Startseite dieselben Videos aus.

Die Wahl in einer Momentaufnahme, ein angesehenes Video in einem Verlauf und ein
Kandidat:

```json
{ "overrides": { "hide_music": true } }
```

```json
{ "id": "history:42", "video_url": "https://www.youtube.com/watch?v=aaaaaaaaaaa",
  "channel_url": "https://www.youtube.com/channel/UCa",
  "title": "A band - A song (Official Video)", "watched_at": 1798365540000, "music": true }
```

```json
{ "url": "https://www.youtube.com/watch?v=bbbbbbbbbbb",
  "title": "A band - Another song (Lyrics)", "music": true }
```

Die drei Felder sind optional: Ein älterer Server sendet keines davon, und Signals
ändert dann nichts.

## Routen des Dienstes {#routes}

Jede Route außer `/health` verlangt den Header `X-Internal-Token`, das mit Server
geteilte Geheimnis.

| Route | Zweck |
| --- | --- |
| `GET /health` | Erreichbarkeit und Version |
| `GET /version` | Version, Revision und Build-Zeit, wie jeder TypeType-Dienst sie angibt |
| `GET /v1/algorithms` | Die Algorithmen, ihre Texte, die Daten, die jeder liest, und jede Einstellung mit Grenzen und Standardwert. Die Oberfläche wird aus dieser Antwort aufgebaut: Ein neuer Algorithmus braucht keine Änderung am Frontend. |
| `POST /v1/history` | Ein Verlauf und Likes unter einem von Server gewählten Schlüssel, in einem Aufruf oder in Teilen |
| `POST /v1/catalogue` | Was die auf der Instanz geöffneten Videos über sich selbst sagen (Titel, Kanal, Kategorie, Schlagwörter, Anfang der Beschreibung), in Stapeln, ohne Verbindung zu der Person, die sie geöffnet hat |
| `POST /v1/plan` | Momentaufnahme hinein, abzurufende Quellen heraus |
| `POST /v1/rank` | Kandidaten hinein, Reihen mit Gründen heraus, und die Spur, wenn sie verlangt wird |
| `POST /v1/shorts/next` | Zuletzt angesehene Shorts und Kandidaten hinein, die nächsten Shorts mit Gründen und das, was zu holen ist, heraus |
| `POST /v1/shorts/pictures` | Drei kleine Bilder der genannten Shorts hinein, nichts heraus |
| `POST /v1/profile` | Was der Algorithmus aus einer Momentaufnahme ableitet: Interessen, Kanäle, kürzlich Angesehenes |
| `POST /v1/topics` | Für eine Liste von Titeln das Interesse, zu dem jeder gehört |

Ein Plan oder Verlauf, den der Dienst nicht mehr hält, wird mit `409` beantwortet;
Server sendet ihn dann erneut. Die genauen Formen sind die Modelle in [`recommender/contract.py`](https://github.com/TypeType-Video/TypeType-Signals/blob/dev/recommender/contract.py) und in den
Dateien `contract_*.py` daneben.

## Regeln, denen jeder Algorithmus folgt {#principles}

1. **Er sagt, was er liest.** Ein Algorithmus führt die Datenkategorien auf, die er
   verwendet, und die Engine entfernt die übrigen aus der Momentaufnahme, bevor sie
   ihn aufruft. „Liest nie Ihren Verlauf“ ist per Konstruktion wahr.
2. **Jede Einstellung ist offengelegt.** Jedes Gewicht, jede Schwelle, jede Obergrenze
   und jede Abklingzeit wird mit Typ, Grenzen und Standardwert deklariert und dem
   Nutzer gezeigt.
3. **Jede Reihe hat einen Grund.** Eine Reihe trägt die Art des Grundes und den
   Eintrag oder die Ableitung dahinter; jedes Video trägt, was es gebracht hat.
4. **Ableitungen werden gezeigt.** Was abgeleitet wurde (Interessen, Kanäle, kürzlich
   Angesehenes), stammt aus demselben Code, der die Rangfolge bildet, mit der Herkunft
   jeder Ableitung.
5. **Die Entscheidungen des Nutzers haben Vorrang.** Ausgeblendete und angeheftete
   Interessen, ignorierte Kanäle und ausgeschlossene Einträge werden von jedem
   Algorithmus beachtet.
6. **Zufall wird angegeben.** Ein Algorithmus, der zieht, sagt es und nimmt einen
   Startwert: Derselbe Startwert und dieselben Daten ergeben dieselbe Seite.
7. **Ein Codepfad.** Das Profil und die Spur, die ein Nutzer sieht, stammen aus dem
   Lauf, der seine Seite aufgebaut hat. Es gibt keine gesonderte Erklärung.

## Einen Algorithmus schreiben {#write}

Ein Algorithmus ist eine Datei in `recommender/algorithms/`. Er deklariert seinen
Namen und seine Texte, die Daten, die er liest, und seine Einstellungen und setzt zwei
Schritte um: die Quellen planen, dann die Kandidaten in Reihen ordnen. Registrieren
Sie ihn in `recommender/registry.py`.

Beginnen Sie mit [`subscriptions.py`](https://github.com/TypeType-Video/TypeType-Signals/blob/dev/recommender/algorithms/subscriptions.py), dem kleinsten, und lesen Sie zuerst [`CONTRIBUTING.md`](https://github.com/TypeType-Video/TypeType-Signals/blob/dev/CONTRIBUTING.md): Dort steht, wie
der Code geschrieben ist und wie Sie beweisen, dass eine Änderung keine Seite
verändert hat.

```sh
docker compose up -d --build
uv run pytest
```

Der erste Befehl startet den Dienst auf Port `8190` mit eigener Datenbank und eigenem
Cache. Die Tests verwenden einen Ersatz für das Sprachmodell, der Wörter hasht; sie
brauchen also keinen Download.

## Wie Signals einen Verlauf liest {#signals}

Die Signals-Familie (Signals, channels, videos, mix) teilt sich eine Lesart des
Verlaufs:

- **Kanäle.** Ein Kanal zählt nach den verschiedenen Videos, die von ihm gesehen
  wurden, und verliert alle 30 Tage die Hälfte seines Gewichts. Gesehene Minuten
  zählen nicht.
- **Interessen.** Titel von Videos, die zu Ende gesehen wurden, werden mit einem
  mehrsprachigen Satzmodell nach ihrer Bedeutung verglichen und gruppiert, wenn sie im
  Durchschnitt nah genug beieinanderliegen. Eine Gruppe ist nach den Wörtern benannt,
  die ihre Titel gemeinsam haben. Titel, die nichts über ein Thema sagen, bleiben
  außen vor.
- **Kürzlich Angesehenes.** Ein gerade gesehenes Video lenkt die Seite sofort; seine
  Wirkung halbiert sich mit der Zeit und endet nach einigen Stunden.

Shorts werden separat erfasst und beeinflussen normale Videoempfehlungen standardmäßig nicht.
In der Signals-Familie ist **Let Shorts shape the home page** standardmäßig ausgeschaltet; wenn Sie es aktivieren, können Shorts auch normale Videos im Feed beeinflussen.

Das Modell läuft lokal im Dienst, auf der CPU. Es wird einmal beim ersten Start
heruntergeladen, und danach wird nichts an Dritte gesendet.

## Versionen {#versions}

Signals folgt der [semantischen Versionierung](https://semver.org). Ein Patch ändert
keine Seite, eine Minor-Version kann ändern, was Seiten zeigen, oder Einstellungen
hinzufügen, eine Major-Version ändert den Vertrag mit Server. Solange die Nummer mit 0
beginnt, kann sich noch alles ändern. Die Version, die auf einer Instanz läuft, steht
auf deren Seite Über.

Der Dienst steht unter der GNU Affero General Public License, Version 3.

## Quellen {#source-references}

- [Signals-Repository](https://github.com/TypeType-Video/TypeType-Signals)
- [Modelle des Vertrags](https://github.com/TypeType-Video/TypeType-Signals/blob/dev/recommender/contract.py)
- [Integration des Dienstes in Server](https://github.com/TypeType-Video/TypeType-Server/blob/dev/internal/recommender/client.go)
