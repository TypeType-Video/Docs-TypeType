# Contribuir

Cada repositorio tiene su propio `CONTRIBUTING.md` con sus comprobaciones. Estas reglas valen para todos.

## Ramas {#branches}

| Rama | Función |
| --- | --- |
| `dev` | Donde llega el trabajo. Las pull requests apuntan a `dev`. |
| `staging` | Las release candidates de la próxima versión, en los componentes que las tienen. |
| `beta` | Las versiones de prueba de las apps de Android y TV. |
| `main` | El código publicado. Solo avanza con una versión. |

El reproductor y los repositorios de plugins solo tienen `dev` y `main`: allí, una versión desde `main` es definitiva.
[Ramas y versiones](/es/project/releases) describe cómo pasa una versión de `dev` a una release candidate y a `main`, y
qué imágenes construye cada paso.

## Commits {#commits}

```text
type: short description in the imperative
```

`type` es uno de `feat`, `fix`, `refactor`, `perf`, `test`, `docs`, `build`, `ci`, `chore` o `style`. La línea no pasa
de 72 caracteres, y un cambio por commit: un commit que toca varias áreas se divide por área. Los mensajes de commit van
en inglés.

## CI {#ci}

| Repositorios | CI |
| --- | --- |
| Servidor, aplicación web, Token, Downloader, Live, Player, Kodi, plugins, stack | [Woodpecker](https://woodpecker-ci.org) |
| Android, TV, iOS, tvOS | GitHub Actions, que compila y firma las apps |

La CI de cada repositorio ejecuta las mismas comprobaciones que su `CONTRIBUTING.md`: pruebas, linters, comprobación
de tipos y compilación. Una pull request desde un fork espera a que un mantenedor apruebe su ejecución en Woodpecker.

## Versiones {#releases}

El servidor, la aplicación web, Token y el Downloader comparten versión y salen juntos:

1. El trabajo llega a `dev`, y cada push construye las imágenes beta.
2. `scripts/release.sh rc` en el repositorio [TypeType](https://github.com/TypeType-Video/TypeType) lleva el
   `staging` de un componente hasta `dev` y etiqueta la siguiente release candidate, como `v1.23.0-rc.1`.
3. Cuando las candidatas funcionan juntas, la release lleva `staging` a `main` y etiqueta la versión en cada
   componente.

[Ramas y versiones](/es/project/releases) da los detalles. El Player sale por su cuenta: `@typetype/mse` solo se
publica desde un tag en `main`, y una versión nueva se publica antes de una release de TypeType que la necesite. Las
apps de Android y TV tienen una rama `beta` para sus versiones de prueba y salen desde `main`.

## Pull requests {#pull-requests}

- Ábrala contra `dev` y describa qué cambió y cómo lo comprobó.
- Ejecute antes las comprobaciones del repositorio; la CI las vuelve a ejecutar, y una pull request solo se fusiona si
  pasan.
- No ponga nunca tokens, cookies, contraseñas ni direcciones privadas en el código, los registros o las capturas.

## Incidencias {#issues}

Los errores y peticiones de todos los componentes van al
[gestor central](https://github.com/TypeType-Video/TypeType/issues), aunque la corrección pertenezca a otro repositorio.
[Informar de problemas](/es/self-hosting/reporting-issues) indica qué incluir.
