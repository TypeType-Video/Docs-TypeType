# Web-App

[TypeType-Frontend](https://github.com/TypeType-Video/TypeType-Frontend) ist die Web-App mit ihrer Admin-Konsole: ein
Bun-Monorepo mit einer React-19-Anwendung in `apps/web`, unter MIT-Lizenz.

## Aufbau des Codes {#layout}

| Pfad | Inhalt |
| --- | --- |
| `apps/web/src/routes` | Seiten und ihre Datenlader (TanStack Router) |
| `apps/web/src/components` | Gemeinsame Oberfläche und die Hülle des Players |
| `apps/web/src/lib` | API-Clients, Stream-Auswahl, Fehlermeldungen |
| `apps/web/src/hooks` | Abfragen und Verhalten der Funktionen (TanStack Query) |
| `apps/web/src/settings`, `apps/web/src/stores` | Dauerhafte Entscheidungen des Clients (Zustand) |
| `apps/web/messages` | Übersetzungen, eine JSON-Datei pro Sprache |
| `apps/web/tests` | Unit-Tests (`bun test`) |

## Gegen einen lokalen Server starten {#run}

```sh
bun install --frozen-lockfile
bun run dev
```

Die App öffnet sich unter `http://localhost:5173` und erwartet die API unter `http://localhost:8080`. Für einen anderen
Server setzen Sie `VITE_DEV_PROXY_TARGET` (wohin der Entwicklungs-Proxy `/api` schickt) und `VITE_API_URL` in
`apps/web/.env`. Starten Sie den [Server](/de/developers/server#build) mit `ALLOWED_ORIGINS=http://localhost:5173`.

## Übersetzungen {#translations}

Jeder sichtbare Text ist eine Nachricht in `apps/web/messages/en.json`, übersetzt in den anderen Dateien dieses Ordners
und von Paraglide kompiliert (`bun run localize`, auch Teil des Builds). Der Code liest sie als `m.message_key()`. Eine
neue Nachricht kommt in jede Sprachdatei; `bun run localization:report -- --markdown` listet, was fehlt.

## Prüfungen {#checks}

Führen Sie alle vor einem Push aus; die CI führt dieselben aus:

```sh
bun run check
bun run test
bun run knip
bun run sherif
bun run build
```

`check` kompiliert die Nachrichten, prüft, dass jede Sprache sie hat, und führt Biome aus (Format und Lint); `knip`
findet ungenutzte Dateien und Exporte, `sherif` prüft das Monorepo, und `build` führt `tsc -b` vor Vite aus.

## Konventionen {#conventions}

- Ein Serverfehler wird über seinen `code` mit einer Nachricht angezeigt, nie als Rohtext.
- Die Player-Engine für YouTube ist [`@typetype/mse`](/de/developers/player), auf eine exakte Version festgelegt.
- Halten Sie Komponenten klein und nach Verantwortung getrennt; gemeinsame Logik gehört nach `lib` oder `hooks`.
