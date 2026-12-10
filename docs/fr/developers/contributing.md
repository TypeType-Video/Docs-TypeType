# Contribuer

Chaque dépôt a son propre `CONTRIBUTING.md` avec ses vérifications. Ces règles valent pour tous.

## Branches {#branches}

| Branche | Rôle |
| --- | --- |
| `dev` | Là où arrive le travail. Les pull requests ciblent `dev`. |
| `staging` | Les release candidates de la prochaine version, dans les composants qui en ont. |
| `beta` | Les versions de test des applications Android et TV. |
| `main` | Le code publié. Elle n'avance que par une version. |

Le lecteur et les dépôts de plugins n'ont que `dev` et `main` : là, une version depuis `main` est définitive.
[Branches et versions](/fr/project/releases) décrit comment une version passe de `dev` à une release candidate puis à
`main`, et quelles images chaque étape construit.

## Commits {#commits}

```text
type: courte description à l'impératif
```

`type` est l'un de `feat`, `fix`, `refactor`, `perf`, `test`, `docs`, `build`, `ci`, `chore` ou `style`. La ligne reste
sous 72 caractères, et un changement par commit : un commit qui touche plusieurs domaines est découpé par domaine. Les
messages de commit sont en anglais.

## CI {#ci}

| Dépôts | CI |
| --- | --- |
| Serveur, application web, Token, Downloader, Live, Player, Kodi, plugins, stack | [Woodpecker](https://woodpecker-ci.org) |
| Android, TV, iOS, tvOS | GitHub Actions, qui compile et signe les applications |

La CI de chaque dépôt lance les mêmes vérifications que son `CONTRIBUTING.md` : tests, linters, vérification des types
et compilation. Une pull request venant d'un fork attend qu'un mainteneur approuve son passage sur Woodpecker.

## Versions {#releases}

Le serveur, l'application web, Token et le Downloader partagent une version et sortent ensemble :

1. Le travail arrive sur `dev`, et chaque push construit les images beta.
2. `scripts/release.sh rc` dans le dépôt [TypeType](https://github.com/TypeType-Video/TypeType) avance le `staging`
   d'un composant jusqu'à `dev` et pose le tag de la release candidate suivante, comme `v1.23.0-rc.1`.
3. Quand les candidates marchent ensemble, la release amène `staging` sur `main` et pose le tag de la version dans
   chaque composant.

[Branches et versions](/fr/project/releases) donne le détail. Le Player sort à part : `@typetype/mse` n'est publié
que depuis un tag sur `main`, et une nouvelle version est publiée avant une release TypeType qui en a besoin. Les
applications Android et TV ont une branche `beta` pour leurs versions de test et sortent depuis `main`.

## Pull requests {#pull-requests}

- Ouvrez-la vers `dev` et décrivez ce qui a changé et comment vous l'avez vérifié.
- Lancez d'abord les vérifications du dépôt ; la CI les relance, et une pull request n'est fusionnée que si elles
  passent.
- Ne mettez jamais de jetons, cookies, mots de passe ou adresses privées dans le code, les journaux ou les captures.

## Tickets {#issues}

Les bugs et demandes de tous les composants vont dans le
[suivi central](https://github.com/TypeType-Video/TypeType/issues), même quand la correction appartient à un autre
dépôt. [Signaler un problème](/fr/self-hosting/reporting-issues) dit quoi y mettre.
