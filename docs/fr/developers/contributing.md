# Contribuer

Chaque dépôt a son propre `CONTRIBUTING.md` avec ses vérifications. Ces règles valent pour tous.

## Branches {#branches}

| Branche | Rôle |
| --- | --- |
| `dev` | Là où arrive le travail. Les pull requests ciblent `dev`. |
| `staging` | Les release candidates de la prochaine version, dans les composants qui en ont. |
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

## Pull requests {#pull-requests}

- Ouvrez-la vers `dev` et décrivez ce qui a changé et comment vous l'avez vérifié.
- Lancez d'abord les vérifications du dépôt ; la CI les relance, et une pull request n'est fusionnée que si elles
  passent.
- Ne mettez jamais de jetons, cookies, mots de passe ou adresses privées dans le code, les journaux ou les captures.

## Tickets {#issues}

Les bugs et demandes de tous les composants vont dans le
[suivi central](https://github.com/TypeType-Video/TypeType/issues), même quand la correction appartient à un autre
dépôt. [Signaler un problème](/fr/self-hosting/reporting-issues) dit quoi y mettre.
