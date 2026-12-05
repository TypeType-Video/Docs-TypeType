# Applications TV et Android

Les deux applications sont en Kotlin et Jetpack Compose, ne parlent qu'à un serveur TypeType et ne partagent aucun
code entre elles.

## Application TV {#tv}

[TypeType-TV](https://github.com/TypeType-Video/TypeType-TV) est le client Android TV, sous licence GPL-3.0.

| Module | Rôle |
| --- | --- |
| `app` | Activité, démarrage et pile des routes |
| `core:data` | Modèles, API, session et réseau |
| `core:playback` | Choix des formats, lecteurs SABR et standard |
| `core:ui`, `core:resources` | Thème, composants, textes et images |
| `feature:*` | Un module par famille d'écrans : accueil, recherche, bibliothèque, réglages, collections, détail, lecteur, connexion |
| `player` | La source Media3 de la lecture SABR |

```sh
./gradlew testDebugUnitTest :app:assembleDebug
```

Il faut JDK 17 ou plus récent et le SDK Android, avec `ANDROID_HOME` défini.

Ce qui façonne le code :

- **La télécommande.** Chaque écran fonctionne avec les flèches, OK et Retour. Chaque liste défile jusqu'à l'élément qui
  a le focus, et chaque élément focalisable dit à TalkBack ce qu'il est et ce que fait OK.
- **La mémoire.** Les box donnent environ 128 Mo de tas Java à une application. Les listes se chargent page par page,
  quelques éléments avant la fin, et les tampons média sont plafonnés en octets.
- **La vitesse.** Jugez-la sur une version release, sur une vraie box ; une version debug est plusieurs fois plus lente.

## Application Android {#android}

[TypeType-Android](https://github.com/TypeType-Video/TypeType-Android) est le client pour téléphone et tablette. Il
utilise Material 3, Media3, Retrofit et OkHttp, Room et DataStore, WorkManager et Hilt, et tourne à partir d'Android 6
(API 23).

```sh
./gradlew :app:assembleDebug
```

Son `CONTRIBUTING.md` décrit les modules et les vérifications à lancer avant une pull request, dont les tests
instrumentés (`./gradlew :feature:home:connectedDebugAndroidTest`).

## Les deux applications {#both}

- Elles découvrent à l'exécution ce qu'offre une instance (`/instance`), une fonctionnalité peut donc dépendre de la
  version du serveur.
- La connexion par code utilise `/auth/device/start` et `/auth/device/token` ; la personne l'approuve sur `/link`.
- Les textes sont des ressources traduites ; un nouveau texte va dans chaque fichier de langue.
