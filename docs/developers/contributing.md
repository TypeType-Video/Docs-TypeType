# Contributing

Each repository has its own `CONTRIBUTING.md` with its checks. These rules are common to all of them.

## Branches {#branches}

| Branch | Role |
| --- | --- |
| `dev` | Where work lands. Pull requests target `dev`. |
| `staging` | Release candidates of the next version, in the components that have them. |
| `main` | Released code. It only moves through a release. |

The Player and the plugin repositories have only `dev` and `main`: there, a release from `main` is final.
[Branches & releases](/project/releases) describes how a version moves from `dev` to a release candidate and to
`main`, and which images each step builds.

## Commits {#commits}

```text
type: short description in the imperative
```

`type` is one of `feat`, `fix`, `refactor`, `perf`, `test`, `docs`, `build`, `ci`, `chore` or `style`. Keep the line
under 72 characters, and one change per commit: a commit that touches several areas is split by area.

## Pull requests {#pull-requests}

- Open it against `dev` and describe what changed and how you checked it.
- Run the repository's checks first; the CI runs them again, and a pull request is merged only when they pass.
- Never put tokens, cookies, passwords or private addresses in code, logs or screenshots.

## Issues {#issues}

Bugs and requests for every component go to the
[central tracker](https://github.com/TypeType-Video/TypeType/issues), even when the fix belongs elsewhere.
[Reporting issues](/self-hosting/reporting-issues) says what to include.
