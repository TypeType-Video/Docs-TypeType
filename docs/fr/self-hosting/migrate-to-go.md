# Migrer vers le serveur Go

Cette page passe une instance qui tourne encore avec le serveur Kotlin au [serveur Go](./go-server). Le serveur Go
répond à la même API avec la même base de données, les mêmes réglages et les mêmes secrets : comptes, bibliothèques
et sessions de connexion restent tels quels, et chaque application continue de marcher sans changement.

<div class="tt-diagram" tabindex="0">
<!--@include: @/diagrams/fr/05-migrate-to-go.svg-->
</div>

## Vérifier ce qui tourne {#check}

```sh
docker compose ps --format '{{.Service}} {{.Image}}' typetype-server
```

Une image nommée `typetype-server-go` veut dire que l'instance tourne déjà avec le serveur Go, et qu'il n'y a rien à
faire. Une image nommée `typetype-server` est le serveur Kotlin.

Le serveur Go porte la version TypeType à partir de 1.21.0. Une stack figée sur une version plus ancienne avec
`TYPETYPE_VERSION` passe d'abord en 1.21.0 ou plus ([Mises à jour](./maintenance#updating)).

## 1. Sauvegarder {#backup}

Sauvegardez la base de données avant le changement, comme dans [Sauvegardes](./maintenance#database). Le serveur Go
n'ajoute qu'une table, `go_schema_state`, mais une sauvegarde permet de revenir exactement à l'état d'avant.

## 2. Changer {#switch}

```sh
curl -fsSL https://raw.githubusercontent.com/TypeType-Video/TypeType/main/scripts/install-stack.sh | bash -s -- --server go
```

L'installateur ajoute `docker-compose.go.yml` à vos fichiers Compose, crée le secret qui chiffre les données des
plugins liés à un compte, et redémarre le serveur. Il garde ce choix lors des mises à jour suivantes, avec
`--version`, `--rc` comme `--beta`.

À la main, ajoutez le fichier aux fichiers Compose que vous utilisez déjà :

```sh
docker compose -f docker-compose.yml -f docker-compose.go.yml --env-file .env up -d typetype-server
```

## 3. Vérifier {#verify}

- `docker compose ps typetype-server` montre le serveur en bonne santé.
- L'application web s'ouvre, et vous êtes toujours connecté.
- Une vidéo se lit, et votre historique et vos abonnements sont là.
- La console d'administration montre les mêmes utilisateurs et réglages.

## Ce qui change {#changes}

- Les journaux vont dans la sortie du conteneur : `docker compose logs typetype-server`. Le serveur Kotlin écrivait
  des fichiers.
- Le serveur a besoin d'environ 200 Mo de mémoire, bien moins que le serveur Java.
- Les réglages que seul le serveur Kotlin lisait, comme ses options de mémoire Java, n'ont plus d'effet.

## Revenir en arrière {#go-back}

```sh
curl -fsSL https://raw.githubusercontent.com/TypeType-Video/TypeType/main/scripts/install-stack.sh | bash -s -- --server kotlin
```

Ce que le serveur Go a écrit reste lisible par le serveur Kotlin. Si quelque chose s'est mal passé, restaurez la
sauvegarde de l'étape 1 et [signalez-le](./reporting-issues).
