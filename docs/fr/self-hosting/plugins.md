# Plugins

Les plugins ajoutent des services à votre instance, comme PeerTube, sans modifier TypeType. Dès qu'un plugin tourne,
son service apparaît dans le choix de la source des applications web, TV, Android et Kodi, pour tous les utilisateurs.
Les plugins demandent le [serveur Go](/fr/self-hosting/go-server).

Tout se passe dans la console d'administration, sous **Plugins**.

## Activer les plugins {#turn-on}

Les plugins sont désactivés sur une nouvelle instance, et sur une instance mise à jour depuis une version qui ne les
avait pas. Tant qu'ils sont désactivés, aucun plugin ne tourne, le serveur ne télécharge aucun catalogue et les
services des plugins disparaissent de toutes les applications. Activez **Plugins sur ce serveur** pour les utiliser.
Les activer n'installe rien tout seul.

Les désactiver arrête tous les plugins d'un coup et les garde installés avec leurs réglages. Faites-le dès que vous
ne faites plus confiance à un plugin ou à une source : plus rien ne tourne jusqu'à ce que vous les réactiviez, et vous
pouvez toujours supprimer un plugin pendant ce temps.

## Sources {#sources}

Une source est un index de plugins. Deux sont configurées sur une nouvelle instance :

| Source | Par défaut | Contenu |
| --- | --- | --- |
| Officiel | active | Les plugins maintenus par TypeType |
| Communauté | désactivée | Les plugins écrits par d'autres personnes |

Tant que les plugins sont activés, le catalogue liste les plugins des sources actives. Pour utiliser d'autres index,
réglez `PLUGINS_OFFICIAL_INDEX_URL` ou `PLUGINS_COMMUNITY_INDEX_URL` sur le serveur.

## Activer les plugins communautaires {#community}

Activer la source communautaire demande d'accepter cet avertissement :

> Les plugins communautaires sont écrits par d'autres personnes. Chaque version est liée à son code public, et chaque
> plugin ne contacte que les sites que vous approuvez, mais TypeType ne vérifie pas ce qu'ils font.

Ce que cela veut dire en pratique :

- Chaque build listé vient d'un dépôt public sous licence libre, et une attestation de build prouve de quel commit il a
  été construit. Vous pouvez lire ce code par le lien **Code source**.
