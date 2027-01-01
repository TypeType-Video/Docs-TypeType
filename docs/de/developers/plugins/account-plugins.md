# Kontogebundene Plugins

Die meisten Plugins fügen einen Dienst hinzu. Ein kontogebundenes Plugin macht etwas anderes: Jede Person schaltet es
für sich ein, gibt ihm, was es braucht (eine Einstellung, ein Token), und der Server teilt ihm mit, was sie abspielt.
Das Plugin handelt dann für sie bei einem externen Dienst, zum Beispiel um auf einer Statusseite zu zeigen, was sie
schaut.

<div class="tt-diagram" tabindex="0">
<!--@include: @/diagrams/de/06-account-plugins.svg-->
</div>

Die [Vorlage](https://github.com/TypeType-Video/TypeType-Plugin-Template) enthält ein vollständiges Beispiel: Bauen
Sie es mit `--features account`. Diese Seite folgt ihm.

## Was sich für wen ändert {#people}

| Wer | Was er tut |
| --- | --- |
| Admin | Installiert das Plugin, gibt die Hosts frei, die es erreichen darf, und beantwortet jede [Berechtigung](#permissions), die es verlangt. |
| Person | Öffnet **Einstellungen > Plugins**, liest, was das Plugin bekommt und welche Seiten es erreicht, füllt seine Felder aus und schaltet es ein. Stimmt erneut zu, wenn ein Update mehr verlangt. |
| Plugin | Bekommt, was Admin und Person beide erlaubt haben, mit den Feldern, die sie ausgefüllt hat, und sonst nichts. |

Ändert die Person die Felder, schließen sich die Sockets und Timer, die das Plugin für sie offen hatte; schaltet sie
es aus, wird auch gelöscht, was sie ihm gegeben hat. Gastkonten können diese Plugins nicht einschalten.

## Was das Plugin sieht {#data}

Jeder Aufruf enthält ein `account`:

| Feld | Inhalt |
| --- | --- |
| `id` | Ein undurchsichtiger Wert, stabil für diese Person und dieses Plugin. Ein anderes Plugin bekommt einen anderen Wert; das Plugin erfährt nie Name, E-Mail oder Server-Kennung der Person. |
| `settings` | Die Felder vom Typ `string` und `bool`, die die Person ausgefüllt hat, als Zeichenketten (`"true"` für ein bool). |
| `secrets` | Die Felder vom Typ `secret`. |

Ein Geheimnis wird auf dem Server mit `PLUGIN_SECRET_ENCRYPTION_KEY` verschlüsselt, niemandem mehr angezeigt und nur
diesem Plugin für diese Person übergeben. Ohne diesen Schlüssel lehnt der Server das Speichern von Geheimnissen ab
(`plugin_secrets_unavailable`). Das Plugin sieht nie andere Konten, Cookies oder TypeType-Tokens und liest den
Verlauf der Person nur mit der Berechtigung unten.

## Berechtigungen {#permissions}

| Berechtigung | So verlangt sie das Manifest | Was sie gibt |
| --- | --- | --- |
| `playback` | `"capabilities": ["playback"]` | Was die Person abspielt, in Echtzeit |
| `history` | `"history": true` in `account` | Was sie früher angesehen hat, [Seite für Seite](#history) |
| `audio` | `"capabilities": ["audio"]` | Der [Ton dessen, was die Person abspielt](#sound), einige Sekunden im Voraus |
| `local` | `network.local` | Ein Dienst im [Netzwerk des Admins](#local) |

Der Admin beantwortet jede bei der Installation und kann sie später in der Zeile des Plugins zurücknehmen: Sie endet
sofort. Danach stimmt jede Person dem zu, was sie betrifft. Verlangt ein Update mehr, wird erst der Admin gefragt, dann
jede Person; bis sie zustimmt, erfährt das Plugin nichts Neues über sie.

Jede kann abgelehnt werden, also muss der Rest weiter funktionieren: Ohne den Verlauf zeigt das Beispiel weiterhin den
Status.

## Das Manifest {#manifest}

```json
{
  "id": "org.example.status",
  "version": "0.1.0",
  "api": 1,
  "name": "Example status",
  "description": "Shows what you play and what you watched this week on a status page, as an example of a plugin linked to accounts.",
  "license": "MIT-0",
  "capabilities": ["playback"],
  "network": { "fetch": ["status.example.org"] },
  "account": {
    "history": true,
    "settings": [
      { "key": "token", "label": "Status token", "description": "The token your status page gives you.", "type": "secret" },
      { "key": "show_channel", "label": "Show the channel", "type": "bool", "default": true }
    ]
  }
}
```

- `"capabilities": ["playback"]` macht es zu einem kontogebundenen Plugin. Es deklariert keine Dienstfunktion.
- `account.settings` listet höchstens 8 Felder vom Typ `string`, `bool` oder `secret`. Schlüssel bestehen aus
  Kleinbuchstaben, Ziffern und `_`.
- `"history": true` in `account` verlangt den Verlauf. Lassen Sie es weg, wenn das Plugin ihn nicht braucht.
- `network.fetch` listet die Hosts, die es aufruft. Für diese Plugins akzeptiert `tt_http_fetch` auch `PUT`, `PATCH`
  und `DELETE`. `network.sockets` listet die Hosts, zu denen es einen WebSocket offen halten darf.

## Wiedergabe-Ereignisse {#events}

Der Server ruft `playback` mit `{account, event}` auf, wenn die Person startet, pausiert, springt, das Video wechselt
oder stoppt, und einmal pro Minute, solange sich nichts ändert. Aufrufe für eine Person kommen einzeln und in
Reihenfolge an.

| Feld von `event` | Bedeutung |
| --- | --- |
| `session` | Ein undurchsichtiger Wert für eine Wiedergabe auf einem Gerät. Zwei Geräte derselben Person ergeben zwei Sitzungen, jede mit eigenem Stopp |
| `state` | `playing`, `paused` oder `stopped` |
| `videoUrl`, `title`, `channelName`, `channelUrl`, `thumbnailUrl` | Was läuft; fehlt beim Stopp |
| `positionMs`, `durationMs` | Position und Länge; keine Länge bei einem Live |
| `isLive` | Ein Livestream |
| `speed` | Die Wiedergabegeschwindigkeit, wenn die App sie meldet |
| `at` | Wann der Server es empfangen hat, in Millisekunden seit der Epoche |

Die Ereignisse stammen aus dem, was die Web-, Android-, TV- und Kodi-Apps dem Server während der Wiedergabe melden.
Eine App, die 2 Minuten lang nichts meldet, gilt als gestoppt. Das Ergebnis von `playback` wird ignoriert; ein
Fehlerbericht wird nur für den Admin festgehalten.

## Das Beispiel in Rust {#example}

Die Statuszeile, aus dem Ereignis und den Einstellungen der Person:

```rust
pub fn status(acct: &AccountRef, ev: &PlaybackEvent) -> Option<String> {
    if ev.state == STOPPED || ev.title.is_empty() {
        return None;
    }
    let mut line = ev.title.clone();
    if acct.settings.get(SHOW_CHANNEL).is_none_or(|v| v == "true") && !ev.channel_name.is_empty() {
        line = format!("{line} - {}", ev.channel_name);
    }
    if ev.state == PAUSED {
        line.push_str(" (paused)");
    }
    Some(line)
}
```

Die Anfrage, die sie sendet. Das Token steht in einem Header und nirgends sonst:

```rust
pub fn update(acct: &AccountRef, ev: &PlaybackEvent, week: Option<&Week>) -> Result<FetchRequest, Report> {
    let token = acct.secrets.get(TOKEN).filter(|t| !t.is_empty())
        .ok_or_else(|| Report::new(BAD_INPUT, "no token in the account settings"))?;
    Ok(FetchRequest {
        method: "PUT".into(),
        url: format!("https://{HOST}/api/status"),
        headers: BTreeMap::from([
            ("Authorization".into(), format!("Bearer {token}")),
            ("Content-Type".into(), "application/json".into()),
        ]),
        body: serde_json::json!({ "text": status(acct, ev), "week": week }).to_string(),
        ..Default::default()
    })
}
```

Der Export, den der Server aufruft:

```rust
#[plugin_fn]
pub fn playback(Json(req): Json<PlaybackRequest>) -> FnResult<Json<Envelope<Value>>> {
    let week = if req.event.state == STOPPED { None } else { week(&req) };
    let done = update(&req.account, &req.event, week.as_ref()).and_then(|fetch| {
        let Json(resp) = unsafe { tt_http_fetch(Json(fetch)) }
            .map_err(|_| Report::new(UNAVAILABLE, "tt_http_fetch failed"))?;
        outcome(&resp)
    });
    Ok(Json(done.map(|()| serde_json::json!({})).into()))
}
```

`outcome` übersetzt die Antwort: 2xx ist in Ordnung, 401 und 403 ergeben `blocked`, alles andere `unavailable`. Das
Detail nennt den Status, nie die Anfrage, die das Token enthält.

## Verlauf {#history}

`tt_history` liest, was die Person angesehen hat, das Neueste zuerst. Es funktioniert nur, solange das Plugin für diese
Person läuft, und liefert immer nur ihren eigenen Verlauf.

| | |
| --- | --- |
| Eingabe | `{cursor, limit}`: standardmäßig 25 Einträge, höchstens 50. Senden Sie den `nextCursor` der letzten Seite für die nächste |
| Antwort | `{items, nextCursor}`; ohne `nextCursor` ist es das Ende |
| Eintrag | `videoUrl`, `title`, `channelName`, `channelUrl`, `thumbnailUrl`, `durationMs`, `progressMs`, `watchedAt` |
| Grenzen | 30 Seiten pro Minute für eine Person, 600 für das Plugin |

Sonst antwortet es `{"error": {code, detail}}`: `permission_denied` (Admin oder Person hat abgelehnt), `history_off`
(die Person führt keinen Verlauf), `rate_limited`, `bad_request` oder `unavailable`. Ein Video, das die Person löscht,
fehlt auch auf den folgenden Seiten.

Das Beispiel zählt die Videos der letzten 7 Tage und findet den meistgesehenen Kanal. Es hört bei der ersten Seite auf,
die weiter zurückreicht:

```rust
pub fn week(now: i64, mut read: impl FnMut(&HistoryRequest) -> HistoryPage) -> Option<Week> {
    let (mut videos, mut channels) = (0, BTreeMap::<String, usize>::new());
    let mut ask = HistoryRequest { limit: PAGE, ..Default::default() };
    for _ in 0..MAX_PAGES {
        let page = read(&ask);
        if page.error.is_some() {
            return None;
        }
        let all = page.items.len();
        let recent = page.items.into_iter().filter(|v| v.watched_at > now - WEEK_MS);
        let before = videos;
        for video in recent {
            videos += 1;
            *channels.entry(video.channel_name).or_default() += 1;
        }
        if page.next_cursor.is_empty() || videos - before < all {
            break;
        }
        ask.cursor = page.next_cursor;
    }
    channels.remove("");
    let most = channels.into_iter().max_by_key(|(_, times)| *times);
    Some(Week { videos, channel: most.map(|(name, _)| name).unwrap_or_default() })
}
```

Das Ergebnis behält es 10 Minuten mit `tt_kv_set`, statt den Verlauf bei jedem Ereignis neu zu lesen.

## Ein Dienst im lokalen Netzwerk {#local}

Ein Plugin kann einen Dienst aufrufen, den der Admin neben TypeType betreibt. Die Adresse steht nie im Manifest: Der
Admin trägt sie als `host:port` in eine Einstellung vom Typ `list` ein.

```json
"network": { "local": ["setting:service"] },
"settings": [{ "key": "service", "label": "Service address (host:port)", "type": "list" }]
```

Das Plugin liest diese Einstellung und ruft `http://host:port/...` mit `tt_http_fetch` auf. Der Admin sieht die ganze
Adresse und gibt sie wie einen Host frei; eine Änderung fragt erneut.

- Nur genau dieser Name und Port. Kein Platzhalter, keine Weiterleitung.
- Mit `refused_address` abgelehnt, auch wenn freigegeben: der Server selbst, die Dienste, auf denen TypeType läuft,
  Metadaten-Adressen von Clouds und öffentliche Adressen. Der Name wird bei jeder Verbindung neu geprüft.
- Eine Adresse, die der Admin nicht freigegeben oder zurückgenommen hat, antwortet `forbidden_host`.

## Der Ton eines Videos {#sound}

Ein Plugin mit `"capabilities": ["audio"]` kann Stellen in dem, was eine Person abspielt, stummschalten. Der Server
ruft `audio` mit `{account, clip}` einmal pro Abschnitt von etwa 10 Sekunden auf, bevor der Player ihn braucht, und
erwartet die Stellen, die stumm werden sollen. Alles andere bleibt gleich, auf das Byte genau.

| Feld von `clip` | Bedeutung |
| --- | --- |
| `videoUrl`, `piece` | Das Video und die Nummer dieses Abschnitts |
| `startMs`, `endMs` | Wo der Abschnitt im Video liegt |
| `leadMs` | Wie viel Ton vor `startMs` kommt, bis zu 5 Sekunden, die das Plugin schon hatte, damit ein zwischen zwei Abschnitten geteiltes Wort ganz zu hören ist |
| `language` | Die Sprache der Tonspur, wenn sie bekannt ist |
| `waiting` | Der Player braucht diesen Abschnitt jetzt: so schnell wie möglich antworten |
| `deadlineMs` | Die verbleibende Zeit. Eine spätere Antwort geht verloren |

Das Plugin hat den Ton nie selbst. Es sagt dem Server, wohin er ihn schickt, mit einem `form` in `tt_http_fetch`, das
nur für eine [lokale Adresse](#local) funktioniert: Jedes Feld ist ein `{name, value}`, und eines davon,
`{name, fileName, sound: true}`, ist der Abschnitt selbst, in AAC.

```rust
#[plugin_fn]
pub fn audio(Json(req): Json<AudioRequest>) -> FnResult<Json<Envelope<AudioAnswer>>> {
    let fetch = FetchRequest {
        method: "POST".into(),
        url: format!("http://{}/v1/audio/transcriptions", service()),
        form: vec![
            FormField { name: "response_format".into(), value: "verbose_json".into(), ..Default::default() },
            FormField { name: "file".into(), file_name: "piece.aac".into(), sound: true, ..Default::default() },
        ],
        ..Default::default()
    };
    let Json(resp) = unsafe { tt_http_fetch(Json(fetch)) }?;
    Ok(Json(moments(&req.clip, &resp).into()))
}
```

Es kann mit `tt_captions` auch die automatischen Untertitel des Videos lesen, um das Gehörte zu prüfen oder ohne den
Dienst zu antworten. Frage sie gleich zu Beginn des Aufrufs einmal mit `waitMs: 0` an: Die erste Anfrage für ein Video
lässt den Server sie herunterladen. `ready` bleibt false, bis sie da sind, und wenn das Video keine hat. Jedes Wort hat
seine Zeit, und `[ __ ]` steht für ein Wort, das YouTube verbirgt.

Die Antwort ist `{"mute": [{"startMs", "endMs"}]}`, auf der Uhr des Videos, mit höchstens 200 Stellen innerhalb des
Abschnitts. Antworten lassen sich mit `tt_kv_set` aufheben: Ein Abschnitt hat bei jeder Wiedergabe dieselbe Nummer und
dieselben Zeiten.

- YouTube-Videos und Twitch-VODs: kein Livestream, kein Clip. Twitch hat keine Untertitel: `ready` bleibt dort false.
- Ein wartender Player bekommt nach 3 Sekunden den echten Ton. Kurz davor endet das, worauf das Plugin wartet, mit
  `timeout`, damit es noch mit dem antworten kann, was es hat. Warten zu viele Abschnitte, geschieht das sofort. Auch
  ein Fehler oder eine unsinnige Antwort lässt den echten Ton: Ein Plugin hält die Wiedergabe nie an.
- Nach 3 Fehlern in Folge fragt der Server eine Minute lang nicht mehr, danach jeweils doppelt so lange, bis zu
  8 Minuten.
- 60 Abschnitte pro Minute für eine Person, 600 für das Plugin, 2 gleichzeitig pro Sitzung.
- Der Server schreibt den Ton weder auf die Festplatte noch in seine Protokolle.

Mit einer Datei ausprobieren: `./typetype-plugin audio plugin.wasm ton.aac` gibt die Stellen aus, und
`-captions datei.vtt` gibt dem Plugin Untertitel zum Lesen.

## Sockets und Timer {#sockets}

Manche Dienste brauchen eine Verbindung, die offen bleibt. Solange das Plugin für eine Person läuft, kann es diese
Host-Funktionen aus dem Namensraum `extism:host/user` aufrufen. Sie antworten `{"ok": true}` oder
`{"ok": false, "error": {code, detail}}`.

| Import | Eingabe | Grenzen |
| --- | --- | --- |
| `tt_socket_open` | `{id, url, headers}` | Eine `wss://`-URL auf Port 443 eines Hosts aus `network.sockets`; 2 pro Person, 200 pro Plugin |
| `tt_socket_send` | `{id, text}` | 64 KiB pro Nachricht, 120 pro Minute |
| `tt_socket_close` | `{id}` | |
| `tt_timer_set` | `{id, delayMs}` | Löst einmal aus, nach 1 s bis 15 min; 8 pro Person |
| `tt_timer_clear` | `{id}` | |

Nachrichten kommen in `socket_message` an (`{account, socket, text, tooLarge, dropped, closed, reason}`), höchstens
256 KiB pro Nachricht und 120 pro Minute. Timer rufen `timer` auf (`{account, timer}`). Wenn die Gegenseite einen
Socket trennt, wartet das nächste Öffnen 1 Sekunde, verdoppelt bis zu 5 Minuten; bis dahin antwortet
`tt_socket_open` mit `too_soon`, setzen Sie also einen Timer, statt sofort neu zu versuchen. Sockets und Timer gehören
der Person: Sie schließen sich, wenn sie das Plugin ausschaltet, seine Felder ändert oder 10 Minuten untätig ist, ohne
dass etwas offen ist.

## Testen {#test}

```sh
cargo test --features account
cargo build --release --target wasm32-unknown-unknown --features account
```

Geben Sie dem Werkzeug die Felder, die eine Person ausfüllen würde, in einer Datei:

```json
{ "settings": { "show_channel": "true" }, "secrets": { "token": "test-token" } }
```

```sh
./typetype-plugin run -account account.json plugin.wasm playback playing https://example.org/watch/1 "A video"
./typetype-plugin session -account account.json -wait 1m plugin.wasm playing https://example.org/watch/1 "A video"
```

`run` sendet ein Ereignis. `session` lässt das Plugin für eine Person weiterlaufen, damit Sie seine Sockets und Timer
beobachten können; `-gateway host=127.0.0.1:port` leitet die Sockets eines freigegebenen Hosts an einen einfachen
WebSocket-Server auf Ihrem Rechner, und `-history history.json` gibt `tt_history` eine Liste von Einträgen. Das
Werkzeug gibt die Protokolle von Aufrufen für ein Konto nie aus, auch nicht mit `-v`.

## Veröffentlichen {#ship}

Setzen Sie `default = ["account"]` unter `[features]` in `Cargo.toml`, damit CI und Release dieses Plugin bauen, und
löschen Sie dann das Dienst-Beispiel. Das Veröffentlichen läuft wie bei jedem Plugin:
[Veröffentlichen](/de/developers/plugins/publishing).
