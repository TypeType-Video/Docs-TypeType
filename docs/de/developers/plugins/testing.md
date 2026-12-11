# Testen

Ein Plugin wird auf drei Ebenen getestet: mit seinen eigenen Unit-Tests, in der Engine des Servers mit dem Werkzeug
`typetype-plugin` und auf einem echten Server.

## Unit-Tests {#unit}

Halten Sie die Logik der Seite hinter einer kleinen Schnittstelle, wie es die Vorlage und das PeerTube-Plugin tun, und
testen Sie sie auf dem Rechner mit vorbereiteten Antworten:

```sh
cargo test
```

Diese Tests laufen in Millisekunden und brauchen kein Netzwerk.

## Das Werkzeug typetype-plugin {#tool}

`typetype-plugin` lädt eine `.wasm` in dieselbe Engine wie der Server, mit denselben Limits, derselben Sandbox und
denselben Netzwerkregeln. Bauen Sie es aus dem Quellcode des Servers:

```sh
git clone --depth 1 --branch dev https://github.com/TypeType-Video/TypeType-Server-Go server
(cd server && go build -o ../typetype-plugin ./cmd/typetype-plugin)
```

| Befehl | Was er tut |
| --- | --- |
| `typetype-plugin validate plugin.wasm` | Lädt das Plugin und prüft Manifest und Limits |
| `typetype-plugin test plugin.wasm` | Führt die Manifest-Tests gegen die echte Seite aus |
| `typetype-plugin run plugin.wasm <funktion> <argumente>` | Ruft eine Funktion auf und gibt ihre Antwort aus |
| `typetype-plugin protocol` | Gibt die [Protokollreferenz](/de/developers/plugins/protocol) aus |

`run` nimmt `search <query> [page]`, `video <url>`, `channel <url> [page]`, `comments <url> [page]`,
`trending [page]`, `resolve <url>` oder `playback <playing|paused|stopped> [video url] [title]`. Diese Optionen
gelten für `validate`, `test` und `run`:

- `-settings settings.json` übergibt die Einstellungen, die ein Admin setzen würde, etwa
  `{"instances": ["framatube.org"]}`.
- `-account account.json` übergibt die Felder, die eine Person ausfüllen würde, `{"settings": {...}, "secrets": {...}}`,
  an ein [kontogebundenes Plugin](/de/developers/plugins/account-plugins#test).
- `-v` gibt die Protokolle des Plugins aus, außer denen von Aufrufen für ein Konto.

`session` lässt ein kontogebundenes Plugin eine Weile für eine Person laufen (`-wait`, standardmäßig 30 s), damit
seine Sockets und Timer arbeiten können.

```sh
./typetype-plugin run -settings settings.json plugin.wasm resolve https://framatube.org/w/abc
```

```text
resolve took 3ms
{
  "kind": "video"
}
```

Das Werkzeug zeigt, wie lange das Laden und jeder Aufruf gedauert haben; der Server bricht einen Aufruf nach
10 Sekunden ab.

## Auf einem Server {#server}

Starten Sie einen eigenen Server (siehe [Server](/de/developers/server#build)) und schicken Sie den Build mit
`POST /admin/plugins/upload`, wie [Ein Server-Plugin schreiben](/de/developers/plugins/server-plugin#try) zeigt. Prüfen
Sie es dann in den Apps: Suche, ein Video, ein Kanal, Kommentare, die Trends und ein in die Suche eingefügter Link.
Kappen Sie das Netzwerk der Seite oder fragen Sie nach einem Video, das es nicht gibt, um Ihre
[Fehler](/de/developers/plugins/errors) so zu sehen wie ein Zuschauer.

## In der CI {#ci}

Die CI der Vorlage führt clippy und die Unit-Tests aus, baut die `.wasm` und führt dann `validate` und `test` mit dem
Werkzeug aus, das aus dem Branch `dev` des Servers gebaut wird; eine Protokolländerung fällt so auf, bevor Ihre Nutzer
darauf stoßen.
