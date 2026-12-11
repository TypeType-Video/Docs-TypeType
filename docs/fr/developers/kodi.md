# Extension Kodi

[TypeType-Kodi](https://github.com/TypeType-Video/TypeType-Kodi) est une extension vidéo Kodi en Python, pour Kodi 21
(Omega) ou plus récent. Comme les autres applications, elle ne parle qu'à un serveur TypeType.

## Organisation du code {#layout}

| Chemin | Contenu |
| --- | --- |
| `main.py` | Le point d'entrée que Kodi appelle pour chaque écran |
| `resources/lib/typetype/routes.py` | Les écrans : accueil, recherche, abonnements, bibliothèque, chaînes |
| `resources/lib/typetype/client.py`, `session.py` | Appels à l'API, jetons et leur rafraîchissement |
| `resources/lib/typetype/device_login.py` | La connexion avec un code |
| `resources/lib/typetype/streams.py` | Le manifeste que lit Kodi |
| `resources/lib/typetype/player.py`, `presence.py` | Progression, historique et ce qui joue, signalés au serveur |
| `resources/lib/typetype/store.py` | Les réglages et jetons propres à l'extension |
| `tests` | Tests unitaires, avec des substituts des modules de Kodi |
| `tools` | Fichiers de textes et construction du dépôt |

## Comment elle lit {#playback}

Kodi ouvre une seule adresse par vidéo, l'extension donne donc à InputStream Adaptive un manifeste du serveur :
`/sabr/manifest/{videoId}` pour YouTube, et `/streams/manifest?url=` pour Bilibili et NicoNico. Le réglage de qualité
maximale (1080p par défaut) plafonne la résolution demandée, et à résolution égale elle préfère le H.264, que les
petits boîtiers décodent en matériel.

Pendant la lecture, l'extension enregistre la position (`PUT /progress`), ajoute la vidéo à l'historique, et signale
le début, la progression, les pauses, les sauts, la vitesse et l'arrêt à `/sessions/playback/*`, lives compris.

## Connexion {#sign-in}

L'extension demande un code à `/auth/device/start`, l'affiche avec un lien, et interroge `/auth/device/token` jusqu'à
ce que la personne l'approuve sur le web. Sans connexion, la recherche et la navigation marchent, et la bibliothèque
reste vide. L'admin du serveur doit autoriser la connexion avec un code.

## Développer {#develop}

```sh
python3 -m unittest discover -s tests -t .
python3 tools/strings.py
python3 tools/build.py
```

`tools/strings.py` écrit les fichiers de textes anglais et français depuis une seule table ; un nouveau texte va là.
`tools/build.py` écrit `dist/` : le zip de l'extension, le zip de l'extension de dépôt, `addons.xml` et les sommes de
contrôle que vérifie Kodi. La CI les lance sur Woodpecker et vérifie que les fichiers de textes sont à jour. Un push
sur `main` publie le dépôt depuis lequel Kodi installe, sur GitHub Pages.

Pour essayer un changement, zippez le dossier de l'extension et utilisez **Installer depuis un fichier zip** dans un
profil Kodi réservé aux tests.
