# Écrire une intégration client

Une intégration client est une application qui parle à un serveur TypeType, comme les applications officielles. Cette
page suit l'[extension Kodi](https://github.com/TypeType-Video/TypeType-Kodi) : connexion par code, appels à l'API,
lecture, et position gardée sur le serveur. Les mêmes étapes valent pour n'importe quel lecteur ou media center.

## 1. Trouver l'API {#instance}

Demandez seulement l'adresse du serveur au spectateur. Essayez `https://<adresse>/api/instance`, puis
`https://<adresse>/instance` : la première qui répond avec `"apiVersion": 1` donne la base de l'API. Chaque chemin
ci-dessous est relatif à elle.

Derrière le conteneur web, la façon normale de publier une instance, la base est toujours `/api`. L'adresse sans
`/api` ne sert qu'à un client qui appelle directement le port du serveur, comme `http://localhost:8080`. Le serveur y
répond avec et sans le préfixe : un client qui utilise toujours `/api` marche donc dans les deux cas.

## 2. Se connecter avec un code {#device-code}

Taper un mot de passe à la télécommande est pénible, l'extension utilise donc un code :

```text
POST auth/device/start   {"deviceName": "Kodi (salon)"}
-> {"deviceCode": "...", "userCode": "ABCD-EFGH", "expiresIn": 600, "interval": 2}
```

Affichez `userCode` et la page `<instance>/link`, où une personne connectée le saisit. Puis interrogez toutes les
`interval` secondes :

```text
POST auth/device/token   {"deviceCode": "..."}
```

| Réponse | Sens |
| --- | --- |
| `200 {"accessToken": ...}` | Approuvé. Le jeton de renouvellement arrive dans le cookie `refresh_token`. |
| `400 authorization_pending`, `authorization_scanned` | Continuez à interroger. |
| `400 slow_down` | Interrogez une seconde plus lentement. |
| `400 access_denied` | La personne a refusé. |
| `400 expired_token` | Le code a expiré ; recommencez. |
| `403 device_login_disabled` | L'administrateur a désactivé la connexion par code. |

Gardez les deux jetons là où seule votre application peut les lire. Envoyez `Authorization: Bearer <accessToken>` ;
sur un `401`, appelez `POST auth/refresh` avec `{"token": "<jeton de renouvellement>"}`, gardez le nouveau jeton d'accès
et le nouveau cookie `refresh_token`, et réessayez une fois. `POST auth/logout` avec le cookie termine la session.

## 3. Lister des vidéos {#lists}

| Menu | Appel |
| --- | --- |
| Abonnements | `GET subscriptions/feed?limit=24&cursor=` -> `videos`, `nextpage` |
| Accueil | `GET recommendations/home?service=&limit=24&cursor=` -> `items`, `nextCursor`, `hasMore` |
| Tendances | `GET trending?service=` |
| Historique | `GET history?limit=60&offset=` |
| À regarder plus tard, favoris | `GET watch-later`, `GET favorites` |
| Playlists | `GET playlists`, puis `GET playlists/{id}` |
| Recherche | `GET search?q=&service=&nextpage=` -> `items`, `channels`, `nextpage` |
| Chaîne | `POST channel/page` avec `{"url": ..., "nextpage": ...}` |
| Services | `GET services` |

`services` liste les services intégrés (YouTube `0`, Bilibili `5`, NicoNico `6`) et chaque service de plugin en
service, à partir de l'id `1000`, avec `"kind": "plugin"`, ses `capabilities` et s'il est `available`. Passez son `id`
comme `service` pour y chercher ou le parcourir. Les liens d'images qui commencent par `/` sont relatifs à la base de
l'API.

## 4. Lire {#playback}

Kodi lit une adresse par vidéo avec InputStream Adaptive, l'extension en choisit donc une par service :

| Service | Adresse |
| --- | --- |
| YouTube | `sabr/manifest/{videoId}?videoItag=&audioItag=`, un MPD statique sur une session SABR |
| Bilibili | `streams/manifest?url=`, un MPD statique sur les flux directs |
| NicoNico | `streams/manifest?url=&format=hls`, un master HLS unique sur ses playlists séparées |
| Plugin | `hlsUrl` de `streams/plugin?url=`, un lien signé de l'instance |

Pour YouTube, lisez d'abord les formats de `streams/youtube/sabr?url=` et choisissez vous-même les itags : par défaut
le serveur prend la vidéo la plus haute, qui peut être du VP9 en 4K. L'extension prend la plus haute sous un plafond
que règle le spectateur, H.264 d'abord à hauteur égale, et l'audio AAC. Envoyez le jeton d'accès sur les requêtes de
manifeste et de segments.

## 5. Garder la position {#progress}

- Avant de lire, `GET progress/{url}` (le lien de la vidéo, encodé en pourcentage comme un seul segment de chemin) donne
  la position enregistrée, ou `404`. Proposez de reprendre ou de recommencer.
- Au début de la lecture, `POST history` avec le titre, la miniature, la durée et la chaîne de la vidéo, et `progress`
  en secondes.
- Pendant la lecture et à l'arrêt, `PUT progress?url=` avec `{"position": <millisecondes>}`. L'extension enregistre
  toutes les 10 secondes.
- Sautez les deux quand `GET settings` du compte contient `disableWatchHistory`.

## 6. Afficher les erreurs {#errors}

Chaque corps d'erreur a un `code`. Quand un plugin a répondu, il a aussi `plugin.name` : affichez le message qui le
nomme, comme indiqué dans [Erreurs](/fr/developers/plugins/errors), pour que le spectateur sache que la faute vient du
plugin ou de son site.

## Vérifier {#check}

L'extension garde à part la logique qui n'a pas besoin de Kodi (client de l'API, connexion, choix du flux) et la teste
avec des faux :

```sh
python3 -m unittest discover -s tests -t .
python3 tools/build.py
```

`tools/build.py` écrit le zip de l'extension et un dépôt Kodi (`addons.xml`, sommes de contrôle) dans `dist/`.

Pour publier une intégration, ouvrez une pull request sur
[TypeType-Plugins](https://github.com/TypeType-Video/TypeType-Plugins) qui ajoute un fichier dans `integrations/` :
voir [Publication](/fr/developers/plugins/publishing#integrations).
