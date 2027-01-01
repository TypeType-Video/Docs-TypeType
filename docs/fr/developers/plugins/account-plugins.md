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
| Admin | Installe le plugin, approuve les hôtes qu'il peut joindre et répond à chaque [autorisation](#permissions) demandée. |
| Personne | Ouvre **Réglages > Plugins**, lit ce que le plugin reçoit et les sites qu'il peut joindre, remplit ses champs et l'active. Accepte à nouveau quand une mise à jour demande plus. |
| Plugin | Reçoit ce que l'admin et la personne ont tous deux autorisé, avec les champs qu'elle a remplis, et rien d'autre. |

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
(`plugin_secrets_unavailable`). Le plugin ne voit jamais les autres comptes, les cookies ni les jetons TypeType, et
ne lit l'historique de la personne qu'avec l'autorisation ci-dessous.

## Autorisations {#permissions}

| Autorisation | Comment le manifeste la demande | Ce qu'elle donne |
| --- | --- | --- |
| `playback` | `"capabilities": ["playback"]` | Ce que la personne regarde, en direct |
| `history` | `"history": true` dans `account` | Ce qu'elle a déjà regardé, [page par page](#history) |
| `audio` | `"capabilities": ["audio"]` | Le [son de ce que la personne regarde](#sound), quelques secondes à l'avance |
| `local` | `network.local` | Un service du [réseau de l'admin](#local) |

L'admin répond à chacune à l'installation, et peut la reprendre plus tard depuis la ligne du plugin : elle s'arrête
aussitôt. Chaque personne accepte ensuite ce qui la concerne. Quand une mise à jour demande plus, la question est posée
à l'admin, puis à chaque personne ; tant qu'elle n'a pas accepté, le plugin ne reçoit rien de nouveau sur elle.

Chacune peut être refusée, alors gardez le reste en état de marche : sans l'historique, l'exemple montre toujours le
statut.

## Le manifeste {#manifest}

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

- `"capabilities": ["playback"]` en fait un plugin lié aux comptes. Il ne déclare aucune fonction de service.
- `account.settings` liste au plus 8 champs, de type `string`, `bool` ou `secret`. Les clés sont en lettres
  minuscules, chiffres et `_`.
- `"history": true` dans `account` demande l'historique. Ne le mettez pas si le plugin n'en a pas besoin.
- `network.fetch` liste les hôtes qu'il appelle. Pour ces plugins, `tt_http_fetch` accepte aussi `PUT`, `PATCH` et
  `DELETE`. `network.sockets` liste les hôtes vers lesquels il peut garder un WebSocket ouvert.

## Événements de lecture {#events}

Le serveur appelle `playback` avec `{account, event}` quand la personne lance, met en pause, saute, change de vidéo
ou arrête, et une fois par minute tant que rien ne change. Les appels pour une personne arrivent un par un et dans
l'ordre.

| Champ de `event` | Sens |
| --- | --- |
| `session` | Une valeur opaque pour une lecture sur un appareil. Deux appareils d'une même personne donnent deux sessions, chacune avec son arrêt |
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

L'export qu'appelle le serveur :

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

`outcome` traduit la réponse : 2xx va bien, 401 et 403 donnent `blocked`, le reste `unavailable`. Son détail nomme le
statut, jamais la requête, qui contient le jeton.

## Historique {#history}

`tt_history` lit ce que la personne a regardé, du plus récent au plus ancien. Elle ne marche que pendant que le plugin
tourne pour cette personne, et ne rend jamais que son propre historique.

| | |
| --- | --- |
| Entrée | `{cursor, limit}` : 25 éléments par défaut, 50 au plus. Envoyez le `nextCursor` de la dernière page pour avoir la suivante |
| Réponse | `{items, nextCursor}` ; sans `nextCursor`, c'est la fin |
| Élément | `videoUrl`, `title`, `channelName`, `channelUrl`, `thumbnailUrl`, `durationMs`, `progressMs`, `watchedAt` |
| Limites | 30 pages par minute pour une personne, 600 pour le plugin |

Sinon elle répond `{"error": {code, detail}}` : `permission_denied` (l'admin ou la personne a refusé), `history_off`
(la personne ne garde pas d'historique), `rate_limited`, `bad_request` ou `unavailable`. Une vidéo que la personne
efface disparaît aussi des pages suivantes.

L'exemple compte les vidéos des 7 derniers jours et trouve la chaîne la plus regardée. Il s'arrête à la première page
qui remonte plus loin :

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

Il garde le résultat 10 minutes avec `tt_kv_set`, au lieu de relire l'historique à chaque événement.

## Un service du réseau local {#local}

Un plugin peut appeler un service que l'admin fait tourner à côté de TypeType. L'adresse n'est jamais dans le
manifeste : l'admin la saisit sous la forme `host:port` dans un réglage de type `list`.

```json
"network": { "local": ["setting:service"] },
"settings": [{ "key": "service", "label": "Service address (host:port)", "type": "list" }]
```

Le plugin lit ce réglage et appelle `http://host:port/...` avec `tt_http_fetch`. L'admin voit l'adresse entière et
l'approuve comme un hôte ; la changer repose la question.

- Seulement ce nom et ce port exacts. Pas de joker, pas de redirection.
- Refusés avec `refused_address`, même approuvés : le serveur lui-même, les services dont TypeType se sert, les adresses
  de métadonnées des clouds et les adresses publiques. Le nom est revérifié à chaque connexion.
- Une adresse que l'admin n'a pas approuvée, ou qu'il a reprise, répond `forbidden_host`.

## Le son d'une vidéo {#sound}

Un plugin avec `"capabilities": ["audio"]` peut couper des passages de ce qu'une personne regarde. Le serveur appelle
`audio` avec `{account, clip}` une fois par morceau d'environ 10 secondes, avant que le lecteur en ait besoin, et
attend les moments à rendre muets. Tout le reste du son ne change pas, à l'octet près.

| Champ de `clip` | Sens |
| --- | --- |
| `videoUrl`, `piece` | La vidéo, et le numéro de ce morceau |
| `startMs`, `endMs` | Où se trouve le morceau dans la vidéo |
| `leadMs` | La durée de son placée avant `startMs`, jusqu'à 5 secondes déjà reçues, pour entendre en entier un mot coupé entre deux morceaux |
| `language` | La langue de la piste, quand elle est connue |
| `waiting` | Le lecteur a besoin de ce morceau maintenant : répondez au plus vite |
| `deadlineMs` | Le temps restant. Une réponse plus tardive est perdue |

Le plugin n'a jamais le son entre les mains. Il dit au serveur où l'envoyer, avec un `form` dans `tt_http_fetch`, qui
ne marche que vers une [adresse locale](#local) : chaque champ est un `{name, value}`, et l'un d'eux,
`{name, fileName, sound: true}`, est le morceau lui-même, en AAC.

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

Il peut aussi lire les sous-titres automatiques de la vidéo avec `tt_captions`, pour vérifier ce qu'il a entendu ou pour
répondre sans le service. Demandez-les une fois avec `waitMs: 0` dès le début de l'appel : la première demande pour une
vidéo fait télécharger les sous-titres par le serveur. `ready` reste à false tant qu'ils ne sont pas là, et quand la
vidéo n'en a pas. Chaque mot a son instant, et `[ __ ]` remplace un mot que YouTube cache.

La réponse est `{"mute": [{"startMs", "endMs"}]}`, sur l'horloge de la vidéo, avec au plus 200 moments à l'intérieur
du morceau. Gardez les réponses avec `tt_kv_set` : un morceau a le même numéro et les mêmes instants à chaque lecture.

- Les vidéos YouTube et les VOD Twitch : ni direct, ni clip. Twitch n'a pas de sous-titres : `ready` y reste à false.
- Un lecteur qui attend reçoit le vrai son au bout de 3 secondes. Juste avant, ce que le plugin attend se termine en
  `timeout`, pour qu'il puisse répondre avec ce qu'il a. C'est immédiat quand trop de morceaux attendent leur tour.
  Une erreur ou une réponse qui n'a pas de sens laisse aussi le vrai son : un plugin n'arrête jamais la lecture.
- Après 3 échecs de suite, le serveur ne demande plus rien pendant une minute, puis deux fois plus longtemps à chaque
  fois, jusqu'à 8 minutes.
- 60 morceaux par minute pour une personne, 600 pour le plugin, 2 à la fois pour une session.
- Le serveur n'écrit le son ni sur le disque, ni dans ses journaux.

Essayez-le sur un fichier : `./typetype-plugin audio plugin.wasm son.aac` affiche les moments, et
`-captions fichier.vtt` donne au plugin des sous-titres à lire.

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
votre machine, et `-history history.json` donne à `tt_history` une liste d'éléments à lire. L'outil n'affiche jamais
les journaux des appels faits pour un compte, même avec `-v`.

## Le publier {#ship}

Mettez `default = ["account"]` sous `[features]` dans `Cargo.toml`, pour que la CI et la release construisent ce
plugin, puis supprimez l'exemple de service. La publication se fait comme pour tout plugin :
[Publication](/fr/developers/plugins/publishing).
