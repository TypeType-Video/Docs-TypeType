# Publication

Un plugin atteint les serveurs par l'index [TypeType-Plugins](https://github.com/TypeType-Video/TypeType-Plugins).
L'index épingle chaque version par son sha256 : une version ne peut plus changer une fois listée.

## 1. Publier une version {#release}

Mettez la version dans `Cargo.toml`, commitez, et poussez un tag qui lui correspond :

```sh
git tag v1.0.0
git push origin v1.0.0
```

La CI du modèle vérifie alors que le tag correspond à la version du crate, construit le `.wasm`, lance `validate` et les
tests du manifeste, crée une attestation de build GitHub qui relie le fichier au commit tagué, et publie une version
avec ce seul fichier.

## 2. L'ajouter à l'index {#index}

Forkez TypeType-Plugins et ajoutez `community/<dernière partie de votre id>.toml` :

```toml
id = "org.example.myservice"
name = "My service"
description = "One sentence that says what people get."
category = "service"
repository = "https://github.com/you/typetype-plugin-myservice"
author = "you"
license = "GPL-3.0-only"
homepage = "https://example.org"

[[versions]]
version = "1.0.0"
```

Construisez ensuite l'index, qui télécharge votre version, la vérifie et écrit les fichiers générés :

```sh
python3 tools/build_index.py --tool path/to/typetype-plugin
```

Commitez votre entrée avec les fichiers générés et ouvrez une pull request. La CI lance les mêmes vérifications.

Pour une nouvelle version, ajoutez un autre bloc `[[versions]]` et reconstruisez. Gardez les anciennes versions : un
serveur sur un TypeType plus ancien peut encore en avoir besoin.

## Icône {#icon}

Placez un PNG carré nommé `icon.png` à la racine de votre dépôt : 64 à 512 pixels de côté, 64 Kio au plus. Pour un
autre chemin, ajoutez `icon = "chemin/vers/icon.png"` à votre entrée. Le SVG est refusé, car il peut contenir des
scripts.

L'index épingle l'icône au commit de votre dernière version, avec son sha256. Un serveur la télécharge une fois,
vérifie l'empreinte et le format, puis la sert lui-même : les appareils de vos utilisateurs ne contactent jamais
GitHub. Sans icône, le catalogue et le choix de la source affichent une pièce de puzzle neutre.

## Ce qui est vérifié {#criteria}

La construction échoue, et l'entrée est refusée, sauf si :

- le dépôt est public et sa licence est une licence SPDX libre (GPL, AGPL, LGPL, MPL, EUPL, MIT, Apache, BSD, ISC,
  0BSD, MIT-0, Unlicense) ;
- la version a exactement un `.wasm`, de moins de 32 Mio, avec une attestation de build de ce dépôt au commit tagué ;
- le moteur du serveur accepte le manifeste, son id et sa version correspondent à l'entrée, et ses tests de manifeste
  passent.

Je relis aussi l'entrée à la main et refuse un plugin qui demande plus d'hôtes que son service n'en a besoin, ou qui
contourne le paywall ou les règles de compte d'un site. Les plugins officiels vivent dans des dépôts TypeType-Video et
dans `official/`.

## Intégrations client {#integrations}

Une intégration comme l'extension Kodi est listée dans `integrations/` avec un lien au lieu de versions :

```toml
id = "video.typetype.kodi"
name = "Kodi"
description = "Watch your TypeType server from Kodi: sign in with a code, subscriptions, search, history and playback."
category = "integration"
repository = "https://github.com/TypeType-Video/TypeType-Kodi"
author = "Priveetee"
license = "GPL-3.0-only"
link = "https://github.com/TypeType-Video/TypeType-Kodi#install"
```

La console d'administration la montre dans le catalogue avec un bouton **Ouvrir** qui mène à `link`.