- Un plugin tourne dans un bac à sable et ne peut joindre que les hôtes que vous approuvez, jamais votre réseau local,
  sauf une adresse que vous saisissez dans ses réglages et approuvez. Il ne voit jamais les comptes, l'historique ni les
  jetons de vos utilisateurs, sauf ce qu'un utilisateur accepte de donner à un plugin lié aux comptes (voir
  [Plugins liés aux comptes](#accounts)).
- Personne ne vérifie ce qu'il fait avec les sites qu'il joint, ni si ces sites l'autorisent. N'installez que ce que
  vous feriez tourner en confiance sur votre instance.

## Installer {#install}

Choisissez un plugin dans le catalogue puis **Installer**. Avant qu'il tourne, vous autorisez les sites qu'il joint :

- **Données qu'il lit** : les hôtes qu'il appelle pour la recherche, les vidéos et les pages.
- **Vidéos et images qu'il diffuse** : les hôtes d'où viennent ses médias. Les appareils de vos utilisateurs ne les
  contactent jamais ; l'instance relaie les médias.
- **Liens qu'il ouvre** : les liens vers ces hôtes, collés dans la recherche, s'ouvrent dans ce plugin.

Le plugin lance ensuite ses propres tests contre le vrai site. S'ils échouent, il n'est pas activé et l'erreur dit
pourquoi. Deux plugins ne peuvent pas posséder les liens d'un même hôte : le second est refusé et le message nomme le
premier.

## Réglages {#settings}

Certains plugins ont des réglages, comme les instances PeerTube à utiliser. Ouvrez **Réglages** sur le plugin installé.
Quand un changement ajoute des hôtes, vous les approuvez à nouveau avant l'enregistrement.

## Plugins liés aux comptes {#accounts}

Certains plugins agissent pour chaque personne qui les active, par exemple pour montrer ailleurs ce qu'elle regarde.
Quand vous en installez un, l'approbation montre une ligne par autorisation demandée, chacune avec son interrupteur, et
les hôtes avec lesquels il garde des connexions ouvertes :

| Autorisation | Ce qu'elle donne au plugin |
| --- | --- |
| Ce que les utilisateurs regardent | Le titre, la chaîne et la position, en direct |
| Historique | Ce qu'ils ont déjà regardé. Il ne lit rien pour un utilisateur qui ne garde pas d'historique |
| Le son de ce que les utilisateurs regardent | Le son des vidéos YouTube, quelques secondes à l'avance, dont il peut couper des passages. TypeType ne le conserve jamais et ne l'envoie qu'à une adresse que vous approuvez |
| Adresses de votre réseau | Un service que vous faites tourner, comme `http://192.168.1.20:8000`, écrit en entier |

Refusez-en une et le plugin marche sans elle. Pour changer d'avis plus tard, ouvrez **Autorisations** sur le plugin
installé : un interrupteur coupé s'applique aussitôt. Le même endroit montre combien d'utilisateurs ont activé le plugin
et combien de fois il s'est servi de chaque autorisation, jamais qui ni quoi.

Une adresse de votre réseau vient d'un réglage que vous remplissez. Le serveur lui-même, les services dont TypeType se
sert et les adresses publiques sont refusés même si vous les approuvez.

<div class="tt-diagram" tabindex="0">
<!--@include: @/diagrams/fr/06-account-plugins.svg-->
</div>

L'installer ne l'active pour personne. Chaque utilisateur l'active dans **Paramètres > Plugins**, après un
avertissement qui dit ce qu'il reçoit et les sites qu'il peut joindre. Dès lors, il reçoit ce que cet utilisateur a
accepté, sur tous ses appareils. Si une mise à jour demande plus, la question vous est posée d'abord, puis à chaque
utilisateur ; tant qu'il n'a pas dit oui, le plugin ne reçoit rien de nouveau sur lui. Le désactiver, supprimer le
plugin ou supprimer le compte efface tout ce que l'utilisateur lui a donné.

Les champs secrets, comme un jeton, sont stockés chiffrés avec `PLUGIN_SECRET_ENCRYPTION_KEY`. Les scripts de la stack
créent cette clé quand ils installent l'instance. Si vous lancez le serveur autrement, donnez-lui au moins 32
caractères aléatoires, ou indiquez un fichier qui la contient avec `PLUGIN_SECRET_ENCRYPTION_KEY_FILE`. Sans elle, les
utilisateurs peuvent activer les plugins mais pas enregistrer de secrets. Gardez la clé : si elle change, les secrets
stockés ne peuvent plus être lus et les utilisateurs doivent les saisir à nouveau.

## Mises à jour et retour arrière {#updates}

Quand une source liste une version plus récente, le plugin affiche **Mettre à jour vers** cette version. Les mises à
jour ne s'installent jamais d'elles-mêmes, et une mise à jour qui demande de nouveaux hôtes ou de nouvelles
autorisations vous le demande d'abord.

La version précédente est gardée. **Revenir à** la remet en service. Le serveur le fait aussi de lui-même quand, dans
les 30 minutes qui suivent une mise à jour, au moins la moitié de 10 appels ou plus échouent par la faute du plugin.

## Santé et quarantaine {#health}

Chaque plugin montre ses appels, ses erreurs, son temps de réponse, et sa dernière erreur avec un identifiant de
requête que vous retrouvez dans le journal du serveur.

| État | Sens |
| --- | --- |
| En marche | Normal |
| En pause après des échecs | Cinq échecs d'affilée par la faute du plugin ; il est réessayé après une minute, puis après des pauses plus longues jusqu'à quinze minutes |
| En quarantaine | Mis en pause cinq fois en une heure. Il reste éteint jusqu'à ce que vous le réactiviez |
| Désactivé | Vous l'avez éteint |

Une vidéo absente ou un site en panne ne comptent pas contre un plugin ; seuls ses propres plantages, dépassements de
temps et réponses invalides comptent. Les utilisateurs voient un message qui nomme le plugin ou son site, jamais
TypeType.

## Supprimer {#remove}

**Supprimer** retire le plugin. Son service disparaît de toutes les applications. Le réinstaller plus tard lui redonne
le même numéro de service : l'historique et les liens enregistrés continuent de fonctionner.

## Réseau {#network}

Les plugins joignent les sites depuis l'adresse du serveur. Pour les faire passer par un proxy ou un VPN, réglez
`PLUGINS_OUTBOUND_PROXY_URL`. `PLUGINS_CACHE_DIR` garde les plugins compilés entre deux redémarrages pour que le
serveur démarre plus vite ; par défaut il est dans le dossier temporaire du système.

Pour écrire votre propre plugin, voir [Plugins pour les développeurs](/fr/developers/plugins/).
