# Mitwirken

Jedes Repository hat seine eigene `CONTRIBUTING.md` mit seinen Prüfungen. Diese Regeln gelten für alle.

## Branches {#branches}

| Branch | Aufgabe |
| --- | --- |
| `dev` | Hier landet die Arbeit. Pull Requests zielen auf `dev`. |
| `staging` | Release Candidates der nächsten Version, in den Komponenten, die welche haben. |
| `beta` | Testversionen der Android- und TV-Apps. |
| `main` | Veröffentlichter Code. Er bewegt sich nur durch ein Release. |

Der Player und die Plugin-Repositories haben nur `dev` und `main`: Dort ist ein Release aus `main` endgültig.
[Branches und Versionen](/de/project/releases) beschreibt, wie eine Version von `dev` zu einem Release Candidate und zu
`main` gelangt und welche Images jeder Schritt baut.

## Commits {#commits}

```text
type: short description in the imperative
```

`type` ist einer von `feat`, `fix`, `refactor`, `perf`, `test`, `docs`, `build`, `ci`, `chore` oder `style`. Die
Zeile bleibt unter 72 Zeichen, eine Änderung pro Commit: Ein Commit, der mehrere Bereiche berührt, wird nach Bereich
aufgeteilt. Commit-Nachrichten sind auf Englisch.

## CI {#ci}

| Repositorys | CI |
| --- | --- |
| Server, Web-App, Token, Downloader, Live, Player, Kodi, Plugins, Stack | [Woodpecker](https://woodpecker-ci.org) |
| Android, TV, iOS, tvOS | GitHub Actions, das die Apps baut und signiert |

Die CI jedes Repositorys führt dieselben Prüfungen aus wie sein `CONTRIBUTING.md`: Tests, Linter, Typprüfung und
Builds. Ein Pull Request aus einem Fork wartet, bis ein Maintainer seinen Woodpecker-Lauf freigibt.

## Releases {#releases}

Server, Web-App, Token und Downloader teilen eine Version und erscheinen zusammen:

1. Die Arbeit landet auf `dev`, und jeder Push baut die Beta-Images.
2. `scripts/release.sh rc` im Repository [TypeType](https://github.com/TypeType-Video/TypeType) setzt `staging` einer
   Komponente auf `dev` und setzt den Tag des nächsten Release Candidates, etwa `v1.23.0-rc.1`.
3. Sobald die Kandidaten zusammen funktionieren, bringt das Release `staging` nach `main` und setzt den Versions-Tag in
   jeder Komponente.

[Branches und Releases](/de/project/releases) beschreibt die Einzelheiten. Der Player erscheint eigenständig:
`@typetype/mse` wird nur von einem Tag auf `main` veröffentlicht, und eine neue Version erscheint vor einem
TypeType-Release, das sie braucht. Die Android- und TV-Apps haben einen Branch `beta` für ihre Testversionen und
erscheinen von `main`.

## Pull Requests {#pull-requests}

- Öffnen Sie ihn gegen `dev` und beschreiben Sie, was sich geändert hat und wie Sie es geprüft haben.
- Führen Sie zuerst die Prüfungen des Repositorys aus; die CI führt sie erneut aus, und ein Pull Request wird nur
  gemergt, wenn sie bestehen.
- Schreiben Sie nie Tokens, Cookies, Passwörter oder private Adressen in Code, Protokolle oder Screenshots.

## Issues {#issues}

Fehler und Wünsche zu allen Komponenten gehören in den
[zentralen Tracker](https://github.com/TypeType-Video/TypeType/issues), auch wenn die Korrektur woanders hingehört.
[Probleme melden](/de/self-hosting/reporting-issues) sagt, was hineingehört.
