# Veröffentlichen

Ein Plugin erreicht Server über den Index [TypeType-Plugins](https://github.com/TypeType-Video/TypeType-Plugins). Der
Index legt jede Version über ihren sha256 fest, sodass sich ein Release nach der Aufnahme nicht mehr ändern kann.

## 1. Release {#release}

Setzen Sie die Version in `Cargo.toml`, committen Sie und pushen Sie einen passenden Tag:

```sh
git tag v1.0.0
git push origin v1.0.0
```

Die CI der Vorlage prüft dann, dass der Tag zur Crate-Version passt, baut die `.wasm`, führt `validate` und die
Manifest-Tests aus, erstellt eine GitHub-Build-Attestierung, die die Datei an den getaggten Commit bindet, und
veröffentlicht ein Release mit genau dieser Datei.

## 2. In den Index aufnehmen {#index}

Forken Sie TypeType-Plugins und fügen Sie `community/<letzter Teil Ihrer ID>.toml` hinzu:

```toml
id = "org.example.myservice"
name = "My service"
description = "One sentence that says what people get."
category = "service"
repository = "https://github.com/you/typetype-plugin-myservice"
author = "you"
license = "GPL-3.0-only"
homepage = "https://example.org"

[[versions]]
version = "1.0.0"
```

Bauen Sie dann den Index; er lädt Ihr Release herunter, prüft es und schreibt die erzeugten Dateien:

```sh
python3 tools/build_index.py --tool path/to/typetype-plugin
```

Committen Sie Ihren Eintrag mit den erzeugten Dateien und öffnen Sie einen Pull Request. Die CI führt dieselben
Prüfungen aus.

Für eine neue Version fügen Sie einen weiteren `[[versions]]`-Block hinzu und bauen erneut. Behalten Sie die älteren
Versionen: Ein Server mit einem älteren TypeType braucht sie vielleicht noch.

## Symbol {#icon}

Legen Sie ein quadratisches PNG namens `icon.png` in das Wurzelverzeichnis Ihres Repositorys: 64 bis 512 Pixel breit,
höchstens 64 KiB. Für einen anderen Pfad fügen Sie `icon = "pfad/zu/icon.png"` zu Ihrem Eintrag hinzu. SVG wird
abgelehnt, weil es Skripte enthalten kann.

Der Index heftet das Symbol an den Commit Ihrer neuesten Version, mit seinem sha256. Ein Server lädt es einmal herunter,
prüft Hash und Format und liefert es selbst aus, sodass die Geräte Ihrer Nutzer nie GitHub kontaktieren. Ohne Symbol
zeigen der Katalog und die Quellenauswahl ein neutrales Puzzleteil.

## Was geprüft wird {#criteria}

Der Build schlägt fehl und der Eintrag wird abgelehnt, außer:

- das Repository ist öffentlich und seine Lizenz ist eine freie SPDX-Lizenz (GPL, AGPL, LGPL, MPL, EUPL, MIT, Apache,
  BSD, ISC, 0BSD, MIT-0, Unlicense);
- das Release hat genau eine `.wasm` unter 32 MiB, mit einer Build-Attestierung dieses Repositorys am getaggten Commit;
- die Engine des Servers akzeptiert das Manifest, ID und Version stimmen mit dem Eintrag überein, und die Manifest-Tests
  bestehen.

Ich prüfe den Eintrag zusätzlich von Hand und lehne ein Plugin ab, das mehr Hosts verlangt, als sein Dienst braucht,
oder das die Paywall oder die Kontoregeln einer Seite umgeht. Offizielle Plugins liegen in Repositories von
TypeType-Video und in `official/`.

## Client-Integrationen {#integrations}

Eine Integration wie das Kodi-Add-on wird in `integrations/` mit einem Link statt mit Versionen gelistet:

```toml
id = "video.typetype.kodi"
name = "Kodi"
description = "Watch your TypeType server from Kodi: sign in with a code, subscriptions, search, history and playback."
category = "integration"
repository = "https://github.com/TypeType-Video/TypeType-Kodi"
author = "Priveetee"
license = "GPL-3.0-only"
link = "https://github.com/TypeType-Video/TypeType-Kodi#install"
```

Die Admin-Konsole zeigt sie im Katalog mit einer Schaltfläche **Öffnen**, die zu `link` führt.
