# Escribir un plugin de servidor

Este tutorial sigue el [plugin de PeerTube](https://github.com/TypeType-Video/TypeType-Plugin-PeerTube) desde un
repositorio vacío hasta un servicio en todas las apps. Está escrito en Rust con el PDK de Extism; cualquier lenguaje que
compile a WebAssembly con Extism sirve, pero la plantilla y los ejemplos son de Rust.

Necesita Rust con el destino `wasm32-unknown-unknown`, Go 1.27 para la herramienta de pruebas y un servidor TypeType en
el que sea administrador.

## 1. Partir de la plantilla {#template}

Cree un repositorio a partir de [TypeType-Plugin-Template](https://github.com/TypeType-Video/TypeType-Plugin-Template)
(**Use this template** en GitHub) y clónelo. Ya responde a `search` y `video` con vídeos de prueba, contiene los tipos
del protocolo en `src/protocol.rs`, pruebas y una CI que compila, comprueba y publica el plugin.

```sh
rustup target add wasm32-unknown-unknown
cargo test
```

Cambie el nombre del crate en `Cargo.toml`, en `CRATE` de `.github/workflows/release.yml` y en la ruta del
`.wasm` de `.woodpecker/ci.yaml`, y luego escriba el manifiesto en `src/lib.rs`. El workflow de release se queda
en GitHub Actions: solo ahí se firma la atestación de build que comprueba el índice. El archivo de Woodpecker
ejecuta las mismas comprobaciones en cada push; adáptelo a su propia CI o bórrelo.

## 2. Escribir el manifiesto {#manifest}

El manifiesto dice quién es el plugin, a qué responde y a qué puede acceder. PeerTube es federado: el administrador
elige las instancias, así que los hosts vienen de un ajuste.

```rust
"capabilities": ["search", "video", "channel", "comments", "trending"],
"network": {"fetch": ["setting:instances"], "media": ["*"], "urls": ["setting:instances"]},
"settings": [{
    "key": "instances",
    "label": "Instances",
    "type": "list",
    "default": ["framatube.org", "tilvids.com"]
}],
"tests": [
    {"function": "search", "input": {"query": "peertube"}, "nonEmpty": true},
    {"function": "trending", "input": {}, "nonEmpty": true}
]
```

- `fetch` lista los hosts a los que llama el plugin, aquí las instancias que elija el administrador.
- `media` es `*` porque los archivos de un vídeo federado pueden estar en cualquier instancia; el administrador lo ve
  como "Any public site".
- `urls` son los hosts cuyos enlaces abre este plugin: un enlace a una de las instancias va a PeerTube.
- `tests` se ejecutan antes de que el servidor active una versión. Deben pasar contra el servicio real.

La [referencia del protocolo](/es/developers/plugins/protocol#manifest) lista cada campo y cada límite.

## 3. Llamar al sitio a través del host {#fetch}

Un plugin no tiene red propia. Se la pide al servidor con `tt_http_fetch`, o con `tt_http_fetch_all` para hasta ocho
peticiones a la vez. PeerTube lo mantiene detrás de un pequeño trait, para probar la lógica del servicio sin el host:

```rust
pub trait Http {
    fn get(&self, url: &str) -> Result<String, Report>;
    fn get_all(&self, urls: &[String], timeout_ms: u32) -> Vec<Result<String, Report>>;
}
```

`src/host.rs` lo implementa con las funciones del host; `src/service_tests.rs`, con respuestas preparadas. Una búsqueda
consulta todas las instancias a la vez con `get_all` y un límite de 6 s por instancia, así que una instancia lenta se
queda fuera en lugar de bloquear la página.

## 4. Decir de quién es la culpa {#errors}

Cada fallo se convierte en un código de informe. Las apps lo convierten en un mensaje que nombra al plugin o a su sitio:

```rust
pub fn status(url: &str, code: u16) -> Result<(), Report> {
    match code {
        200..=299 => Ok(()),
        400 | 404 | 410 => Err(Report::new(NOT_FOUND, format!("{url}: HTTP {code}"))),
        401 | 403 | 451 => Err(Report::new(BLOCKED, format!("{url}: HTTP {code}"))),
        _ => Err(Report::new(UNAVAILABLE, format!("{url}: HTTP {code}"))),
    }
}
```

Un error del host (`timeout`, `network`, `too_large`) también es `unavailable`. El detalle es solo para el
administrador: incluya la URL y el estado. [Errores](/es/developers/plugins/errors) muestra en qué se convierte cada
código.

## 5. Traducir el sitio al protocolo {#map}

- `src/links.rs` lee los enlaces que muestra PeerTube (`/w/<id>`, `/videos/watch/<id>`, `/c/<handle>`, `/a/<handle>`)
  y respalda `resolve_url`, que le dice al servidor si un enlace es un vídeo o un canal.
- `src/api.rs` contiene el JSON de PeerTube que lee; `src/map.rs` lo convierte en los tipos del protocolo.
- `video` devuelve la lista HLS de PeerTube en `streams.hls`, o sus archivos en `streams.files`, con los subtítulos en
  `subtitles`. Sin ninguno de los dos, informa `unavailable` y dice por qué.
- La paginación es una cadena opaca: devuelva `nextPage`, y el servidor la devuelve para la página siguiente.

## 6. Probarlo {#test}

```sh
cargo test
cargo build --release --target wasm32-unknown-unknown
```

Después ejecute el `.wasm` en el motor del servidor, con sus límites, mediante la herramienta `typetype-plugin`
([Pruebas](/es/developers/plugins/testing) explica cómo obtenerla):

```sh
WASM=target/wasm32-unknown-unknown/release/typetype_plugin_peertube.wasm
./typetype-plugin validate $WASM
./typetype-plugin test $WASM
echo '{"instances": ["framatube.org"]}' > settings.json
./typetype-plugin run -settings settings.json $WASM search blender
```

```text
loaded video.typetype.peertube 1.0.0 in 201ms
search took 404ms
```

## 7. Probarlo en su servidor {#try}

En la consola de administración, un plugin del índice se instala con un clic. Una compilación propia se envía a
`POST /admin/plugins/upload` con `{"wasm": "<base64>"}`: la primera respuesta es `409 plugin_approval_required` con los
hosts que aprobar, y enviar el mismo cuerpo con `"approve": <esa política>` lo activa. Su servicio aparece entonces en
el selector de fuentes de cada app.

## 8. Publicarlo {#publish}

Haga push de una etiqueta `v<version>` que coincida con `Cargo.toml`. La CI atestigua la compilación y publica la
versión; después añada el plugin al índice: consulte [Publicación](/es/developers/plugins/publishing).
