# Tests

Un plugin se teste à trois niveaux : ses propres tests unitaires, le moteur du serveur avec l'outil `typetype-plugin`,
et un vrai serveur.

## Tests unitaires {#unit}

Gardez la logique du site derrière une petite interface, comme le font le modèle et le plugin PeerTube, et testez-la
sur la machine avec des réponses préparées :

```sh
cargo test
```

Ces tests tournent en quelques millisecondes et n'ont pas besoin du réseau.

## L'outil typetype-plugin {#tool}

`typetype-plugin` charge un `.wasm` dans le même moteur que le serveur, avec les mêmes limites, le même bac à sable et
les mêmes règles réseau. Construisez-le depuis les sources du serveur :

```sh
git clone --depth 1 --branch dev https://github.com/TypeType-Video/TypeType-Server-Go server
(cd server && go build -o ../typetype-plugin ./cmd/typetype-plugin)
```

| Commande | Ce qu'elle fait |
| --- | --- |
| `typetype-plugin validate plugin.wasm` | Charge le plugin et vérifie son manifeste et ses limites |
| `typetype-plugin test plugin.wasm` | Lance les tests du manifeste contre le vrai site |
| `typetype-plugin run plugin.wasm <fonction> <arguments>` | Appelle une fonction et affiche sa réponse |
| `typetype-plugin protocol` | Affiche la [référence du protocole](/fr/developers/plugins/protocol) |

`run` prend `search <query> [page]`, `video <url>`, `channel <url> [page]`, `comments <url> [page]`,
`trending [page]`, `resolve <url>` ou `playback <playing|paused|stopped> [video url] [title]`. Ces options valent
pour `validate`, `test` et `run` :

- `-settings settings.json` donne les réglages que fixerait un administrateur, comme `{"instances": ["framatube.org"]}`.
- `-account account.json` donne les champs que remplirait une personne, `{"settings": {...}, "secrets": {...}}`, à
  un [plugin lié aux comptes](/fr/developers/plugins/account-plugins#test).
- `-v` affiche les journaux du plugin, sauf ceux des appels faits pour un compte.

`session` fait tourner un plugin lié aux comptes pour une personne pendant un moment (`-wait`, 30 s par défaut),
pour que ses sockets et ses minuteurs puissent travailler.

```sh
./typetype-plugin run -settings settings.json plugin.wasm resolve https://framatube.org/w/abc
```

```text
resolve took 3ms
{
  "kind": "video"
}
```

L'outil affiche le temps du chargement et de chaque appel ; le serveur arrête un appel au bout de 10 secondes.

## Sur un serveur {#server}

Lancez votre propre serveur (voir [Serveur](/fr/developers/server#build)) et envoyez le build avec
`POST /admin/plugins/upload`, comme le montre [Écrire un plugin serveur](/fr/developers/plugins/server-plugin#try).
Puis vérifiez dans les applications : recherche, une vidéo, une chaîne, les commentaires, la page tendances, et un lien
collé dans la recherche. Coupez le réseau du site ou demandez une vidéo qui n'existe pas pour voir vos
[erreurs](/fr/developers/plugins/errors) comme un spectateur.

## En CI {#ci}

La CI du modèle lance clippy et les tests unitaires, construit le `.wasm`, puis lance `validate` et `test` avec l'outil
construit depuis la branche `dev` du serveur : un changement du protocole se voit avant que vos utilisateurs ne le
rencontrent.
