# Zum Go-Server wechseln

Diese Seite bringt eine Instanz, die noch mit dem Kotlin-Server läuft, auf den [Go-Server](./go-server). Konten,
Bibliotheken, Wiedergabelisten, Verlauf und Einstellungen bleiben, wie sie sind, und alle Apps funktionieren ohne
Änderung weiter.

::: warning Der Kotlin-Server ist archiviert
1.22.0 ist seine letzte Version. Er bekommt keine Updates mehr, auch keine Sicherheitskorrekturen. Der Go-Server heißt
jetzt einfach [TypeType-Server](https://github.com/TypeType-Video/TypeType-Server), der alte
[TypeType-Server-Kotlin](https://github.com/TypeType-Video/TypeType-Server-Kotlin).
:::

<div class="tt-diagram" tabindex="0">
<!--@include: @/diagrams/de/05-migrate-to-go.svg-->
</div>

## Welcher Fall passt {#pick}

Lesen Sie zuerst [Bevor Sie beginnen](#before) und folgen Sie dann nur dem Teil, der zu Ihrer Installation passt:

| So betreiben Sie TypeType | Folgen Sie |
| --- | --- |
| Sie haben das Installationsskript verwendet | [Mit dem Installer](#switch) |
| Sie haben das TypeType-Repository geklont und rufen `docker compose` selbst auf | [Offizielle Dateien, von Hand](#official-files) |
| Sie haben eine eigene Compose-Datei geschrieben oder nutzen Portainer, Dockge, Kubernetes... | [Ihre eigene Compose-Datei](#own-compose) |
| Sie bauen den Server aus dem Quellcode | [Aus dem Quellcode](#from-source) |

## Bevor Sie beginnen {#before}

### Prüfen, was läuft {#check}

```sh
docker compose ps --format '{{.Service}} {{.Image}}'
```

| Image des Servers | Bedeutung |
| --- | --- |
| `ghcr.io/typetype-video/typetype-server` | Der Kotlin-Server: Folgen Sie dieser Seite |
| `ghcr.io/typetype-video/typetype-server-go` | Bereits der Go-Server: nichts zu tun |

Die Namen der Images haben sich mit der Umbenennung der Repositorys nicht geändert: Der Go-Server behält `-go` am Ende.

Sie können von jeder älteren Version kommen, ein schrittweises Update ist nicht nötig. Die Go-Images gibt es ab 1.21.0.
Wenn Sie mit `TYPETYPE_VERSION` eine Version festlegen, wählen Sie 1.21.0 oder neuer. Verwenden Sie dieselbe Version für
die Images von Web, Token und Downloader.

### Sichern {#backup}

Führen Sie dies im Ordner Ihres Stacks aus. Es sichert die Datenbank und Ihre Konfiguration:

```sh
mkdir -p backup-before-go
docker compose exec -T postgres pg_dump -U typetype typetype > backup-before-go/typetype.sql
cp .env docker-compose*.yml backup-before-go/
ls -lh backup-before-go
```

Mit einer eigenen Datei ersetzen Sie `postgres` durch den Namen Ihres Datenbankdienstes und die beiden `typetype` durch
Benutzer und Namen Ihrer Datenbank. Prüfen Sie, dass `typetype.sql` nicht leer ist, bevor Sie weitermachen.

::: danger Behalten Sie Ihre Volumes
Führen Sie nie `docker compose down -v` aus: `-v` löscht die Datenbank. Bleiben Sie auch im selben Ordner, denn Compose
benennt die Volumes nach ihm.
:::

### Was Sie nicht anfassen müssen {#unchanged}

- Die Datenbank, den Cache, Garage, Token, Downloader und die Web-App.
- `DATABASE_URL`, auch wenn sie mit `jdbc:` beginnt. Der Go-Server liest sie so, wie sie ist.
- `ALLOWED_ORIGINS`, die Anmeldung (OIDC), Ihre Domain und Ihren Reverse Proxy. Der Server lauscht weiterhin auf Port
  8080.

## Mit dem Installer {#switch}

```sh
curl -fsSL https://raw.githubusercontent.com/TypeType-Video/TypeType/main/scripts/install-stack.sh | bash -s -- --server go
```

Liegt Ihr Stack nicht in `~/typetype-stack`, fügen Sie `--dir /pfad/zu/ihrem/stack` hinzu. Der Installer ergänzt
`docker-compose.go.yml` in Ihren Compose-Dateien, erstellt fehlende Secrets und startet den Server neu. Bei späteren
Updates behält er diese Wahl. Weiter mit [Prüfen, ob alles läuft](#verify).

## Offizielle Dateien, von Hand {#official-files}

Für einen Stack aus den Dateien des TypeType-Repositorys, ohne den Installer.

### 1. Aktuelle Dateien holen {#official-update}

```sh
git pull
```

`.env` und `docker-compose.override.yml` bleiben unberührt. Wenn git ablehnt, weil Sie `docker-compose.yml` geändert
haben, verschieben Sie Ihre Änderungen nach `docker-compose.override.yml`, führen `git checkout docker-compose.yml` aus
und holen erneut.

Wenn Sie die Dateien ohne git heruntergeladen haben, ersetzen Sie alle `docker-compose*.yml` außer Ihrem Override sowie
den ganzen Ordner `scripts` durch die Dateien des [Branches main](https://github.com/TypeType-Video/TypeType).

### 2. Die Go-Datei zum Stack hinzufügen {#official-env}

Der Go-Server ist eine weitere Compose-Datei, `docker-compose.go.yml`. Fügen Sie diese Zeilen in `.env` ein, damit jeder
`docker compose`-Befehl sie ohne `-f` verwendet:

```dotenv
COMPOSE_FILE=docker-compose.yml:docker-compose.go.yml
TYPETYPE_SERVER=go
```

Nennen Sie alle Dateien, die Sie verwenden, mit Ihrem Override am Ende:

```dotenv
COMPOSE_FILE=docker-compose.yml:docker-compose.recommender.yml:docker-compose.twitch.yml:docker-compose.go.yml:docker-compose.override.yml
```

Steht in `.env` ein `TYPETYPE_VERSION`, setzen Sie die gewünschte Version oder lassen Sie den Wert leer, um der neuesten
Version zu folgen. Sehen Sie dann nach, was Compose starten wird:

```sh
docker compose config --images
```

Die Liste muss `typetype-server-go` enthalten und kein `typetype-server` ohne `-go`.

### 3. Fehlende Secrets erstellen {#official-secrets}

```sh
./scripts/run-stack-init.sh
```

Ab 1.23.0 erstellt es den Schlüssel, der die Daten der [Konto-Plugins](./plugins#accounts) schützt. Ein vorhandenes
Secret ersetzt es nie. Mit einem optionalen Teil oder einem Override nennen Sie dessen Datei, damit das Skript denselben
Stack verwendet:

```sh
COMPOSE_RECOMMENDER_FILE=docker-compose.recommender.yml \
COMPOSE_TWITCH_FILE=docker-compose.twitch.yml \
COMPOSE_CUSTOM_FILE=docker-compose.override.yml \
  ./scripts/run-stack-init.sh
```

Behalten Sie nur die Zeilen für Dateien, die Sie haben.

### 4. Starten {#official-start}

```sh
docker compose pull
docker compose up -d --wait --wait-timeout 180
```

Weiter mit [Prüfen, ob alles läuft](#verify).

## Ihre eigene Compose-Datei {#own-compose}

Für eine Datei, die Sie selbst geschrieben oder kopiert haben, egal welches Werkzeug sie startet. Nur der Dienst des
Servers ändert sich.

### 1. Image und Healthcheck ändern {#own-image}

```yaml
services:
  typetype-server:
    image: ghcr.io/typetype-video/typetype-server:1.22.0 # [!code --]
    image: ghcr.io/typetype-video/typetype-server-go:1.22.0 # [!code ++]
    healthcheck:
      test: ["CMD-SHELL", "wget -q -O /dev/null http://127.0.0.1:8080/health"] # [!code --]
      test: ["CMD", "/ko-app/typetype-server", "health"] # [!code ++]
```

::: warning Ändern Sie beides
Das Go-Image enthält ein einziges Programm und sonst nichts: keine Shell, kein `wget`, kein `curl`. Mit dem alten
Healthcheck läuft der Server einwandfrei, aber Docker markiert ihn als `unhealthy` und startet die Web-App, die auf ihn
wartet, nie. Das ist der häufigste Fehler.
:::

### 2. Entfernen, was für Java war {#own-java}

Löschen Sie Folgendes aus dem Dienst des Servers, falls vorhanden:

- `JAVA_TOOL_OPTIONS`, `JAVA_OPTS`, `-Xmx` und andere Java-Optionen.
- Ein `command` oder `entrypoint`, das `java` startet.
- `user: typetype`: Diesen Benutzer gibt es im Go-Image nicht.
- Einen Ordner, der für Logdateien eingebunden ist. Der Server schreibt seine Logs in die Ausgabe des Containers.

Ein für Java gesetztes Speicherlimit können Sie senken. Behalten Sie für eine kleine Instanz mindestens 512 MB.

### 3. Secrets lesbar halten {#own-secrets}

Behalten Sie dieselben Werte für `YOUTUBE_SESSION_ENCRYPTION_KEY`, `BILIBILI_SESSION_ENCRYPTION_KEY`,
`TWITCH_TOKEN_ENCRYPTION_KEY` und `JWT_SECRET`, falls Sie sie gesetzt haben. Mit einem anderen Schlüssel müssen YouTube-,
BiliBili- oder Twitch-Konten neu verbunden werden.

Wenn Sie ein Secret als Datei angeben (`..._FILE`), muss der Server sie lesen können. Das Go-Image läuft als Benutzer
`65532`, nicht als der Benutzer des Kotlin-Images. Machen Sie die Datei lesbar (`chmod 0444`) oder setzen Sie `user:` auf
ihren Besitzer:

```yaml
    user: "1000:1000"
```

Ein Secret, das der Server nicht lesen kann, gilt als nicht vorhanden: Der Server startet, aber die Funktion, die es
braucht, bleibt aus.

Fügen Sie ab 1.23.0 einen Schlüssel für [Konto-Plugins](./plugins#accounts) hinzu und behalten Sie ihn dauerhaft:

```sh
openssl rand -base64 48 | tr -d '\n'
```

```yaml
    environment:
      PLUGIN_SECRET_ENCRYPTION_KEY: "der eben erzeugte Wert"
```

Ohne ihn funktioniert alles andere, nur die Konto-Plugins bleiben aus.

### 4. Starten {#own-start}

```sh
docker compose pull
docker compose up -d
```

- **Portainer, Dockge und ähnliche Werkzeuge**: Nehmen Sie dieselben Änderungen im Editor des Stacks vor und
  aktualisieren Sie ihn dann. Bearbeiten Sie den bestehenden Stack und legen Sie keinen neuen an: Ein neuer Stack startet
  mit einer leeren Datenbank.
- **Watchtower, Renovate und andere Updater**: Sie folgen einem Tag, nie einem neuen Image-Namen. Den Namen müssen Sie
  selbst ändern.
- **Kubernetes**: Ersetzen Sie die Probes mit Befehl durch ein `httpGet` auf den Pfad `/health`, Port `8080`.

### Der vollständige Dienst {#own-example}

Ein vollständiger Dienst für den Go-Server, zum Vergleich mit Ihrem:

```yaml
services:
  typetype-server:
    image: ghcr.io/typetype-video/typetype-server-go:latest
    environment:
      DATABASE_URL: jdbc:postgresql://postgres:5432/typetype
      DATABASE_USER: typetype
      DATABASE_PASSWORD: ihr-datenbank-passwort
      DRAGONFLY_URL: redis://dragonfly:6379
      ALLOWED_ORIGINS: https://watch.example.com
      SUBTITLE_SERVICE_URL: http://typetype-token:8081
      DOWNLOADER_SERVICE_URL: http://typetype-downloader:18093
      YOUTUBE_SESSION_ENCRYPTION_KEY: ihr-bisheriger-schluessel
      PLUGIN_SECRET_ENCRYPTION_KEY: der-wert-aus-schritt-3
    depends_on:
      postgres:
        condition: service_healthy
    healthcheck:
      test: ["CMD", "/ko-app/typetype-server", "health"]
      interval: 5s
      timeout: 3s
      retries: 12
    restart: unless-stopped
```

## Aus dem Quellcode {#from-source}

Das Repository namens `TypeType-Server` enthält jetzt den Go-Server, daher funktioniert `git pull` in einem alten Klon
nicht. Klonen Sie neu:

```sh
git clone https://github.com/TypeType-Video/TypeType-Server.git typetype-server-go
cd typetype-server-go
docker build -t my-typetype-server .
```

In einem mit diesem `Dockerfile` gebauten Image liegt das Programm unter `/typetype-server`, der Healthcheck lautet also
`["CMD", "/typetype-server", "health"]`. Zum Bauen ohne Docker siehe [Server](/de/developers/server#build).

Der alte Code bleibt einsehbar unter
[TypeType-Server-Kotlin](https://github.com/TypeType-Video/TypeType-Server-Kotlin).

## Prüfen, ob alles läuft {#verify}

```sh
docker compose ps
docker compose logs --tail 20 typetype-server
```

1. Der Server ist `healthy`, und sein Image ist `typetype-server-go`.
2. In den Logs steht eine Zeile mit `msg=ready`.
3. Die Web-App öffnet sich, und Sie sind noch angemeldet.
4. Ein Video läuft, und Verlauf, Abonnements und Wiedergabelisten sind da.
5. Die Admin-Konsole zeigt dieselben Benutzer und Einstellungen.

Wenn alles stimmt, können Sie das alte Image löschen und etwa 315 MB freigeben. Verwenden Sie die Version, die Sie
hatten:

```sh
docker image rm ghcr.io/typetype-video/typetype-server:1.22.0
```

## Wenn etwas nicht klappt {#problems}

| Was Sie sehen | Warum | Was tun |
| --- | --- | --- |
| Der Server ist `unhealthy`, und die Web-App startet nicht | Der alte Healthcheck sucht eine Shell: `exec: "/bin/sh": no such file or directory` | Den [neuen Healthcheck](#own-image) verwenden |
| `manifest unknown` beim Herunterladen | Kein Go-Image vor 1.21.0, kein Kotlin-Image nach 1.22.0 | `TYPETYPE_VERSION` auf eine vorhandene [Version](https://github.com/TypeType-Video/TypeType/releases) setzen |
| Es läuft weiterhin der Kotlin-Server | `docker-compose.go.yml` fehlt im Befehl | [`COMPOSE_FILE`](#official-env) in `.env` setzen |
| TypeType will das erste Konto anlegen | Compose hat ein neues, leeres Volume erstellt: anderer Ordner oder anderer Projektname | Stoppen, in den Ordner des alten Stacks wechseln und von dort starten |
| `unable to find user typetype` | `user:` stammt vom Kotlin-Image | [Entfernen](#own-java) |
| `ALLOWED_ORIGINS environment variable must be set` | Der Server hat keine Umgebung bekommen | `environment` des Dienstes prüfen |
| `server stopped` mit `failed to connect` | Der Server erreicht die Datenbank nicht | `DATABASE_URL`, Benutzer, Passwort und Netzwerk prüfen |
| YouTube-Konten sind getrennt, oder Konto-Plugins sind aus | Ein Schlüssel hat sich geändert, oder seine Datei ist nicht lesbar | Siehe [Secrets lesbar halten](#own-secrets) |
| `docker exec ... sh` schlägt fehl | Das Go-Image hat keine Shell | Lesen Sie stattdessen die Logs: `docker compose logs typetype-server` |

Immer noch fest? [Melden Sie es](./reporting-issues) mit den Logs, ohne Ihre Secrets.

## Was sich ändert {#changes}

| | Kotlin-Server | Go-Server |
| --- | --- | --- |
| Image | `typetype-server`, etwa 315 MB | `typetype-server-go`, 30 bis 45 MB |
| Speicher im Leerlauf | Etwa 330 MB | Etwa 40 MB, im Betrieb etwa 200 MB |
| Healthcheck | `wget` in einer Shell | `/ko-app/typetype-server health` |
| Benutzer im Container | `typetype` | `65532` oder der mit `user:` gesetzte |

- Beim ersten Start fügt der Go-Server die Tabellen hinzu, die er braucht, etwa `go_schema_state` und die der Plugins.
  Ihre vorhandenen Daten bleiben, wo sie sind.
- Diese Einstellungen gehörten zum Kotlin-Server und bewirken nichts mehr. Sie können sie löschen:
  `YOUTUBE_OPENS_PER_MINUTE`, `YOUTUBE_SESSION_RENEWAL`, `YOUTUBE_LIVE_PROBE`, `YOUTUBE_REQUEST_LOG`,
  `STREAM_PREVIEWS`, `SABR_INITIALIZATION_RANGE`, `EXTRACTOR_SIMULTANEOUS_REQUESTS_PER_HOST` und
  `EXTRACTOR_HTTP_VERSION`.

## Im Notfall zurück {#go-back}

Der Kotlin-Server kann die Datenbank auch nach dem Go-Server noch lesen, Sie brauchen die Sicherung dafür also nicht.
Nutzen Sie ihn nur, bis ein Fix da ist: Er bleibt bei 1.22.0 und bekommt keine Sicherheitsupdates.

- **Mit dem Installer**: Führen Sie ihn erneut aus, mit `--server kotlin` statt `--server go`.
- **Offizielle Dateien**: Entfernen Sie `docker-compose.go.yml` aus `COMPOSE_FILE` in `.env`, setzen Sie
  `TYPETYPE_SERVER=kotlin` und `TYPETYPE_SERVER_IMAGE=ghcr.io/typetype-video/typetype-server:1.22.0` und führen Sie
  `docker compose up -d` aus.
- **Ihre eigene Datei**: Setzen Sie das alte Image, `ghcr.io/typetype-video/typetype-server:1.22.0`, und den alten
  Healthcheck wieder ein.

[Sagen Sie mir](./reporting-issues) danach, was nicht geklappt hat, damit ich es beheben kann.
