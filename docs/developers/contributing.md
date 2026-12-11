# Contributing

Each repository has its own `CONTRIBUTING.md` with its checks. These rules are common to all of them.

## Branches {#branches}

| Branch | Role |
| --- | --- |
| `dev` | Where work lands. Pull requests target `dev`. |
| `staging` | Release candidates of the next version, in the components that have them. |
| `beta` | Test builds of the Android and TV apps. |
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

## CI {#ci}

| Repositories | CI |
| --- | --- |
| Server, web app, Token, Downloader, Live, Player, Kodi, plugins, stack | [Woodpecker](https://woodpecker-ci.org) |
| Android, TV, iOS, tvOS | GitHub Actions, which builds and signs the apps |

Each repository's CI runs the same checks as its `CONTRIBUTING.md`: tests, linters, type checks and builds. A
pull request from a fork waits until a maintainer approves its Woodpecker run.

## Releases {#releases}

The server, the web app, Token and the Downloader share one version and release together:

1. Work lands on `dev`, and every push builds the beta images.
2. `scripts/release.sh rc` in the [TypeType](https://github.com/TypeType-Video/TypeType) repository moves a
   component's `staging` to `dev` and tags the next release candidate, such as `v1.23.0-rc.1`.
3. Once the candidates work together, the release brings `staging` to `main` and tags the version in every
   component.

[Branches & releases](/project/releases) has the details. The Player releases on its own: `@typetype/mse` is
published only from a tag on `main`, and a new version is published before a TypeType release that needs it. The
Android and TV apps have a `beta` branch for their test builds and release from `main`.

## Pull requests {#pull-requests}

- Open it against `dev` and describe what changed and how you checked it.
- Run the repository's checks first; the CI runs them again, and a pull request is merged only when they pass.
- Never put tokens, cookies, passwords or private addresses in code, logs or screenshots.

## Issues {#issues}

Bugs and requests for every component go to the
[central tracker](https://github.com/TypeType-Video/TypeType/issues), even when the fix belongs elsewhere.
[Reporting issues](/self-hosting/reporting-issues) says what to include.
