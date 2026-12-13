# Serveur Go (bêta)

TypeType Server tourne en Go : [TypeType-Server](https://github.com/TypeType-Video/TypeType-Server).
Les nouvelles installations l'utilisent par défaut ; il est en bêta. Il répond à la même API avec la même base de données,
les mêmes réglages et les mêmes secrets que le serveur Kotlin : l'application web et les applications
Android et TV fonctionnent avec lui sans rien changer. Les installations faites avant qu'il devienne le
serveur par défaut gardent le serveur Kotlin jusqu'à ce que vous changiez.

## Avant de commencer {#requirements}

| Ressource | Quantité |
| --- | --- |
| Mémoire | Environ 200 Mo |
| Disque | Environ 30 Mo pour l'image |

Ce qui change sur votre stack : le conteneur `typetype-server` utilise l'image Go. À son premier
démarrage, il ajoute une table, `go_schema_state`, à la base de données et laisse tout le reste tel quel.

Sauvegardez d'abord la base de données ([Sauvegardes](./maintenance#database)) si l'instance est utilisée.

## Passer une ancienne installation au serveur Go {#install}

Si votre instance tourne encore avec le serveur Kotlin, je vous conseille de commencer la migration dès
maintenant : le serveur Go est plus rapide, et vos retours aident à le terminer.

```sh
curl -fsSL https://raw.githubusercontent.com/TypeType-Video/TypeType/main/scripts/install-stack.sh | bash -s -- --server go
```

L'installeur garde ce choix lors des mises à jour suivantes. Le serveur Go suit `--version` et `--rc`
comme les autres images. Ses images portent la version de TypeType depuis la 1.21.0 : une stack fixée sur
une version plus ancienne garde le serveur Kotlin. Avec `--beta`, il suit ses images beta.

## Utiliser le serveur Kotlin {#switch-back}

```sh
curl -fsSL https://raw.githubusercontent.com/TypeType-Video/TypeType/main/scripts/install-stack.sh | bash -s -- --server kotlin
```

Cela marche pour une nouvelle installation comme pour une installation existante, et l'installeur garde
ce choix lors des mises à jour suivantes. Ce que le serveur Go a écrit reste lisible par le serveur Kotlin.

## À la main {#install-by-hand}

Ajoutez `docker-compose.go.yml` aux fichiers Compose que vous utilisez déjà :

```sh
docker compose -f docker-compose.yml -f docker-compose.go.yml --env-file .env up -d typetype-server
```

## Bon à savoir {#differences}

- Les journaux du serveur vont dans la sortie du conteneur (`docker compose logs typetype-server`), pas dans des fichiers.
