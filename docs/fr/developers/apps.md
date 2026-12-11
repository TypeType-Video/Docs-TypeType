# Applications TV et Android

Les deux applications sont en Kotlin et Jetpack Compose, ne parlent qu'à un serveur TypeType et ne partagent aucun
code entre elles. Elles tournent à partir d'Android 6 (API 23) et se compilent avec le JDK 17 ou plus récent et le
SDK Android, avec `ANDROID_HOME` défini.

## Application TV {#tv}

[TypeType-TV](https://github.com/TypeType-Video/TypeType-TV) est le client Android TV, sous licence GPL-3.0. Elle
utilise Compose foundation seul, avec sa propre gestion du focus, aucun composant Material, et une petite pile de
routes au lieu d'une bibliothèque de navigation.

| Module | Rôle |
| --- | --- |
| `app` | Activité, démarrage et pile des routes |
| `core:data` | Modèles, API, session et réseau |
| `core:playback` | Choix du format, lecteurs SABR et standard |
| `core:ui`, `core:resources` | Thème, composants, aides au focus, textes et images |
| `core:testing` | Substituts partagés par les tests unitaires et instrumentés |
| `feature:*` | Un module par famille d'écrans : connexion, accueil, recherche, bibliothèque, abonnements, réglages, collections, détail, lecteur, mise à jour |
| `player` | La source Media3 pour la lecture SABR |

Les fonctionnalités ne dépendent que de `core:*`, sauf le lecteur, qui utilise aussi l'écran de détail. La
configuration Gradle commune vit dans les plugins de convention de `build-logic`.

```sh
./gradlew testDebugUnitTest :app:compileDebugAndroidTestKotlin lintDebug
./gradlew :app:assembleDebug
```

Les tests d'interface Compose (`connectedDebugAndroidTest`) demandent un émulateur Android TV ; lancez-les sur un
émulateur créé pour l'occasion, en 1080p.

Ce qui façonne le code :

- **Télécommande.** Chaque écran marche avec les flèches, OK et Retour. Chaque rangée, colonne et liste défile
  jusqu'à l'élément qui a le focus, même si elle tient à l'écran aujourd'hui, et chaque élément focalisable dit à
  TalkBack ce qu'il est et ce que fait OK. Avant une version, chaque écran est parcouru avec Bas jusqu'au dernier
  élément et Haut jusqu'au premier.
- **Mémoire.** Les boîtiers donnent à une application environ 128 Mo de tas Java. Les listes se chargent page par
  page, quelques éléments avant la fin, avec des squelettes pendant le chargement. Les tampons média sont plafonnés en
  octets, et SABR demande la même avance de 10 secondes que le lecteur web.
- **Vitesse.** Jugez-la sur une version release sur un vrai boîtier ; une version debug est plusieurs fois plus lente.

## Application Android {#android}

[TypeType-Android](https://github.com/TypeType-Video/TypeType-Android) est le client pour téléphones et tablettes.
Elle utilise Material 3, Media3, Retrofit et OkHttp, Room et DataStore, WorkManager et Hilt.

| Module | Rôle |
| --- | --- |
| `app` | Activité, navigation, push et les entrées depuis les liens |
| `core:model`, `core:data` | Modèles, clients de l'API, dépôts, base locale |
| `core:playback` | Lecteurs, choix du format, lecture en arrière-plan |
| `core:notifications` | Alertes de nouvelles vidéos et de lives, push et vérification locale |
| `core:ui`, `core:resources`, `core:testing` | Composants, textes, substituts partagés |
| `feature:*` | Un module par écran : accueil, recherche, chaîne, lecteur, live, shorts, bibliothèque, réglages et d'autres |
| `player` | La source Media3 pour la lecture SABR |
| `baseline-profile` | Le profil de démarrage livré avec les versions release |

```sh
./gradlew testDebugUnitTest lintDebug :app:assembleDebug
```

Son `CONTRIBUTING.md` liste les vérifications à lancer avant une pull request, y compris les tests instrumentés
(`./gradlew :feature:home:connectedDebugAndroidTest`). Les notifications arrivent par UnifiedPush quand l'instance a
activé le push ; une tâche WorkManager interroge aussi le serveur toutes les 15 minutes, et chaque alerte n'est
montrée qu'une fois.

## Publication {#publication}

Les deux applications se compilent sur GitHub Actions. Un push sur `beta` construit une beta signée, et une release
depuis `main` construit la version stable ; la clé de signature n'est disponible que pour ces deux branches.
L'application Android arrive aux personnes par les releases GitHub et les dépôts F-Droid de TypeType, un par canal.
L'application TV publie son APK avec un fichier de mise à jour qu'elle lit elle-même, pour qu'un boîtier se mette à
jour sans magasin.

## Les deux applications {#both}

- Elles découvrent à l'exécution ce que propose une instance (`/instance`), une fonction peut donc dépendre de la
  version du serveur.
- La connexion avec un code utilise `/auth/device/start` et `/auth/device/token` ; la personne l'approuve sur `/link`.
- Elles signalent ce qui joue à `/sessions/playback/*`, lives compris, pour que les plugins liés à un compte et la vue
  de présence le voient.
- Les textes sont des ressources traduites ; un nouveau texte va dans chaque fichier de langue.
