# Downloader, Recommender et Signals

Trois autres dépôts entourent le serveur. Les clients ne les appellent jamais directement.

## Downloader {#downloader}

[TypeType-Downloader](https://github.com/TypeType-Video/TypeType-Downloader) fait les téléchargements que le serveur
lui demande. Il reçoit une tâche avec les flux que le serveur a déjà choisis, les télécharge par requêtes HTTP de
plages en parallèle (ou par segments SABR pour YouTube), assemble audio et vidéo sans réencoder, et range le fichier
sur le disque local ou dans un stockage compatible S3 comme Garage. Il est écrit en Go, avec libavformat par cgo, et
garde ses tâches dans PostgreSQL.

| Méthode | Chemin | Rôle |
| --- | --- | --- |
| `POST` | `/jobs` | Créer une tâche |
| `GET` | `/jobs/{id}` | État et progression : `queued`, `running`, `done` ou `failed` |
| `GET` | `/jobs/{id}/events` | Les mêmes mises à jour en server-sent events |
| `GET` | `/jobs/{id}/artifact` | Le fichier terminé |
| `POST` | `/jobs/{id}/cancel` | Annuler une tâche en attente ou en cours |
| `DELETE` | `/jobs/{id}` | Supprimer une tâche terminée et son fichier |

Le serveur le joint par `DOWNLOADER_SERVICE_URL` et le relaie aux applications sous `/downloader/...` ; l'extraction
reste dans le serveur.

```sh
gofmt -w cmd internal
go test ./...
go build ./...
```

Il faut Go, une chaîne de compilation C et les bibliothèques de développement libavformat, libavcodec et libavutil.
Son `docker compose up -d --build` le lance avec sa base et son stockage pour travailler en local.

## Recommender {#recommender}

[TypeType-Recommender](https://github.com/TypeType-Video/TypeType-Recommender) est un service Python optionnel et
expérimental qui ordonne la page d'accueil. Le serveur lui envoie ce qu'il faut pour une page et garde toutes les
décisions sur les données : il récupère les vidéos et applique les blocages et les filtres familiaux à ce qui revient.
Le recommender choisit seulement l'ordre et les rangées, et explique chaque rangée.

- Il demande PostgreSQL avec `pgvector` et environ 2 Go de mémoire ; son modèle de langue (environ 1 Go) se
  télécharge au premier démarrage.
- Un nouvel algorithme est un fichier dans `recommender/algorithms/`. Il dit ce qu'il lit, expose chaque réglage et
  explique chaque rangée qu'il produit.
- `docker compose up -d --build` le lance sur le port 8190 ; `uv run pytest` lance les tests avec un substitut du
  modèle.

[Recommender](/fr/self-hosting/recommender) explique comment un admin l'active.

## Signals {#signals}

[TypeType-Signals](https://github.com/TypeType-Video/TypeType-Signals) est un dépôt de recherche, pas un service. Il
étudie ce qui rend une recommandation utile et écrit chaque résultat sous forme d'exemple concret. Un résultat qui
tient face à l'évaluateur hors ligne du serveur devient du code dans le serveur ou un service à part. Rien dedans ne
choisit ce que voit une personne sur TypeType, et les données étudiées n'en sortent jamais.
