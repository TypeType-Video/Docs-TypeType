# Applications iOS et tvOS

[TypeType-IOS](https://github.com/TypeType-Video/TypeType-IOS) tourne sur iPhone et iPad, et
[TypeType-tvOS](https://github.com/TypeType-Video/TypeType-tvOS) sur Apple TV, toutes deux à partir de la version 17.
Elles sont écrites en Swift, sous licence MPL-2.0, n'utilisent aucune WebView et ne parlent qu'à un serveur TypeType.

## Organisation du code {#layout}

| Chemin | Contenu |
| --- | --- |
| `TypeTypeIOS/App` | Point d'entrée et navigation |
| `TypeTypeIOS/Core` | Réseau, comptes, stockage, modèles, traductions, sécurité |
| `TypeTypeIOS/DesignSystem` | Composants d'interface partagés |
| `TypeTypeIOS/Features` | Un dossier par famille d'écrans |
| `TypeTypePlayerKit` | Le moteur de lecture, partagé par les deux applications |
| `TypeTypeTV` | L'application Apple TV (dépôt tvOS seulement) |
| `project.yml` | La description du projet pour XcodeGen |

Le dépôt tvOS contient le même dossier `TypeTypeIOS` : l'application Apple TV partage le réseau, les comptes et le
cœur de lecture de l'application iOS, et ajoute ses propres écrans pensés pour la télécommande Siri.

## Lecture {#playback}

`TypeTypePlayerKit` n'utilise pas AVPlayer pour YouTube. Il lit les segments MP4 fragmentés d'une session SABR depuis
le serveur (`MP4`), les transforme en sample buffers (`Media`) et les affiche lui-même (`Player`), avec une politique
de mémoire tampon bornée (`BufferPolicy.swift`). Les applications signalent la progression, l'historique et les
sessions de lecture au serveur comme les autres clients.

## Compiler et tester {#build}

Il faut Xcode et [XcodeGen](https://github.com/yonaskolb/XcodeGen).

```sh
xcodegen generate
open TypeTypeIOS.xcodeproj
xcodebuild -project TypeTypeIOS.xcodeproj -scheme TypeTypeIOSUnit \
  -destination "platform=iOS Simulator,name=iPhone 17" test
```

Dans le dépôt tvOS, choisissez le schéma `TypeTypeTV` et un simulateur Apple TV.

## Publication {#publication}

GitHub Actions lance les tests unitaires et une compilation non signée à chaque push et pull request. Dans le dépôt
iOS, un tag de version construit l'IPA non signée et son SHA-256 et les joint à la release ; c'est la personne qui
l'installe qui la signe.
