# Mitwirken

Jedes Repository hat seine eigene `CONTRIBUTING.md` mit seinen Prüfungen. Diese Regeln gelten für alle.

## Branches {#branches}

| Branch | Aufgabe |
| --- | --- |
| `dev` | Hier landet die Arbeit. Pull Requests zielen auf `dev`. |
| `staging` | Release Candidates der nächsten Version, in den Komponenten, die welche haben. |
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

## Pull Requests {#pull-requests}

- Öffnen Sie ihn gegen `dev` und beschreiben Sie, was sich geändert hat und wie Sie es geprüft haben.
- Führen Sie zuerst die Prüfungen des Repositorys aus; die CI führt sie erneut aus, und ein Pull Request wird nur
  gemergt, wenn sie bestehen.
- Schreiben Sie nie Tokens, Cookies, Passwörter oder private Adressen in Code, Protokolle oder Screenshots.

## Issues {#issues}

Fehler und Wünsche zu allen Komponenten gehören in den
[zentralen Tracker](https://github.com/TypeType-Video/TypeType/issues), auch wenn die Korrektur woanders hingehört.
[Probleme melden](/de/self-hosting/reporting-issues) sagt, was hineingehört.
