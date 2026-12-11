# Plugins liés à un compte

La plupart des plugins ajoutent un service. Un plugin lié à un compte fait autre chose : chaque personne l'active pour
elle-même, lui donne ce qu'il lui faut (un réglage, un jeton), et le serveur lui dit ce qu'elle regarde. Le plugin
agit alors pour elle sur un service externe, par exemple pour afficher ce qu'elle regarde sur une page de statut.

<div class="tt-diagram" tabindex="0">
<!--@include: @/diagrams/fr/06-account-plugins.svg-->
</div>

Le [modèle](https://github.com/TypeType-Video/TypeType-Plugin-Template) contient un exemple complet : compilez-le
avec `--features account`. Cette page le suit.

## Ce qui change pour chacun {#people}

| Qui | Ce qu'il fait |
| --- | --- |
| Admin | Installe le plugin, approuve les hôtes qu'il peut joindre et le laisse recevoir ce que regardent les personnes. Avant cela, personne ne peut l'activer. |
| Personne | Ouvre **Réglages > Plugins**, lit ce que le plugin reçoit et les sites qu'il peut joindre, remplit ses champs et l'active. |
| Plugin | Reçoit les événements de lecture de la personne, avec les champs qu'elle a remplis, et rien d'autre. |

Modifier ses champs ferme les sockets et les minuteurs qu'il avait ouverts pour cette personne ; le désactiver
supprime aussi ce qu'elle lui a donné. Les comptes invités ne peuvent pas activer ces plugins.

## Ce que voit le plugin {#data}

Chaque appel porte un `account` :

| Champ | Contenu |
| --- | --- |
| `id` | Une valeur opaque, stable pour cette personne et ce plugin. Un autre plugin reçoit une autre valeur ; le plugin n'apprend jamais le nom, l'e-mail ni l'identifiant serveur de la personne. |
| `settings` | Les champs de type `string` et `bool` qu'elle a remplis, en chaînes (`"true"` pour un bool). |
| `secrets` | Les champs de type `secret`. |

Un secret est chiffré sur le serveur avec `PLUGIN_SECRET_ENCRYPTION_KEY`, n'est plus jamais montré à personne, et
n'est donné qu'à ce plugin pour cette personne. Sans cette clé, le serveur refuse de stocker des secrets
(`plugin_secrets_unavailable`). Le plugin ne voit jamais l'historique de la personne, les autres comptes, les cookies
ni les jetons TypeType.

## Le manifeste {#manifest}

```json
{
  "id": "org.example.status",
  "version": "0.1.0",
  "api": 1,
  "name": "Example status",
  "description": "Shows what you play on a status page, as an example of a plugin linked to accounts.",
  "license": "MIT-0",
  "capabilities": ["playback"],
  "network": { "fetch": ["status.example.org"] },
  "account": {
    "settings": [
      { "key": "token", "label": "Status token", "description": "The token your status page gives you.", "type": "secret" },
      { "key": "show_channel", "label": "Show the channel", "type": "bool", "default": true }
    ]
  }
}
```

- `"capabilities": ["playback"]` en fait un plugin lié aux comptes. Il ne déclare aucune fonction de service.
- `account.settings` liste au plus 8 champs, de type `string`, `bool` ou `secret`. Les clés sont en lettres
  minuscules, chiffres et `_`.
- `network.fetch` liste les hôtes qu'il appelle. Pour ces plugins, `tt_http_fetch` accepte aussi `PUT`, `PATCH` et
  `DELETE`. `network.sockets` liste les hôtes vers lesquels il peut garder un WebSocket ouvert.

## Événements de lecture {#events}

Le serveur appelle `playback` avec `{account, event}` quand la personne lance, met en pause, saute, change de vidéo
ou arrête, et une fois par minute tant que rien ne change. Les appels pour une personne arrivent un par un et dans
l'ordre.

| Champ de `event` | Sens |
| --- | --- |
| `state` | `playing`, `paused` ou `stopped` |
| `videoUrl`, `title`, `channelName`, `channelUrl`, `thumbnailUrl` | Ce qui joue ; absent à l'arrêt |
| `positionMs`, `durationMs` | Position et durée ; pas de durée pour un live |
| `isLive` | Un direct |
| `speed` | La vitesse de lecture, quand l'application la donne |
| `at` | Le moment où le serveur l'a reçu, en millisecondes depuis l'epoch |

Les événements viennent de ce que les applications web, Android, TV et Kodi signalent au serveur pendant la lecture.
Une application qui ne signale plus rien pendant 2 minutes compte comme arrêtée. Le résultat de `playback` est
ignoré ; un rapport d'erreur est seulement enregistré pour l'admin.

## L'exemple, en Rust {#example}

La ligne de statut, à partir de l'événement et des réglages de la personne :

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

La requête qui l'envoie. Le jeton va dans un en-tête et nulle part ailleurs :

```rust
pub fn update(acct: &AccountRef, ev: &PlaybackEvent) -> Result<FetchRequest, Report> {
    let token = acct.secrets.get(TOKEN).filter(|t| !t.is_empty())
        .ok_or_else(|| Report::new(BAD_INPUT, "no token in the account settings"))?;
    Ok(FetchRequest {
        method: "PUT".into(),
        url: format!("https://{HOST}/api/status"),
        headers: BTreeMap::from([
            ("Authorization".into(), format!("Bearer {token}")),
            ("Content-Type".into(), "application/json".into()),
        ]),
        body: serde_json::json!({ "text": status(acct, ev) }).to_string(),
        ..Default::default()
    })
}
```

L'export qu'appelle le serveur :

```rust
#[plugin_fn]
pub fn playback(Json(req): Json<PlaybackRequest>) -> FnResult<Json<Envelope<Value>>> {
    let done = update(&req.account, &req.event).and_then(|fetch| {
        let Json(resp) = unsafe { tt_http_fetch(Json(fetch)) }
            .map_err(|_| Report::new(UNAVAILABLE, "tt_http_fetch failed"))?;
        outcome(&resp)
    });
    Ok(Json(done.map(|()| serde_json::json!({})).into()))
}
```

`outcome` traduit la réponse : 2xx va bien, 401 et 403 donnent `blocked`, le reste `unavailable`. Son détail nomme le
statut, jamais la requête, qui contient le jeton.

## Sockets et minuteurs {#sockets}

Certains services demandent une connexion qui reste ouverte. Pendant qu'il tourne pour une personne, le plugin peut
appeler ces fonctions de l'hôte, dans l'espace de noms `extism:host/user`. Elles répondent `{"ok": true}` ou
`{"ok": false, "error": {code, detail}}`.

| Import | Entrée | Limites |
| --- | --- | --- |
| `tt_socket_open` | `{id, url, headers}` | Une URL `wss://` sur le port 443 d'un hôte de `network.sockets` ; 2 par personne, 200 par plugin |
| `tt_socket_send` | `{id, text}` | 64 Kio par message, 120 par minute |
| `tt_socket_close` | `{id}` | |
| `tt_timer_set` | `{id, delayMs}` | Se déclenche une fois, après 1 s à 15 min ; 8 par personne |
| `tt_timer_clear` | `{id}` | |

Les messages arrivent dans `socket_message` (`{account, socket, text, tooLarge, dropped, closed, reason}`), 256 Kio
au plus chacun et 120 par minute. Les minuteurs appellent `timer` (`{account, timer}`). Quand l'autre bout coupe un
socket, l'ouverture suivante attend 1 seconde, en doublant jusqu'à 5 minutes ; `tt_socket_open` répond `too_soon`
jusque-là, réglez donc un minuteur au lieu de réessayer tout de suite. Sockets et minuteurs appartiennent à la
personne : ils se ferment quand elle désactive le plugin, modifie ses champs, ou reste inactive 10 minutes sans rien
d'ouvert.

## Le tester {#test}

```sh
cargo test --features account
cargo build --release --target wasm32-unknown-unknown --features account
```

Donnez à l'outil les champs que remplirait une personne, dans un fichier :

```json
{ "settings": { "show_channel": "true" }, "secrets": { "token": "test-token" } }
```

```sh
./typetype-plugin run -account account.json plugin.wasm playback playing https://example.org/watch/1 "A video"
./typetype-plugin session -account account.json -wait 1m plugin.wasm playing https://example.org/watch/1 "A video"
```

`run` envoie un événement. `session` garde le plugin en marche pour une personne, pour observer ses sockets et ses
minuteurs ; `-gateway host=127.0.0.1:port` envoie les sockets d'un hôte approuvé vers un serveur WebSocket simple sur
votre machine. L'outil n'affiche jamais les journaux des appels faits pour un compte, même avec `-v`.

## Le publier {#ship}

Mettez `default = ["account"]` sous `[features]` dans `Cargo.toml`, pour que la CI et la release construisent ce
plugin, puis supprimez l'exemple de service. La publication se fait comme pour tout plugin :
[Publication](/fr/developers/plugins/publishing).
