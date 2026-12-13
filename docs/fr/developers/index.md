# Développeurs

Cette section s'adresse à celles et ceux qui modifient TypeType ou construisent dessus : le serveur, les applications,
le moteur de lecture et les plugins. Pour faire tourner une instance, voir [Auto-hébergement](/fr/self-hosting/introduction) ;
pour regarder des vidéos, le [Guide utilisateur](/fr/guide/).

## Les composants {#components}

| Composant | Dépôt | Langage | Rôle |
| --- | --- | --- | --- |
| Serveur | [TypeType-Server](https://github.com/TypeType-Video/TypeType-Server) | Go | API, extraction, sessions de lecture, comptes, plugins |
| Token | [TypeType-Token](https://github.com/TypeType-Video/TypeType-Token) | TypeScript (Bun) | Jetons PO YouTube, décodage du lecteur, métadonnées des sessions SABR |
| Application web | [TypeType-Frontend](https://github.com/TypeType-Video/TypeType-Frontend) | TypeScript (React) | Le site, son lecteur, la console d'administration |
| Lecteur | [TypeType-Player](https://github.com/TypeType-Video/TypeType-Player) | TypeScript | `@typetype/mse`, le moteur de lecture SABR de l'application web |
| Application TV | [TypeType-TV](https://github.com/TypeType-Video/TypeType-TV) | Kotlin | Client Android TV |
| Application Android | [TypeType-Android](https://github.com/TypeType-Video/TypeType-Android) | Kotlin | Client pour téléphone et tablette |
| Live | [TypeType-Live](https://github.com/TypeType-Video/TypeType-Live) | Go | Streams et chat Twitch |
| Extension Kodi | [TypeType-Kodi](https://github.com/TypeType-Video/TypeType-Kodi) | Python | Client Kodi |
| Application iOS | [TypeType-IOS](https://github.com/TypeType-Video/TypeType-IOS) | Swift | Client iPhone et iPad |
| Application tvOS | [TypeType-tvOS](https://github.com/TypeType-Video/TypeType-tvOS) | Swift | Client Apple TV |
| Downloader | [TypeType-Downloader](https://github.com/TypeType-Video/TypeType-Downloader) | Go | Tâches de téléchargement, assemblage, stockage |
| Recommender | [TypeType-Recommender](https://github.com/TypeType-Video/TypeType-Recommender) | Python | Ordre optionnel de l'accueil, expérimental |
| Signals | [TypeType-Signals](https://github.com/TypeType-Video/TypeType-Signals) | Recherche | Études pour les recommandations, pas un service |
| Stack | [TypeType](https://github.com/TypeType-Video/TypeType) | Compose, shell | Les fichiers Compose, l'installateur et le script de release |
| Plugins | [TypeType-Plugins](https://github.com/TypeType-Video/TypeType-Plugins) | Index TOML | La liste des plugins qu'un serveur peut installer |

Le serveur Kotlin, [TypeType-Server-Kotlin](https://github.com/TypeType-Video/TypeType-Server-Kotlin), fait encore tourner des
installations plus anciennes. Le serveur Go répond à la même API avec la même base de données, donc chaque client
fonctionne avec les deux ; le nouveau travail se fait en Go.

## Comment ils communiquent {#how-they-talk}

```mermaid
flowchart LR
    W[Application web] -->|/api| S[Serveur]
    TV[TV, Android, Kodi] -->|/api| S
    S --> P[(PostgreSQL)]
    S --> D[(Dragonfly)]
    S -->|jetons, décodage| T[Token]
    S -->|Twitch| L[Live]
    S -->|WebAssembly| X[Plugins]
    S -->|tâches| DL[Downloader]
    S -.->|optionnel| R[Recommender]
    S -->|extraction, médias| Y[YouTube, Bilibili, NicoNico]
```

Les clients ne parlent qu'au serveur, jamais à YouTube ni à un autre site. Le serveur garde les comptes et les
réglages dans PostgreSQL, et l'état de courte durée (sessions SABR, caches, codes de connexion) dans Dragonfly.

## Une lecture YouTube {#youtube-playback}

1. Le client demande la vidéo à `/streams/youtube/sabr?url=` : titre, formats et leurs itags.
2. Le serveur obtient les métadonnées de session et un jeton PO auprès de Token, puis ouvre une session SABR avec
   YouTube.
3. L'application web la lit avec `@typetype/mse`, l'application TV avec sa propre source SABR Media3. Les deux
   récupèrent les segments d'initialisation et de média des itags choisis auprès du serveur, qui les relaie depuis
   YouTube.
4. Les lecteurs qui n'ouvrent qu'une adresse, comme Kodi, utilisent `/sabr/manifest/{videoId}` : un MPD statique sur la
   même session.

[Lecture et téléchargements](/fr/project/playback) décrit en détail la session, les tampons et la reprise après erreur.

## Une lecture Bilibili ou NicoNico {#provider-playback}

Le serveur extrait les flux directs et les renvoie par des liens `/media/` qu'il relaie, si bien que l'adresse du
spectateur n'atteint jamais le site. Les applications web et TV lisent ensemble les pistes vidéo et audio. Kodi utilise
`/streams/manifest?url=` : un MPD statique sur les flux directs, ou avec `format=hls` un master HLS unique sur les
playlists séparées de NicoNico.

## Comptes et synchronisation {#accounts}

Chaque client se connecte au même serveur, avec un mot de passe, OIDC, ou un code saisi depuis un autre appareil
connecté (`/auth/device/start`, puis `/link?code=` sur le web). Historique, progression, abonnements, playlists et
réglages vivent sur le serveur : une vidéo commencée sur la TV reprend sur le web. Un client enregistre sa position avec
`PUT /progress?url=` et son historique avec `POST /history`.

## Glossaire {#glossary}

| Terme | Sens |
| --- | --- |
| SABR | Le protocole de streaming de YouTube : le lecteur demande le morceau suivant avec l'état de sa mémoire tampon, au lieu d'adresses de segments fixes. |
| Session SABR | Ce que le serveur garde par lecture (`/sabr/playback/*`) : la vidéo, ses formats, la position et l'état de lecture renvoyé par YouTube. |
| PO token | Jeton Proof of Origin que YouTube demande à chaque lecture. Token le fabrique ; le serveur le joint. |
| Attestation | La vérification que fait YouTube pour délivrer des PO tokens. Quand elle échoue, YouTube sert de courts aperçus ou refuse la vidéo. |
| itag | Le numéro que YouTube donne à chaque format (résolution, codec, audio ou vidéo). |
| Code d'appareil | La connexion sur une TV ou Kodi avec un code approuvé depuis un téléphone ou un ordinateur connecté. |
| Plugin | Un module WebAssembly que le serveur exécute pour ajouter un service ou agir pour un compte ; il ne tourne jamais dans un client. |
| Plugin lié à un compte | Un plugin qui reçoit ce que regarde une personne, après qu'elle l'a activé et relié avec un secret. |
| RC | Release candidate : la prochaine version, publiée pour être testée avant de devenir une release. |

## Pour aller plus loin {#next}

- [Démarrer](/fr/developers/getting-started) : toute la stack sur votre machine.
- [Serveur](/fr/developers/server), [Référence de l'API](/fr/developers/api), [Application web](/fr/developers/frontend),
  [Lecteur](/fr/developers/player), [Live et Token](/fr/developers/live-and-token),
  [Downloader, Recommender et Signals](/fr/developers/services).
- [Applications TV et Android](/fr/developers/apps), [Applications iOS et tvOS](/fr/developers/apple),
  [Extension Kodi](/fr/developers/kodi).
- [Plugins](/fr/developers/plugins/) : ajouter un service au serveur, agir pour un compte, ou écrire un nouveau client.
- [Contribuer](/fr/developers/contributing) : branches, commits, CI, pull requests et versions.
- [Sécurité et vie privée](/fr/developers/security) : ce que chaque composant garde et envoie.
