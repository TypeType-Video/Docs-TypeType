# Plugins

Ein Plugin erweitert TypeType, ohne dessen Code zu ändern. Es gibt zwei Arten.

| Art | Läuft auf | Beispiel | Installiert von |
| --- | --- | --- | --- |
| Server-Plugin | Dem Server, in einer WebAssembly-Sandbox | [PeerTube](https://github.com/TypeType-Video/TypeType-Plugin-PeerTube) | Dem Admin der Instanz, in der Konsole |
| Client-Integration | Einer anderen Anwendung | [Kodi-Add-on](https://github.com/TypeType-Video/TypeType-Kodi) | Jedem Zuschauer, in dieser Anwendung |

Ein Server-Plugin fügt einen **Dienst** hinzu: Seine Suche, Videos, Kanäle, Kommentare und Trends erscheinen auf einen
Schlag in Web-, TV-, Android- und Kodi-App, ohne App-Update. Ein Server-Plugin kann auch **an Konten gebunden** sein: Jede Person schaltet es für sich ein, und es
handelt für sie auf einer anderen Seite mit dem, was sie abspielt
([Kontogebundene Plugins](/de/developers/plugins/account-plugins)). Eine Client-Integration ist eine eigene App, die wie die
offiziellen Apps mit der TypeType-API spricht.

## Mit Ihrem KI-Agenten beginnen {#ai-agent}

Wählen Sie im Plugin-Katalog Ihrer Instanz Ihren Agenten, um einen Befehl zu erhalten, der aus der Vorlage ein
Plugin-Projekt erstellt, mit den Anweisungen, die Ihr Agent liest. Sie können ihn auch selbst ausführen:

```sh
curl -fsSL https://raw.githubusercontent.com/TypeType-Video/TypeType-Plugin-Template/main/install.sh | sh -s -- claude
```

Ersetzen Sie `claude` durch `codex`, `opencode`, `gemini`, `cursor` oder `copilot` für einen anderen Agenten.

## Offiziell und Community {#tiers}

Der Index [TypeType-Plugins](https://github.com/TypeType-Video/TypeType-Plugins) listet beide:

- **Offizielle** Plugins werden in Repositories von TypeType-Video gepflegt. Die offizielle Quelle ist standardmäßig an.
- **Community**-Plugins stammen von anderen Autoren. Ihre Quelle bleibt aus, bis ein Admin sie einschaltet und eine
  Warnung bestätigt. Jedes muss öffentlich sein, unter einer freien Lizenz stehen und von seiner eigenen CI gebaut werden,
  mit einer Build-Attestierung, die die `.wasm` an ihren Quell-Commit bindet; niemand prüft ihren Code.

## Sicherheitsmodell {#security}

Ein Server-Plugin kann weder dem Server noch seinen Nutzern schaden, selbst wenn sein Autor es will:

- **Sandbox.** Es läuft in WebAssembly ([Extism](https://extism.org/)). WASI ist für Sprachen da, die es brauchen, ohne
  Ordner und ohne Socket: kein Dateisystem, kein eigenes Netzwerk. Jeder Aufruf hat ein Zeitlimit, ein Speicherlimit und
  ein Anfragebudget.
- **Netzwerk.** Sein einziger Weg nach außen ist `tt_http_fetch` des Hosts, beschränkt auf die Hosts, die sein Manifest
  angibt und der Admin freigegeben hat. Ein kontogebundenes Plugin kann zusätzlich einen WebSocket zu
  den Hosts offen halten, die es dafür angibt. Private und lokale Adressen werden abgelehnt, auch nach Weiterleitungen,
  außer der Adresse eines Dienstes, die der Admin für dieses Plugin eingetragen und freigegeben hat.
  Das Gerät des Zuschauers kontaktiert die Seite nie: Bilder und Videos laufen über signierte Links der Instanz.
- **Daten.** Es sieht nie Konten, Verlauf, Cookies oder Tokens. Es bekommt die Anfrage (eine Suche, einen Link, eine
  Seite) und die Einstellungen, die der Admin ihm gegeben hat, und speichert kleine Werte in seinem eigenen Speicher.
  Ein kontogebundenes Plugin bekommt zusätzlich für jede Person, die es eingeschaltet hat, was sie erlaubt hat
  (was sie abspielt und, falls verlangt, ihren Verlauf) und die Felder, die sie ausgefüllt hat, unter einer
  undurchsichtigen Kennung.
- **Freigabe.** Installieren, Aktualisieren oder Ändern der Einstellungen fragt den Admin erneut, sobald die Liste der
  Hosts oder Berechtigungen wächst.
- **Ausfälle.** Ein Plugin, das ständig scheitert, wird pausiert und dann unter Quarantäne gestellt; ein Update, bei dem
  die meisten Aufrufe scheitern, wird von selbst zurückgerollt. Seine Fehler nennen das Plugin, nie TypeType.

## In diesem Bereich {#pages}

1. [Ein Server-Plugin schreiben](/de/developers/plugins/server-plugin): PeerTube von Anfang bis Ende.
2. [Kontogebundene Plugins](/de/developers/plugins/account-plugins): für jede Person handeln, die es einschaltet.
3. [Eine Client-Integration schreiben](/de/developers/plugins/client-integration): das Kodi-Add-on.
4. [Protokollreferenz](/de/developers/plugins/protocol), aus dem Servercode erzeugt.
5. [Fehler](/de/developers/plugins/errors): die Codes und was jeder sieht.
6. [Testen](/de/developers/plugins/testing) mit dem Werkzeug `typetype-plugin`.
7. [Veröffentlichen](/de/developers/plugins/publishing): Release, Attestierung und Index.
8. [Mit einem KI-Agenten](/de/developers/plugins/ai-agents): die Vorlage und ihr Skill.

Admins: [Plugins](/de/self-hosting/plugins) erklärt, wie man sie installiert und betreibt.
