# Web app

[TypeType-Frontend](https://github.com/TypeType-Video/TypeType-Frontend) is the web app and its admin console: a Bun
monorepo with a React 19 application in `apps/web`, licensed under MIT.

## Code layout {#layout}

| Path | What it holds |
| --- | --- |
| `apps/web/src/routes` | Pages and their data loaders (TanStack Router) |
| `apps/web/src/components` | Shared interface and the player shell |
| `apps/web/src/lib` | API clients, stream selection, error messages |
| `apps/web/src/hooks` | Queries and feature behaviour (TanStack Query) |
| `apps/web/src/settings`, `apps/web/src/stores` | Persistent client choices (Zustand) |
| `apps/web/messages` | Translations, one JSON file per language |
| `apps/web/tests` | Unit tests (`bun test`) |

## Run it against a local server {#run}

```sh
bun install --frozen-lockfile
bun run dev
```

The app opens on `http://localhost:5173` and expects the API on `http://localhost:8080`. For another server, set
`VITE_DEV_PROXY_TARGET` (where the development proxy sends `/api`) and `VITE_API_URL` in `apps/web/.env`. Start the
[server](/developers/server#build) with `ALLOWED_ORIGINS=http://localhost:5173`.

## Translations {#translations}

Every visible text is a message in `apps/web/messages/en.json`, translated in the other files of that folder and
compiled by Paraglide (`bun run localize`, also part of the build). Code reads them as `m.message_key()`. A new
message goes in every language file; `bun run localization:report -- --markdown` lists what is missing.

## Checks {#checks}

Run them all before a push; the CI runs the same:

```sh
bun run check
bun run test
bun run knip
bun run sherif
bun run build
```

`check` compiles the messages, checks that every language has them, and runs Biome (format and lint); `knip` finds
unused files and exports, `sherif` checks the monorepo, and `build` runs `tsc -b` before Vite.

## Conventions {#conventions}

- A server error is shown by its `code`, through a message, never as raw text.
- The player engine for YouTube is [`@typetype/mse`](/developers/player), pinned to an exact version.
- Keep components small and split by responsibility; shared logic goes to `lib` or `hooks`.
