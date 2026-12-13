# Migrer vers le serveur Go

Cette page fait passer une instance qui tourne encore avec le serveur Kotlin au [serveur Go](./go-server). Les
comptes, les bibliothèques, les playlists, l'historique et les réglages restent comme ils sont, et toutes les
applications continuent de fonctionner sans rien changer.

::: warning Le serveur Kotlin est archivé
La 1.22.0 est sa dernière version. Il ne reçoit plus aucune mise à jour, correctifs de sécurité compris. Le serveur Go
s'appelle maintenant simplement [TypeType-Server](https://github.com/TypeType-Video/TypeType-Server), et l'ancien
[TypeType-Server-Kotlin](https://github.com/TypeType-Video/TypeType-Server-Kotlin).
:::

<div class="tt-diagram" tabindex="0">
<!--@include: @/diagrams/fr/05-migrate-to-go.svg-->
</div>

## Trouvez votre cas {#pick}

Lisez d'abord [Avant de commencer](#before), puis suivez la seule partie qui correspond à votre installation :

| Comment vous faites tourner TypeType | À suivre |
| --- | --- |
| Vous avez utilisé le script d'installation | [Avec l'installeur](#switch) |
| Vous avez cloné le dépôt TypeType et lancez `docker compose` vous-même | [Fichiers officiels, à la main](#official-files) |
| Vous avez écrit votre propre fichier Compose, ou vous utilisez Portainer, Dockge, Kubernetes... | [Votre propre fichier Compose](#own-compose) |
| Vous compilez le serveur depuis les sources | [Depuis les sources](#from-source) |

## Avant de commencer {#before}

### Regardez ce qui tourne {#check}

```sh
docker compose ps --format '{{.Service}} {{.Image}}'
```

| Image du serveur | Signification |
| --- | --- |
| `ghcr.io/typetype-video/typetype-server` | Le serveur Kotlin : suivez cette page |
| `ghcr.io/typetype-video/typetype-server-go` | Déjà le serveur Go : rien à faire |

Les noms des images n'ont pas changé quand les dépôts ont été renommés : le serveur Go garde `-go` à la fin.

Vous pouvez partir de n'importe quelle ancienne version, inutile de mettre à jour étape par étape. Les images Go
existent à partir de la 1.21.0 : si vous fixez une version avec `TYPETYPE_VERSION`, choisissez 1.21.0 ou plus. Prenez
la même version pour les images web, Token et Downloader.

### Sauvegardez {#backup}

Lancez ceci dans le dossier de votre stack. Cela enregistre la base de données et votre configuration :

```sh
mkdir -p backup-before-go
docker compose exec -T postgres pg_dump -U typetype typetype > backup-before-go/typetype.sql
cp .env docker-compose*.yml backup-before-go/
ls -lh backup-before-go
```

Avec votre propre fichier, remplacez `postgres` par le nom du service de votre base, et les deux `typetype` par
l'utilisateur et le nom de votre base. Vérifiez que `typetype.sql` n'est pas vide avant de continuer.

::: danger Gardez vos volumes
Ne lancez jamais `docker compose down -v` : `-v` supprime la base de données. Restez aussi dans le même dossier, car
Compose nomme les volumes d'après lui.
:::

### Ce que vous n'avez pas à toucher {#unchanged}

- La base de données, le cache, Garage, Token, Downloader et l'application web.
- `DATABASE_URL`, même quand elle commence par `jdbc:`. Le serveur Go la lit telle quelle.
- `ALLOWED_ORIGINS`, les réglages de connexion (OIDC), votre domaine et votre reverse proxy. Le serveur écoute
  toujours sur le port 8080.

## Avec l'installeur {#switch}

```sh
curl -fsSL https://raw.githubusercontent.com/TypeType-Video/TypeType/main/scripts/install-stack.sh | bash -s -- --server go
```

Si votre stack n'est pas dans `~/typetype-stack`, ajoutez `--dir /chemin/de/votre/stack`. L'installeur ajoute
`docker-compose.go.yml` à vos fichiers Compose, crée les secrets manquants et redémarre le serveur. Il garde ce choix
lors des mises à jour suivantes. Passez à [Vérifier que tout marche](#verify).

## Fichiers officiels, à la main {#official-files}

Pour une stack faite avec les fichiers du dépôt TypeType, sans l'installeur.

### 1. Récupérez les fichiers actuels {#official-update}

```sh
git pull
```

`.env` et `docker-compose.override.yml` ne sont pas touchés. Si git refuse parce que vous avez modifié
`docker-compose.yml`, déplacez vos changements dans `docker-compose.override.yml`, lancez
`git checkout docker-compose.yml`, puis refaites le pull.

Si vous avez téléchargé les fichiers sans git, remplacez tous les `docker-compose*.yml` sauf votre override, et tout le
dossier `scripts`, par ceux de la [branche main](https://github.com/TypeType-Video/TypeType).

### 2. Ajoutez le fichier Go à votre stack {#official-env}

Le serveur Go est un fichier Compose de plus, `docker-compose.go.yml`. Ajoutez ces lignes à `.env`, pour que toutes les
commandes `docker compose` l'utilisent sans `-f` :

```dotenv
COMPOSE_FILE=docker-compose.yml:docker-compose.go.yml
TYPETYPE_SERVER=go
```

Indiquez tous les fichiers que vous utilisez, avec votre override en dernier :

```dotenv
COMPOSE_FILE=docker-compose.yml:docker-compose.recommender.yml:docker-compose.twitch.yml:docker-compose.go.yml:docker-compose.override.yml
```

Si `.env` contient `TYPETYPE_VERSION`, mettez la version voulue, ou laissez la valeur vide pour suivre la dernière
version. Regardez ensuite ce que Compose va lancer :

```sh
docker compose config --images
```

La liste doit contenir `typetype-server-go`, et aucun `typetype-server` seul.

### 3. Créez les secrets manquants {#official-secrets}

```sh
./scripts/run-stack-init.sh
```

À partir de la 1.23.0, il crée la clé qui protège les données des [plugins de compte](./plugins#accounts). Il ne
remplace jamais un secret que vous avez déjà. Avec une partie optionnelle ou un override, indiquez son fichier pour que
le script utilise la même stack :

```sh
COMPOSE_RECOMMENDER_FILE=docker-compose.recommender.yml \
COMPOSE_TWITCH_FILE=docker-compose.twitch.yml \
COMPOSE_CUSTOM_FILE=docker-compose.override.yml \
  ./scripts/run-stack-init.sh
```

Gardez seulement les lignes des fichiers que vous avez.

### 4. Démarrez {#official-start}

```sh
docker compose pull
docker compose up -d --wait --wait-timeout 180
```

Passez à [Vérifier que tout marche](#verify).

## Votre propre fichier Compose {#own-compose}

Pour un fichier que vous avez écrit ou copié vous-même, quel que soit l'outil qui le lance. Seul le service du serveur
change.

### 1. Changez l'image et le healthcheck {#own-image}

```yaml
services:
  typetype-server:
    image: ghcr.io/typetype-video/typetype-server:1.22.0 # [!code --]
    image: ghcr.io/typetype-video/typetype-server-go:1.22.0 # [!code ++]
    healthcheck:
      test: ["CMD-SHELL", "wget -q -O /dev/null http://127.0.0.1:8080/health"] # [!code --]
      test: ["CMD", "/ko-app/typetype-server", "health"] # [!code ++]
```

::: warning Changez les deux
L'image Go contient un seul programme et rien d'autre : ni shell, ni `wget`, ni `curl`. Avec l'ancien healthcheck, le
serveur tourne très bien, mais Docker le marque `unhealthy` et ne démarre jamais l'application web qui l'attend. C'est
l'erreur la plus courante.
:::

### 2. Retirez ce qui servait à Java {#own-java}

Supprimez ceci du service du serveur si vous l'avez :

- `JAVA_TOOL_OPTIONS`, `JAVA_OPTS`, `-Xmx` et les autres options Java.
- Un `command` ou un `entrypoint` qui lance `java`.
- `user: typetype` : cet utilisateur n'existe pas dans l'image Go.
- Un dossier monté pour récupérer les fichiers de journaux. Le serveur écrit ses journaux dans la sortie du conteneur.

Vous pouvez baisser une limite de mémoire prévue pour Java. Gardez au moins 512 Mo pour une petite instance.

### 3. Gardez vos secrets lisibles {#own-secrets}

Gardez les mêmes valeurs pour `YOUTUBE_SESSION_ENCRYPTION_KEY`, `BILIBILI_SESSION_ENCRYPTION_KEY`,
`TWITCH_TOKEN_ENCRYPTION_KEY` et `JWT_SECRET` si vous les avez définies. Avec une autre clé, il faudra reconnecter les
comptes YouTube, BiliBili ou Twitch.

Si vous donnez un secret par un fichier (`..._FILE`), le serveur doit pouvoir le lire. L'image Go tourne avec
l'utilisateur `65532`, pas avec celui de l'image Kotlin. Rendez le fichier lisible (`chmod 0444`), ou mettez son
propriétaire dans `user:` :

```yaml
    user: "1000:1000"
```

Un secret que le serveur ne peut pas lire compte comme absent : le serveur démarre, mais la fonction qui en a besoin
reste désactivée.

À partir de la 1.23.0, ajoutez une clé pour les [plugins de compte](./plugins#accounts), et gardez-la pour toujours :

```sh
openssl rand -base64 48 | tr -d '\n'
```

```yaml
    environment:
      PLUGIN_SECRET_ENCRYPTION_KEY: "la valeur que vous venez de créer"
```

Sans elle, tout le reste fonctionne et seuls les plugins de compte restent désactivés.

### 4. Démarrez {#own-start}

```sh
docker compose pull
docker compose up -d
```

- **Portainer, Dockge et outils du même genre** : faites les mêmes changements dans l'éditeur de la stack, puis mettez-la
  à jour ou redéployez-la. Modifiez la stack existante, n'en créez pas une nouvelle : elle démarrerait avec une base vide.
- **Watchtower, Renovate et autres outils de mise à jour** : ils suivent un tag, jamais un nouveau nom d'image. C'est à
  vous de changer le nom.
- **Kubernetes** : remplacez les sondes par commande par un `httpGet` sur le chemin `/health`, port `8080`.

### Le service complet {#own-example}

Un service complet pour le serveur Go, à comparer avec le vôtre :

```yaml
services:
  typetype-server:
    image: ghcr.io/typetype-video/typetype-server-go:latest
    environment:
      DATABASE_URL: jdbc:postgresql://postgres:5432/typetype
      DATABASE_USER: typetype
      DATABASE_PASSWORD: votre-mot-de-passe
      DRAGONFLY_URL: redis://dragonfly:6379
      ALLOWED_ORIGINS: https://watch.example.com
      SUBTITLE_SERVICE_URL: http://typetype-token:8081
      DOWNLOADER_SERVICE_URL: http://typetype-downloader:18093
      YOUTUBE_SESSION_ENCRYPTION_KEY: la-cle-que-vous-avez-deja
      PLUGIN_SECRET_ENCRYPTION_KEY: la-valeur-de-l-etape-3
    depends_on:
      postgres:
        condition: service_healthy
    healthcheck:
      test: ["CMD", "/ko-app/typetype-server", "health"]
      interval: 5s
      timeout: 3s
      retries: 12
    restart: unless-stopped
```

## Depuis les sources {#from-source}

Le dépôt nommé `TypeType-Server` contient maintenant le serveur Go : `git pull` dans un ancien clone ne marche pas.
Faites un nouveau clone :

```sh
git clone https://github.com/TypeType-Video/TypeType-Server.git typetype-server-go
cd typetype-server-go
docker build -t my-typetype-server .
```

Dans une image construite avec ce `Dockerfile`, le programme est dans `/typetype-server` : le healthcheck est donc
`["CMD", "/typetype-server", "health"]`. Pour compiler sans Docker, voir [Serveur](/fr/developers/server#build).

L'ancien code reste consultable dans
[TypeType-Server-Kotlin](https://github.com/TypeType-Video/TypeType-Server-Kotlin).

## Vérifier que tout marche {#verify}

```sh
docker compose ps
docker compose logs --tail 20 typetype-server
```

1. Le serveur est `healthy`, et son image est `typetype-server-go`.
2. Les journaux contiennent une ligne avec `msg=ready`.
3. L'application web s'ouvre et vous êtes toujours connecté.
4. Une vidéo se lit, et votre historique, vos abonnements et vos playlists sont là.
5. La console d'administration montre les mêmes utilisateurs et réglages.

Quand tout va bien, vous pouvez supprimer l'ancienne image pour libérer environ 315 Mo. Mettez la version que vous
aviez :

```sh
docker image rm ghcr.io/typetype-video/typetype-server:1.22.0
```

## Si quelque chose ne va pas {#problems}

| Ce que vous voyez | Pourquoi | Que faire |
| --- | --- | --- |
| Le serveur est `unhealthy` et l'application web ne démarre pas | L'ancien healthcheck cherche un shell : `exec: "/bin/sh": no such file or directory` | Utilisez le [nouveau healthcheck](#own-image) |
| `manifest unknown` au téléchargement | Pas d'image Go avant la 1.21.0, pas d'image Kotlin après la 1.22.0 | Mettez dans `TYPETYPE_VERSION` une [version](https://github.com/TypeType-Video/TypeType/releases) qui existe |
| C'est toujours le serveur Kotlin qui tourne | `docker-compose.go.yml` manque dans la commande | Définissez [`COMPOSE_FILE`](#official-env) dans `.env` |
| TypeType demande de créer le premier compte | Compose a créé un volume neuf et vide : autre dossier ou autre nom de projet | Arrêtez la stack, revenez dans le dossier de l'ancienne et démarrez depuis là |
| `unable to find user typetype` | `user:` vient de l'image Kotlin | [Retirez-le](#own-java) |
| `ALLOWED_ORIGINS environment variable must be set` | Le serveur n'a reçu aucun environnement | Vérifiez `environment` dans le service |
| `server stopped` avec `failed to connect` | Le serveur ne joint pas la base de données | Vérifiez `DATABASE_URL`, l'utilisateur, le mot de passe et le réseau |
| Les comptes YouTube sont déconnectés, ou les plugins de compte sont désactivés | Une clé a changé, ou son fichier n'est pas lisible | Voir [Gardez vos secrets lisibles](#own-secrets) |
| `docker exec ... sh` échoue | L'image Go n'a pas de shell | Lisez plutôt les journaux : `docker compose logs typetype-server` |

Toujours bloqué ? [Signalez-le](./reporting-issues) avec les journaux, sans vos secrets.

## Ce qui change {#changes}

| | Serveur Kotlin | Serveur Go |
| --- | --- | --- |
| Image | `typetype-server`, environ 315 Mo | `typetype-server-go`, 30 à 45 Mo |
| Mémoire au repos | Environ 330 Mo | Environ 40 Mo, puis environ 200 Mo en service |
| Healthcheck | `wget` dans un shell | `/ko-app/typetype-server health` |
| Utilisateur dans le conteneur | `typetype` | `65532`, ou celui que vous mettez avec `user:` |

- À son premier démarrage, le serveur Go ajoute les tables dont il a besoin, comme `go_schema_state` et celles des
  plugins. Vos données existantes restent en place.
- Ces réglages appartenaient au serveur Kotlin et n'ont plus d'effet. Vous pouvez les supprimer :
  `YOUTUBE_OPENS_PER_MINUTE`, `YOUTUBE_SESSION_RENEWAL`, `YOUTUBE_LIVE_PROBE`, `YOUTUBE_REQUEST_LOG`,
  `STREAM_PREVIEWS`, `SABR_INITIALIZATION_RANGE`, `EXTRACTOR_SIMULTANEOUS_REQUESTS_PER_HOST` et
  `EXTRACTOR_HTTP_VERSION`.

## Revenir en arrière en urgence {#go-back}

Le serveur Kotlin sait encore lire la base après le passage du serveur Go : vous n'avez pas besoin de la sauvegarde pour
cela. Ne l'utilisez que le temps d'un correctif : il reste en 1.22.0 et ne reçoit plus de mises à jour de sécurité.

- **Avec l'installeur** : relancez-le avec `--server kotlin` au lieu de `--server go`.
- **Fichiers officiels** : retirez `docker-compose.go.yml` de `COMPOSE_FILE` dans `.env`, mettez
  `TYPETYPE_SERVER=kotlin` et `TYPETYPE_SERVER_IMAGE=ghcr.io/typetype-video/typetype-server:1.22.0`, puis lancez
  `docker compose up -d`.
- **Votre propre fichier** : remettez l'ancienne image, `ghcr.io/typetype-video/typetype-server:1.22.0`, et l'ancien
  healthcheck.

Ensuite, [dites-moi ce qui n'a pas marché](./reporting-issues), pour que je puisse le corriger.
