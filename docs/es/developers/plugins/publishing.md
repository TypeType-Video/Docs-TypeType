# Publicación

Un plugin llega a los servidores a través del índice [TypeType-Plugins](https://github.com/TypeType-Video/TypeType-Plugins).
El índice fija cada versión por su sha256, así que una versión no puede cambiar una vez listada.

## 1. Publicar una versión {#release}

Ponga la versión en `Cargo.toml`, haga commit y haga push de una etiqueta que coincida:

```sh
git tag v1.0.0
git push origin v1.0.0
```

La CI de la plantilla comprueba entonces que la etiqueta coincide con la versión del crate, compila el `.wasm`, ejecuta
`validate` y las pruebas del manifiesto, crea una atestación de compilación de GitHub que une el archivo al commit
etiquetado y publica una versión con ese único archivo.

## 2. Añadirlo al índice {#index}

Haga un fork de TypeType-Plugins y añada `community/<última parte de su id>.toml`:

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

Después compile el índice, que descarga su versión, la comprueba y escribe los archivos generados:

```sh
python3 tools/build_index.py --tool path/to/typetype-plugin
```

Haga commit de su entrada con los archivos generados y abra una pull request. La CI ejecuta las mismas comprobaciones.

Para una versión nueva, añada otro bloque `[[versions]]` y compile de nuevo. Conserve las versiones antiguas: un
servidor con un TypeType más antiguo puede necesitarlas todavía.

## Icono {#icon}

Ponga un PNG cuadrado llamado `icon.png` en la raíz de su repositorio: de 64 a 512 píxeles de lado y 64 KiB como
máximo. Para otra ruta, añada `icon = "ruta/a/icon.png"` a su entrada. El SVG se rechaza, porque puede contener
scripts.

El índice fija el icono en el commit de su versión más reciente, con su sha256. Un servidor lo descarga una vez,
comprueba el hash y el formato y lo sirve él mismo, así que los dispositivos de sus usuarios nunca contactan con
GitHub. Sin icono, el catálogo y el selector de fuentes muestran una pieza de puzle neutra.

## Qué se comprueba {#criteria}

La compilación falla, y la entrada se rechaza, salvo que:

- el repositorio sea público y su licencia sea una licencia SPDX libre (GPL, AGPL, LGPL, MPL, EUPL, MIT, Apache, BSD,
  ISC, 0BSD, MIT-0, Unlicense);
- la versión tenga exactamente un `.wasm`, de menos de 32 MiB, con una atestación de compilación de ese repositorio en
  el commit etiquetado;
- el motor del servidor acepte el manifiesto, su id y su versión coincidan con la entrada, y sus pruebas de manifiesto
  pasen.

También reviso la entrada a mano y rechazo un plugin que pida más hosts de los que necesita su servicio, o que eluda el
muro de pago o las reglas de cuenta de un sitio. Los plugins oficiales viven en repositorios de TypeType-Video y en
`official/`.

## Integraciones cliente {#integrations}

Una integración como el complemento de Kodi se lista en `integrations/` con un enlace en lugar de versiones:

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

La consola de administración la muestra en el catálogo con un botón **Open** que lleva a `link`.
