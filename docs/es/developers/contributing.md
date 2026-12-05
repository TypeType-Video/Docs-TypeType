# Contribuir

Cada repositorio tiene su propio `CONTRIBUTING.md` con sus comprobaciones. Estas reglas valen para todos.

## Ramas {#branches}

| Rama | Función |
| --- | --- |
| `dev` | Donde llega el trabajo. Las pull requests apuntan a `dev`. |
| `staging` | Las release candidates de la próxima versión, en los componentes que las tienen. |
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

## Pull requests {#pull-requests}

- Ábrala contra `dev` y describa qué cambió y cómo lo comprobó.
- Ejecute antes las comprobaciones del repositorio; la CI las vuelve a ejecutar, y una pull request solo se fusiona si
  pasan.
- No ponga nunca tokens, cookies, contraseñas ni direcciones privadas en el código, los registros o las capturas.

## Incidencias {#issues}

Los errores y peticiones de todos los componentes van al
[gestor central](https://github.com/TypeType-Video/TypeType/issues), aunque la corrección pertenezca a otro repositorio.
[Informar de problemas](/es/self-hosting/reporting-issues) indica qué incluir.
