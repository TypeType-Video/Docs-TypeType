# Développeurs

Cette section s'adresse à celles et ceux qui modifient TypeType ou construisent dessus : le serveur, les applications,
le moteur de lecture et les plugins. Pour faire tourner une instance, voir [Auto-hébergement](/fr/self-hosting/introduction) ;
pour regarder des vidéos, le [Guide utilisateur](/fr/guide/).

## Les composants {#components}

| Composant | Dépôt | Langage | Rôle |
| --- | --- | --- | --- |
| Serveur | [TypeType-Server-Go](https://github.com/TypeType-Video/TypeType-Server-Go) | Go | API, extraction, sessions de lecture, comptes, plugins |
| Token | [TypeType-Token](https://github.com/TypeType-Video/TypeType-Token) | TypeScript (Bun) | Jetons PO YouTube, décodage du lecteur, métadonnées des sessions SABR |
| Application web | [TypeType-Frontend](https://github.com/TypeType-Video/TypeType-Frontend) | TypeScript (React) | Le site, son lecteur, la console d'administration |
| Lecteur | [TypeType-Player](https://github.com/TypeType-Video/TypeType-Player) | TypeScript | `@typetype/mse`, le moteur de lecture SABR de l'application web |
| Application TV | [TypeType-TV](https://github.com/TypeType-Video/TypeType-TV) | Kotlin | Client Android TV |
| Application Android | [TypeType-Android](https://github.com/TypeType-Video/TypeType-Android) | Kotlin | Client pour téléphone et tablette |
| Live | [TypeType-Live](https://github.com/TypeType-Video/TypeType-Live) | Go | Streams et chat Twitch |
| Extension Kodi | [TypeType-Kodi](https://github.com/TypeType-Video/TypeType-Kodi) | Python | Client Kodi |
| Plugins | [TypeType-Plugins](https://github.com/TypeType-Video/TypeType-Plugins) | Index TOML | La liste des plugins qu'un serveur peut installer |

Le serveur Kotlin, [TypeType-Server](https://github.com/TypeType-Video/TypeType-Server), fait encore tourner des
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

## Pour aller plus loin {#next}

- [Serveur](/fr/developers/server), [Application web](/fr/developers/frontend), [Lecteur](/fr/developers/player),
  [Applications TV et Android](/fr/developers/apps), [Live et Token](/fr/developers/live-and-token).
- [Plugins](/fr/developers/plugins/) : ajouter un service au serveur, ou un nouveau client.
- [Contribuer](/fr/developers/contributing) : branches, commits, pull requests et versions.
