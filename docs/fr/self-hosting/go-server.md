# Serveur Go

TypeType Server est écrit en Go : [TypeType-Server](https://github.com/TypeType-Video/TypeType-Server).
Toutes les nouvelles installations l'utilisent.

Il remplace le serveur Kotlin, qui est [archivé](https://github.com/TypeType-Video/TypeType-Server-Kotlin) : la 1.22.0 est
la dernière version Kotlin, et elle ne reçoit plus aucune mise à jour, correctifs de sécurité compris. Le serveur Go
répond à la même API avec la même base de données, les mêmes réglages et les mêmes secrets : l'application web et les
applications Android et TV fonctionnent avec lui sans rien changer.

## Avant de commencer {#requirements}

| Ressource | Quantité |
| --- | --- |
| Mémoire | Environ 200 Mo |
| Disque | 30 à 45 Mo pour l'image |

## Encore sur le serveur Kotlin ? {#install}

Changez maintenant : [Migrer vers le serveur Go](./migrate-to-go) explique chaque cas étape par étape, avec
l'installeur, avec les fichiers Compose officiels ou avec votre propre fichier.

## Bon à savoir {#differences}

- Les journaux du serveur vont dans la sortie du conteneur (`docker compose logs typetype-server`), pas dans des fichiers.
- L'image contient un seul programme et pas de shell. `docker exec` avec `sh`, `wget` ou `curl` n'y fonctionne pas.
- Le healthcheck est `["CMD", "/ko-app/typetype-server", "health"]`. De l'extérieur, utilisez `GET /health` sur le port
  8080.
