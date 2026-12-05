# Application web

[TypeType-Frontend](https://github.com/TypeType-Video/TypeType-Frontend) est l'application web et sa console
d'administration : un monorepo Bun avec une application React 19 dans `apps/web`, sous licence MIT.

## Organisation du code {#layout}

| Chemin | Contenu |
| --- | --- |
| `apps/web/src/routes` | Les pages et leurs chargeurs de données (TanStack Router) |
| `apps/web/src/components` | L'interface partagée et l'enveloppe du lecteur |
| `apps/web/src/lib` | Clients de l'API, choix des flux, messages d'erreur |
| `apps/web/src/hooks` | Requêtes et comportement des fonctionnalités (TanStack Query) |
| `apps/web/src/settings`, `apps/web/src/stores` | Choix persistants du client (Zustand) |
| `apps/web/messages` | Traductions, un fichier JSON par langue |
| `apps/web/tests` | Tests unitaires (`bun test`) |

## La lancer contre un serveur local {#run}

```sh
bun install --frozen-lockfile
bun run dev
```

L'application s'ouvre sur `http://localhost:5173` et attend l'API sur `http://localhost:8080`. Pour un autre serveur,
réglez `VITE_DEV_PROXY_TARGET` (où le proxy de développement envoie `/api`) et `VITE_API_URL` dans `apps/web/.env`.
Lancez le [serveur](/fr/developers/server#build) avec `ALLOWED_ORIGINS=http://localhost:5173`.

## Traductions {#translations}

Chaque texte visible est un message de `apps/web/messages/en.json`, traduit dans les autres fichiers de ce dossier et
compilé par Paraglide (`bun run localize`, aussi lancé par la compilation). Le code les lit avec `m.message_key()`. Un
nouveau message va dans chaque fichier de langue ; `bun run localization:report -- --markdown` liste ce qui manque.

## Vérifications {#checks}

Lancez-les toutes avant de pousser ; la CI lance les mêmes :

```sh
bun run check
bun run test
bun run knip
bun run sherif
bun run build
```

`check` compile les messages, vérifie que chaque langue les a, et lance Biome (format et lint) ; `knip` trouve les
fichiers et exports inutilisés, `sherif` vérifie le monorepo, et `build` lance `tsc -b` avant Vite.

## Conventions {#conventions}

- Une erreur du serveur s'affiche par son `code`, au moyen d'un message, jamais en texte brut.
- Le moteur de lecture YouTube est [`@typetype/mse`](/fr/developers/player), épinglé à une version exacte.
- Gardez les composants petits et découpés par responsabilité ; la logique partagée va dans `lib` ou `hooks`.
