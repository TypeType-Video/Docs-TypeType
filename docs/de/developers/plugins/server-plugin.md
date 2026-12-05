# Ein Server-Plugin schreiben

Dieses Tutorial folgt dem [PeerTube-Plugin](https://github.com/TypeType-Video/TypeType-Plugin-PeerTube) von einem
leeren Repository bis zu einem Dienst in jeder App. Es ist in Rust mit dem Extism-PDK geschrieben; jede Sprache, die
mit Extism WebAssembly baut, funktioniert, aber Vorlage und Beispiele sind in Rust.

Sie brauchen Rust mit dem Ziel `wasm32-unknown-unknown`, Go 1.27 für das Testwerkzeug und einen TypeType-Server, auf
dem Sie Admin sind.

## 1. Mit der Vorlage beginnen {#template}

Erstellen Sie ein Repository aus [TypeType-Plugin-Template](https://github.com/TypeType-Video/TypeType-Plugin-Template)
(**Use this template** auf GitHub) und klonen Sie es. Es beantwortet `search` und `video` bereits mit Testvideos,
enthält die Protokolltypen in `src/protocol.rs`, Tests und eine CI, die das Plugin baut, prüft und veröffentlicht.

```sh
rustup target add wasm32-unknown-unknown
cargo test
```

Benennen Sie das Crate in `Cargo.toml`, in `CRATE` von `.github/workflows/release.yml` und im `.wasm`-Pfad von
`.woodpecker/ci.yaml` um und schreiben Sie dann das Manifest in `src/lib.rs`. Der Release-Workflow bleibt auf
GitHub Actions: Nur dort wird die Build-Attestierung signiert, die der Index prüft. Die Woodpecker-Datei führt
bei jedem Push dieselben Prüfungen aus; übertragen Sie sie in Ihre eigene CI oder löschen Sie sie.

## 2. Das Manifest schreiben {#manifest}

Das Manifest sagt, wer das Plugin ist, worauf es antwortet und was es erreichen darf. PeerTube ist föderiert: Der Admin
wählt die Instanzen, also kommen die Hosts aus einer Einstellung.

```rust
"capabilities": ["search", "video", "channel", "comments", "trending"],
"network": {"fetch": ["setting:instances"], "media": ["*"], "urls": ["setting:instances"]},
"settings": [{
    "key": "instances",
    "label": "Instances",
    "type": "list",
    "default": ["framatube.org", "tilvids.com"]
}],
"tests": [
    {"function": "search", "input": {"query": "peertube"}, "nonEmpty": true},
    {"function": "trending", "input": {}, "nonEmpty": true}
]
```

- `fetch` listet die Hosts, die das Plugin aufruft, hier die vom Admin gewählten Instanzen.
- `media` ist `*`, weil die Dateien eines föderierten Videos auf jeder Instanz liegen können; der Admin sieht das als
  „Jede öffentliche Seite“.
- `urls` sind die Hosts, deren Links dieses Plugin öffnet: Ein Link zu einer der Instanzen geht an PeerTube.
- `tests` laufen, bevor der Server eine Version aktiviert. Sie müssen gegen den echten Dienst bestehen.

Die [Protokollreferenz](/de/developers/plugins/protocol#manifest) listet jedes Feld und jedes Limit.

## 3. Die Seite über den Host aufrufen {#fetch}

Ein Plugin hat kein eigenes Netzwerk. Es bittet den Server mit `tt_http_fetch` darum, oder mit `tt_http_fetch_all` um
bis zu acht Anfragen auf einmal. PeerTube hält das hinter einem kleinen Trait, damit die Dienstlogik ohne Host
getestet wird:

```rust
pub trait Http {
    fn get(&self, url: &str) -> Result<String, Report>;
    fn get_all(&self, urls: &[String], timeout_ms: u32) -> Vec<Result<String, Report>>;
}
```

`src/host.rs` implementiert es mit den Host-Funktionen, `src/service_tests.rs` mit vorbereiteten Antworten. Eine Suche
fragt mit `get_all` alle Instanzen gleichzeitig, mit einem Limit von 6 s pro Instanz, sodass eine langsame Instanz
weggelassen wird, statt die Seite aufzuhalten.

## 4. Sagen, wer schuld ist {#errors}

Jeder Fehler wird zu einem Report-Code. Die Apps machen daraus eine Meldung, die das Plugin oder seine Seite nennt:

```rust
pub fn status(url: &str, code: u16) -> Result<(), Report> {
    match code {
        200..=299 => Ok(()),
        400 | 404 | 410 => Err(Report::new(NOT_FOUND, format!("{url}: HTTP {code}"))),
        401 | 403 | 451 => Err(Report::new(BLOCKED, format!("{url}: HTTP {code}"))),
        _ => Err(Report::new(UNAVAILABLE, format!("{url}: HTTP {code}"))),
    }
}
```

Ein Host-Fehler (`timeout`, `network`, `too_large`) ist ebenfalls `unavailable`. Das Detail ist nur für den Admin:
Schreiben Sie URL und Status hinein. [Fehler](/de/developers/plugins/errors) zeigt, was aus jedem Code wird.

## 5. Die Seite auf das Protokoll abbilden {#map}

- `src/links.rs` liest die Links, die PeerTube zeigt (`/w/<id>`, `/videos/watch/<id>`, `/c/<handle>`, `/a/<handle>`),
  und steht hinter `resolve_url`, das dem Server sagt, ob ein Link ein Video oder ein Kanal ist.
- `src/api.rs` enthält das PeerTube-JSON, das es liest; `src/map.rs` macht daraus die Protokolltypen.
- `video` gibt die HLS-Playlist von PeerTube in `streams.hls` zurück oder seine Dateien in `streams.files`, mit den
  Untertiteln als `subtitles`. Ohne beides meldet es `unavailable` und sagt warum.
- Seiten sind ein undurchsichtiger String: Geben Sie `nextPage` zurück, und der Server reicht es für die nächste Seite
  zurück.

## 6. Testen {#test}

```sh
cargo test
cargo build --release --target wasm32-unknown-unknown
```

Führen Sie dann die `.wasm` in der Engine des Servers mit ihren Limits aus, mit dem Werkzeug `typetype-plugin`
([Testen](/de/developers/plugins/testing) zeigt, wie man es bekommt):

```sh
WASM=target/wasm32-unknown-unknown/release/typetype_plugin_peertube.wasm
./typetype-plugin validate $WASM
./typetype-plugin test $WASM
echo '{"instances": ["framatube.org"]}' > settings.json
./typetype-plugin run -settings settings.json $WASM search blender
```

```text
loaded video.typetype.peertube 1.0.0 in 201ms
search took 404ms
```

## 7. Auf dem eigenen Server ausprobieren {#try}

In der Admin-Konsole installiert sich ein Plugin aus dem Index mit einem Klick. Ein eigener Build kann an
`POST /admin/plugins/upload` mit `{"wasm": "<base64>"}` geschickt werden: Die erste Antwort ist
`409 plugin_approval_required` mit den freizugebenden Hosts, und derselbe Body mit `"approve": <diese Richtlinie>`
aktiviert es. Sein Dienst erscheint dann in der Quellenauswahl jeder App.

## 8. Veröffentlichen {#publish}

Pushen Sie einen Tag `v<version>`, der zu `Cargo.toml` passt. Die CI attestiert den Build und veröffentlicht das
Release; danach fügen Sie das Plugin dem Index hinzu: siehe [Veröffentlichen](/de/developers/plugins/publishing).
