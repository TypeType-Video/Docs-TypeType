# Serveur

Le serveur est [TypeType-Server-Go](https://github.com/TypeType-Video/TypeType-Server-Go) : un seul binaire Go statique
qui sert l'API, extrait YouTube, Bilibili et NicoNico, fait tourner les sessions de lecture SABR, garde les comptes et
exécute les plugins. Il est sous licence AGPL-3.0.

## Organisation du code {#layout}

| Chemin | Contenu |
| --- | --- |
| `cmd/typetype-server` | Le point d'entrée du serveur |
| `cmd/typetype-plugin` | L'outil des plugins : valider, tester et exécuter un plugin, afficher la référence du protocole |
| `internal/api` | Les routes HTTP, un fichier par domaine, et le routeur |
| `internal/auth` | Mots de passe, jetons d'accès et de renouvellement, OIDC |
| `internal/youtube`, `internal/sabr` | Extraction YouTube et sessions SABR |
| `internal/bilibili`, `internal/niconico` | Les autres services intégrés |
| `internal/plugins` | Le moteur de plugins WebAssembly, son catalogue et ses actions d'administration |
| `internal/db`, `internal/store` | Schéma, migrations et accès aux données |
| `internal/cache` | Accès à Dragonfly |
| `internal/netguard` | Refuse les requêtes sortantes vers des adresses privées |
| `internal/config` | Variables d'environnement |
| `api/` | Le contrat OpenAPI auquel le serveur répond |

## Compiler et lancer {#build}

Il faut Go 1.27, PostgreSQL et Dragonfly.

```sh
go build -o bin/typetype-server ./cmd/typetype-server
DATABASE_URL=jdbc:postgresql://127.0.0.1:5432/typetype DRAGONFLY_URL=redis://127.0.0.1:6379 \
  JWT_SECRET=change-me ALLOWED_ORIGINS=http://localhost:5173 bin/typetype-server
```

Le serveur écoute sur le port 8080 et répond aussi bien à `/api/...` qu'aux mêmes chemins sans préfixe : il fonctionne
derrière le proxy du conteneur web comme seul. Vérifiez-le avec `curl http://localhost:8080/instance`.

## Configuration {#configuration}

Le serveur lit des variables d'environnement. [Configuration](/fr/self-hosting/configuration) liste les réglages de la
stack ; ceux que le serveur lit lui-même sont :

| Variable | Par défaut | Rôle |
| --- | --- | --- |
| `PORT` | `8080` | Port d'écoute |
| `DATABASE_URL`, `DATABASE_USER`, `DATABASE_PASSWORD` | `typetype` local | PostgreSQL |
| `DRAGONFLY_URL` | `redis://localhost:6379` | Dragonfly, par le protocole Redis |
| `JWT_SECRET` | aléatoire | Signe les jetons d'accès ; sans lui, les connexions prennent fin à chaque redémarrage |
| `ALLOWED_ORIGINS` | obligatoire | Origines, séparées par des virgules, autorisées à appeler l'API depuis un navigateur, ou `*` |
| `SUBTITLE_SERVICE_URL` | `http://typetype-token:8081` | TypeType-Token |
| `YOUTUBE_TOKEN_SERVICE_URL` | `SUBTITLE_SERVICE_URL` | TypeType-Token pour la connexion YouTube, s'il tourne à part |
| `YOUTUBE_OUTBOUND_PROXY_URL` | | Proxy pour chaque requête vers YouTube |
| `DOWNLOADER_SERVICE_URL` | `http://typetype-downloader:18093` | TypeType-Downloader |
| `PLUGINS_OFFICIAL_INDEX_URL`, `PLUGINS_COMMUNITY_INDEX_URL` | TypeType-Plugins | Index des plugins |
| `PLUGINS_OUTBOUND_PROXY_URL` | | Proxy pour chaque requête d'un plugin |
| `PLUGINS_CACHE_DIR` | dossier temporaire du système | Cache des plugins compilés |

## Base de données et migrations {#database}

`internal/db/schema.sql` crée les tables d'une base neuve et `internal/db/migrations.sql` met à jour une base plus
ancienne, dans l'ordre, à chaque démarrage. Ils laissent le schéma exactement comme le serveur Kotlin, si bien que les
deux serveurs peuvent partager une base ; le serveur Go n'ajoute que sa propre table `go_schema_state`. Un changement de
schéma va à la fin de `migrations.sql` et doit pouvoir s'exécuter deux fois (`IF NOT EXISTS`).

## API et authentification {#api}

`api/openapi.yaml` est le contrat dont dépendent les clients. Chaque route est déclarée dans `internal/api` avec
`rt.Handle(method, path, handler)` et passe par l'une de trois gardes :

| Garde | Qui peut appeler |
| --- | --- |
| aucune | Tout le monde ; certaines routes lisent quand même le compte si un jeton est envoyé |
| `authed` | Une personne connectée, avec `Authorization: Bearer <jeton d'accès>` |
| `adminOnly` | Un administrateur |

Un jeton d'accès vit peu de temps. Le jeton de renouvellement arrive dans le cookie `refresh_token` ;
`POST /auth/refresh` renvoie un nouveau jeton d'accès et fait tourner le cookie. Les applications qui ne gardent pas les
cookies l'envoient dans le corps sous la forme `{"token": ...}`.

Les erreurs sont en JSON : `{"error": message, "code": code, "requestId": id}`. Le `code` est stable et les applications
le traduisent ; le `requestId` se retrouve dans les journaux du serveur.

## Réseau sortant {#network}

Le serveur joint YouTube, Bilibili, NicoNico et les sites des plugins directement, ou par `YOUTUBE_OUTBOUND_PROXY_URL` et
`PLUGINS_OUTBOUND_PROXY_URL`. Les requêtes des plugins passent par `internal/netguard` : un nom qui se résout en adresse
privée, de bouclage ou lien-local est refusé, avant et après chaque redirection.

## Tests et conventions {#tests}

```sh
go vet ./...
go test -race ./...
CGO_ENABLED=0 go build ./cmd/typetype-server
```

- Gardez l'API et le JSON identiques à ce qu'attendent les clients ; changer une route change `api/openapi.yaml`.
- Une responsabilité par fichier ; découpez un fichier avant qu'il dépasse quelques centaines de lignes.
- Ne commentez que ce que le code ne peut pas dire, comme un comportement de YouTube dont le code dépend.
- Pas de CGO : l'image est un binaire statique sur distroless.
