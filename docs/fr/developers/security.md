# Sécurité et vie privée

Ce que chaque composant garde et ce qu'il envoie. Un changement qui ajoute un nouveau type de donnée stockée ou une
nouvelle requête sortante doit mettre cette page à jour. [Limites de sécurité](/fr/self-hosting/security) couvre le
même terrain pour les admins : quels ports exposer et quels secrets garder.

## Serveur {#server}

Le serveur est le seul composant qui détient des données personnelles. Il les garde dans PostgreSQL :

| Données | Notes |
| --- | --- |
| Comptes | Nom, e-mail s'il est donné, hachage Argon2id du mot de passe, avatar, réglages |
| Sessions de connexion | Le SHA-256 de chaque jeton de rafraîchissement, jamais le jeton lui-même ; les jetons d'accès sont signés avec `JWT_SECRET` |
| Bibliothèque | Abonnements et groupes, historique, progression, playlists, favoris, à regarder plus tard, historique de recherche |
| Filtres | Chaînes, vidéos et mots-clés bloqués, listes d'autorisation, réglages famille et focus |
| Notifications | État de lecture, appareils push (leur adresse et leurs clés), ce qui a déjà été envoyé |
| Recommandations | Retours et réglages, quand la personne les utilise |
| Services reliés | Sessions YouTube, Bilibili et Twitch, chiffrées en AES-GCM |
| Plugins | Plugins installés et, pour les plugins liés à un compte, les réglages et secrets de chaque personne, chiffrés avec `PLUGIN_SECRET_ENCRYPTION_KEY` |
| Rapports de bug | Ce que la personne a écrit et le contexte joint par l'application |

Certains états n'atteignent jamais la base : les sessions SABR et les caches vivent dans Dragonfly et expirent, et
les sessions de lecture derrière la présence (`/sessions/playback/*`) restent en mémoire.

Le serveur n'écrit aucun journal d'accès. Une erreur journalise son identifiant de requête et son chemin, pas la
personne ni son adresse.

### Ce qu'il envoie {#server-outgoing}

- À YouTube, Bilibili et NicoNico : les requêtes nécessaires pour extraire et lire ce qu'une personne a demandé,
  depuis l'adresse du serveur, jamais celle du spectateur. Les médias passent par les routes `/media/` et SABR du
  serveur.
- À Token, Live, au Downloader et au Recommender : ce dont chacun a besoin pour une tâche, sur le réseau interne. Le
  Recommender reçoit l'historique utile pour une page d'accueil et le garde quelques minutes.
- Aux services de push : une notification chiffrée (RFC 8291) pour chaque appareil qu'une personne a enregistré.
- Depuis les plugins : seulement les requêtes que déclare le manifeste d'un plugin, vers des hôtes approuvés par
  l'admin, jamais vers des adresses privées. Un plugin lié à un compte ne reçoit ce que regarde la personne qu'après
  qu'elle l'a activé, et ses données sont supprimées quand elle le désactive. Voir
  [Plugins liés à un compte](/fr/developers/plugins/account-plugins).

## Token, Live et Downloader {#services}

- **Token** fabrique les PO tokens, décode le lecteur YouTube et prépare les sessions SABR. Il reçoit du serveur des
  identifiants de vidéo, pas qui les a demandés.
- **Live** parle à Twitch pour le serveur. Le compte Twitch qu'une personne relie est stocké, chiffré, par le
  serveur, qui ne transmet son jeton à Live qu'avec les requêtes faites pour ce compte.
- **Downloader** garde ses tâches et les fichiers terminés jusqu'à leur suppression ou leur nettoyage. Il ne
  télécharge que les flux que le serveur lui donne.

## Clients {#clients}

L'application web, les applications Android, TV, iOS et tvOS, et l'extension Kodi ne parlent qu'au serveur. Elles
gardent l'adresse du serveur, les jetons de connexion, les réglages locaux de la personne et des caches de ce
qu'elles ont affiché. Aucune ne contient de mesure d'audience ni de rapporteur de plantage. Un rapport de bug ne part
que quand la personne l'envoie, et va à sa propre instance.

## Règles pour le code {#rules}

- Ne jamais journaliser de jetons, cookies, mots de passe, secrets, adresses e-mail ou adresses IP.
- Un secret se lit dans `NOM` ou dans un fichier indiqué par `NOM_FILE`, jamais dans une option de ligne de commande.
- Une nouvelle requête sortante passe par le serveur, depuis son adresse. Les clients n'appellent jamais un site
  tiers.
- Un nouveau champ stocké est supprimé avec le compte, et figure dans l'export du compte quand il appartient à la
  personne.
