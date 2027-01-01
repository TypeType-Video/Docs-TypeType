# Plugins

Un plugin ajoute quelque chose à TypeType sans en modifier le code. Il en existe deux sortes.

| Sorte | Tourne sur | Exemple | Installé par |
| --- | --- | --- | --- |
| Plugin serveur | Le serveur, dans un bac à sable WebAssembly | [PeerTube](https://github.com/TypeType-Video/TypeType-Plugin-PeerTube) | L'administrateur de l'instance, depuis la console |
| Intégration client | Une autre application | [Extension Kodi](https://github.com/TypeType-Video/TypeType-Kodi) | Chaque spectateur, dans cette application |

Un plugin serveur ajoute un **service** : sa recherche, ses vidéos, ses chaînes, ses commentaires et sa page tendances
apparaissent d'un coup dans les applications web, TV, Android et Kodi, sans mise à jour des applications. Un plugin serveur peut aussi être **lié aux comptes** :
chaque personne l'active pour elle-même, et il agit pour elle sur un autre site avec ce qu'elle regarde
([Plugins liés à un compte](/fr/developers/plugins/account-plugins)). Une intégration client est une application à part entière qui parle à l'API TypeType, comme les applications officielles.

## Commencer avec votre agent IA {#ai-agent}

Dans le catalogue de plugins de votre instance, choisissez votre agent pour obtenir une commande qui crée un projet
de plugin à partir du modèle, avec les instructions que lit votre agent. Vous pouvez aussi la lancer vous-même :

```sh
curl -fsSL https://raw.githubusercontent.com/TypeType-Video/TypeType-Plugin-Template/main/install.sh | sh -s -- claude
```

Remplacez `claude` par `codex`, `opencode`, `gemini`, `cursor` ou `copilot` pour un autre agent.

## Officiels et communautaires {#tiers}

L'index [TypeType-Plugins](https://github.com/TypeType-Video/TypeType-Plugins) liste les deux :

- Les plugins **officiels** sont maintenus dans des dépôts TypeType-Video. La source officielle est active par défaut.
- Les plugins **communautaires** viennent d'autres auteurs. Leur source reste désactivée tant qu'un administrateur ne
  l'active pas en acceptant un avertissement. Chacun doit être public, sous licence libre, et construit par sa propre CI
  avec une attestation de build qui relie le `.wasm` à son commit source ; personne ne relit leur code.

## Modèle de sécurité {#security}

Un plugin serveur ne peut nuire ni au serveur ni à ses utilisateurs, même si son auteur le veut :

- **Bac à sable.** Il tourne en WebAssembly ([Extism](https://extism.org/)). WASI est présent pour les langages qui en
  ont besoin, sans dossier ni socket : pas de système de fichiers, pas de réseau à lui. Chaque appel a une limite de
  temps, une limite de mémoire et un budget de requêtes.
- **Réseau.** Sa seule sortie est la fonction `tt_http_fetch` de l'hôte, limitée aux hôtes que déclare son manifeste et
  qu'a approuvés l'administrateur. Un plugin lié aux comptes peut aussi garder un WebSocket
  ouvert vers les hôtes qu'il déclare pour cela. Les adresses privées et locales sont refusées, redirections comprises,
  sauf l'adresse d'un service que l'administrateur a saisie et approuvée pour ce plugin.
  L'appareil du spectateur ne contacte jamais le site : images et vidéos passent par des liens signés de l'instance.
- **Données.** Il ne voit jamais les comptes, l'historique, les cookies ni les jetons. Il reçoit la requête (une
  recherche, un lien, une page) et les réglages que lui a donnés l'administrateur, et garde de petites valeurs dans son
  propre stockage. Un plugin lié aux comptes reçoit en plus, pour chaque personne qui l'a activé, ce qu'elle a
  accepté (ce qu'elle regarde, et son historique s'il le demande) et les champs qu'elle a remplis, sous un identifiant
  opaque.
- **Approbation.** Installer, mettre à jour ou changer les réglages redemande l'accord de l'administrateur dès que la
  liste des hôtes ou des autorisations s'allonge.
- **Pannes.** Un plugin qui échoue sans cesse est mis en pause, puis en quarantaine ; une mise à jour qui rate la
  plupart de ses appels revient d'elle-même à la version précédente. Ses erreurs nomment le plugin, jamais TypeType.

## Dans cette section {#pages}

1. [Écrire un plugin serveur](/fr/developers/plugins/server-plugin) : PeerTube de bout en bout.
2. [Plugins liés à un compte](/fr/developers/plugins/account-plugins) : agir pour chaque personne qui l'active.
3. [Écrire une intégration client](/fr/developers/plugins/client-integration) : l'extension Kodi.
4. [Référence du protocole](/fr/developers/plugins/protocol), générée depuis le code du serveur.
5. [Erreurs](/fr/developers/plugins/errors) : les codes et ce que chacun voit.
6. [Tests](/fr/developers/plugins/testing) avec l'outil `typetype-plugin`.
7. [Publication](/fr/developers/plugins/publishing) : version, attestation et index.
8. [Avec un agent IA](/fr/developers/plugins/ai-agents) : le modèle et son skill.

Administrateurs : [Plugins](/fr/self-hosting/plugins) explique comment les installer et les faire tourner.
