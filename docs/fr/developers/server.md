# Serveur

Le serveur est [TypeType-Server](https://github.com/TypeType-Video/TypeType-Server) : un seul binaire Go statique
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
| `internal/portability` | Les imports depuis YouTube Takeout et d'autres applications, et les exports de compte |
| `internal/recommend`, `internal/recommender` | Les recommandations de l'accueil, et le lien vers le recommender optionnel |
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
| `YOUTUBE_HEALTH_CHECK_ENABLED` | `true` | Vérifie au démarrage puis en arrière-plan que YouTube lit toujours. `false` coupe ces vérifications : une session n'est alors renouvelée que lorsqu'une vidéo le demande |
| `DOWNLOADER_SERVICE_URL` | `http://typetype-downloader:18093` | TypeType-Downloader |
| `PLUGINS_OFFICIAL_INDEX_URL`, `PLUGINS_COMMUNITY_INDEX_URL` | TypeType-Plugins | Index des plugins |
| `PLUGINS_OUTBOUND_PROXY_URL` | | Proxy pour chaque requête d'un plugin |
| `PLUGINS_CACHE_DIR` | dossier temporaire du système | Cache des plugins compilés |

## Base de données et migrations {#database}

`internal/db/schema.sql` crée les tables d'une base neuve et `internal/db/migrations.sql` met à jour une base plus
ancienne, dans l'ordre, à chaque démarrage. Ils ne font qu'ajouter à ce que le serveur Kotlin archivé a laissé : de
nouvelles tables et colonnes, jamais un changement qui l'empêcherait de lire la base. Un changement de schéma va à la fin
de `migrations.sql` et doit pouvoir s'exécuter deux fois (`IF NOT EXISTS`).

## Cache {#cache}

`internal/cache` parle à Dragonfly par le protocole Redis. Il garde ce qui peut se perdre : caches de flux et de
recherche, état des sessions SABR, codes de connexion, traces des invités et compteurs de limites. Rien n'y doit
survivre à un redémarrage de Dragonfly.

## YouTube et SABR {#youtube}

`internal/youtube` extrait les vidéos, chaînes, recherches, commentaires et tendances. `internal/sabr` fait tourner
les sessions de lecture : il demande à [Token](/fr/developers/live-and-token#token) les métadonnées de session et un
PO token, récupère les segments des formats que le lecteur demande, en garde une fenêtre bornée en mémoire, et
reprend quand YouTube coupe une session. Les routes sont dans `internal/api/sabr*.go` et `streams.go`.
[Lecture et téléchargements](/fr/project/playback) décrit tout le chemin.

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

## Comptes {#accounts}

`internal/auth` garde les utilisateurs : mots de passe hachés avec Argon2id, jetons d'accès, jetons de
rafraîchissement, OIDC et profils. Un compte invité (`POST /auth/guest`) a ses réglages et son historique sur le
serveur, sans mot de passe. Un autre appareil se connecte avec un code : il appelle `/auth/device/start`, la personne
approuve le code sur `/link`, et l'appareil reçoit ses jetons par `/auth/device/token`.

## Sessions et présence {#sessions}

Les applications disent au serveur qui est connecté et ce qui joue :

| Route | Quand |
| --- | --- |
| `POST /sessions/activity` | L'application est ouverte : client, appareil, version |
| `POST /sessions/playback/start` | Une vidéo ou un live commence |
| `POST /sessions/playback/progress` | Régulièrement pendant la lecture, et à chaque pause, saut ou changement de vitesse |
| `POST /sessions/playback/stop` | La lecture s'arrête |

Le corps porte `deviceId`, `videoUrl`, `title`, `thumbnail`, `channelName`, `channelUrl`, `positionMs`,
`durationMs` (null pour un live), `paused`, `isLive` et `playbackSpeed`. Le serveur le garde en mémoire seulement :
il alimente la vue admin des sessions actives, `GET /presence/now-playing` pour une clé personnelle avec la portée
`presence:read`, et les [plugins liés à un compte](/fr/developers/plugins/account-plugins) que la personne a
activés. Rien n'en survit à un redémarrage.

## Notifications {#notifications}

- **Nouvelles vidéos.** La liste est construite depuis le fil des abonnements : les nouvelles vidéos des chaînes
  dont la cloche est activée. Les marques de lecture sont gardées par utilisateur.
- **Lives Twitch.** Pour un utilisateur qui a relié Twitch, le serveur demande à
  [Live](/fr/developers/live-and-token#live) quelles chaînes suivies sont en direct, toutes les 120 secondes par
  défaut (`TYPE_TYPE_TWITCH_LIVE_NOTIFICATIONS_INTERVAL_SECONDS`), et enregistre chaque live commencé depuis. La
  personne peut couper ces alertes, ou les couper pour une chaîne.
- **Push.** Les appareils enregistrent une adresse UnifiedPush (`POST /notifications/push/devices`). Le serveur
  chiffre chaque message pour cet appareil (Web Push, RFC 8291), le fournisseur de push ne peut donc pas le lire, et
  l'appareil en accuse réception. Les nouvelles vidéos sont vérifiées toutes les 300 secondes par défaut
  (`TYPE_TYPE_PUSH_NOTIFICATIONS_INTERVAL_SECONDS`) ; un envoi sans accusé est retenté après 30 secondes, trois fois
  au plus. Les lives Twitch sont poussés dès qu'ils sont enregistrés.

## Plugins {#plugins}

`internal/plugins` fait tourner les [plugins](/fr/developers/plugins/) en WebAssembly avec Extism sur wazero : le
catalogue et ses index, l'installation et l'approbation des hôtes par l'admin, le bac à sable et ses limites,
`tt_http_fetch` derrière `internal/netguard`, le disjoncteur qui met en pause un plugin en échec, le retour arrière
d'une mauvaise mise à jour, et le stockage chiffré de ce que les personnes donnent aux
[plugins liés à un compte](/fr/developers/plugins/account-plugins) (`PLUGIN_SECRET_ENCRYPTION_KEY`, ou un fichier
nommé par `PLUGIN_SECRET_ENCRYPTION_KEY_FILE`).

## Réseau sortant {#network}

Le serveur joint YouTube, Bilibili, NicoNico et les sites des plugins directement, ou par `YOUTUBE_OUTBOUND_PROXY_URL` et
`PLUGINS_OUTBOUND_PROXY_URL`. Les requêtes des plugins passent par `internal/netguard` : un nom qui se résout en adresse
privée, de bouclage ou lien-local est refusé, avant et après chaque redirection.

## Ajouter une route {#add-route}

1. Écrire le handler dans le fichier de son domaine dans `internal/api`, ou un nouveau fichier pour un nouveau
   domaine, et l'enregistrer dans la fonction `...Routes(rt *Router)` de ce domaine ; celle d'un nouveau domaine est
   appelée depuis `Routes` dans `server.go`.
2. L'entourer de la garde qu'il lui faut (`authed`, `adminOnly`), et répondre aux erreurs avec `httpx.Error` et un
   `code` stable.
3. La décrire, avec sa `security`, dans `api/openapi.yaml` et le fichier de son domaine sous `api/openapi/paths`.
4. La tester, avec la base de données quand elle en lit ou en écrit une (voir plus bas).

Les tests qui ont besoin de PostgreSQL lisent `TEST_DATABASE_URL` et sont sautés sans elle. Pointez-la vers une base
jetable, jamais vers une base utilisée :

```sh
TEST_DATABASE_URL='postgres://typetype:typetype@127.0.0.1:5433/typetype_test?sslmode=disable' go test ./internal/...
```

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
