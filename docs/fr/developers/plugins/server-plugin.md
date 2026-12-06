# Écrire un plugin serveur

Ce tutoriel suit le [plugin PeerTube](https://github.com/TypeType-Video/TypeType-Plugin-PeerTube), d'un dépôt vide à
un service présent dans toutes les applications. Il est écrit en Rust avec le PDK Extism ; tout langage qui compile en
WebAssembly avec Extism convient, mais le modèle et les exemples sont en Rust.

Il faut Rust avec la cible `wasm32-unknown-unknown`, Go 1.27 pour l'outil de test, et un serveur TypeType dont vous êtes
administrateur.

## 1. Partir du modèle {#template}

Créez un dépôt depuis [TypeType-Plugin-Template](https://github.com/TypeType-Video/TypeType-Plugin-Template)
(**Use this template** sur GitHub) et clonez-le. Il répond déjà à `search` et `video` avec de fausses vidéos, contient
les types du protocole dans `src/protocol.rs`, des tests, et une CI qui construit, vérifie et publie le plugin.

```sh
rustup target add wasm32-unknown-unknown
cargo test
```

Renommez le crate dans `Cargo.toml`, dans `CRATE` de `.github/workflows/release.yml` et dans le chemin du
`.wasm` de `.woodpecker/ci.yaml`, puis écrivez le manifeste dans `src/lib.rs`. Le workflow de release reste sur
GitHub Actions : elles seules signent l'attestation de build que l'index vérifie. Le fichier Woodpecker lance
les mêmes vérifications à chaque push ; adaptez-le à votre propre CI ou supprimez-le.

## 2. Écrire le manifeste {#manifest}

Le manifeste dit qui est le plugin, à quoi il répond et ce qu'il peut joindre. PeerTube est fédéré : l'administrateur
choisit les instances, donc les hôtes viennent d'un réglage.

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

- `fetch` liste les hôtes qu'appelle le plugin, ici les instances choisies par l'administrateur.
- `media` vaut `*` car les fichiers d'une vidéo fédérée peuvent être sur n'importe quelle instance ; l'administrateur le
  voit comme « n'importe quel site public ».
- `urls` sont les hôtes dont ce plugin ouvre les liens : un lien vers l'une des instances va à PeerTube.
- `tests` s'exécutent avant que le serveur active une version. Ils doivent réussir contre le vrai service.

La [référence du protocole](/fr/developers/plugins/protocol#manifest) liste chaque champ et chaque limite.

## 3. Appeler le site par l'hôte {#fetch}

Un plugin n'a pas de réseau à lui. Il le demande au serveur avec `tt_http_fetch`, ou `tt_http_fetch_all` pour jusqu'à
huit requêtes à la fois. PeerTube garde cela derrière un petit trait, pour tester la logique du service sans l'hôte :

```rust
pub trait Http {
    fn get(&self, url: &str) -> Result<String, Report>;
    fn get_all(&self, urls: &[String], timeout_ms: u32) -> Vec<Result<String, Report>>;
}
```

`src/host.rs` l'implémente avec les fonctions de l'hôte ; `src/service_tests.rs` avec des réponses préparées. Une
recherche interroge toutes les instances à la fois avec `get_all` et une limite de 6 s par instance : une instance
lente est laissée de côté au lieu de bloquer la page.

## 4. Dire à qui est la faute {#errors}

Chaque échec devient un code de rapport. Les applications en font un message qui nomme le plugin ou son site :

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

Une erreur de l'hôte (`timeout`, `network`, `too_large`) donne aussi `unavailable`. Le détail n'est destiné qu'à
l'administrateur : mettez-y l'URL et le statut. [Erreurs](/fr/developers/plugins/errors) montre ce que devient chaque
code.

## 5. Traduire le site vers le protocole {#map}

- `src/links.rs` lit les liens qu'affiche PeerTube (`/w/<id>`, `/videos/watch/<id>`, `/c/<handle>`, `/a/<handle>`)
  et sert `resolve_url`, qui dit au serveur si un lien est une vidéo ou une chaîne.
- `src/api.rs` contient le JSON PeerTube qu'il lit ; `src/map.rs` le transforme en types du protocole.
- `video` renvoie la playlist HLS de PeerTube dans `streams.hls`, ou ses fichiers dans `streams.files`, avec les
  sous-titres dans `subtitles`. Sans aucun des deux, il signale `unavailable` et dit pourquoi.
- La pagination est une chaîne opaque : renvoyez `nextPage`, et le serveur la rend pour la page suivante.

## 6. Le tester {#test}

```sh
cargo test
cargo build --release --target wasm32-unknown-unknown
```

Puis lancez le `.wasm` dans le moteur du serveur, avec ses limites, grâce à l'outil `typetype-plugin`
([Tests](/fr/developers/plugins/testing) explique comment l'obtenir) :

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

## 7. L'essayer sur votre serveur {#try}

Dans la console d'administration, un plugin de l'index s'installe en un clic. Votre propre build s'envoie à
`POST /admin/plugins/upload` avec `{"wasm": "<base64>"}` : la première réponse est `409 plugin_approval_required` avec
les hôtes à approuver, et renvoyer le même corps avec `"approve": <cette politique>` l'active. Son service apparaît
alors dans le choix de la source de chaque application.

## 8. Le publier {#publish}

Poussez un tag `v<version>` qui correspond à `Cargo.toml`. La CI atteste le build et publie la version, puis vous
ajoutez le plugin à l'index : voir [Publication](/fr/developers/plugins/publishing).
