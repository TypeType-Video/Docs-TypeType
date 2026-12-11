# Pruebas

Un plugin se prueba en tres niveles: sus propias pruebas unitarias, el motor del servidor con la herramienta
`typetype-plugin` y un servidor real.

## Pruebas unitarias {#unit}

Mantenga la lógica del sitio detrás de una pequeña interfaz, como hacen la plantilla y el plugin de PeerTube, y pruébela
en su equipo con respuestas preparadas:

```sh
cargo test
```

Estas pruebas tardan milisegundos y no necesitan red.

## La herramienta typetype-plugin {#tool}

`typetype-plugin` carga un `.wasm` en el mismo motor que el servidor, con los mismos límites, el mismo sandbox y las
mismas reglas de red. Compílela desde el código del servidor:

```sh
git clone --depth 1 --branch dev https://github.com/TypeType-Video/TypeType-Server-Go server
(cd server && go build -o ../typetype-plugin ./cmd/typetype-plugin)
```

| Orden | Qué hace |
| --- | --- |
| `typetype-plugin validate plugin.wasm` | Carga el plugin y comprueba su manifiesto y sus límites |
| `typetype-plugin test plugin.wasm` | Ejecuta las pruebas del manifiesto contra el sitio real |
| `typetype-plugin run plugin.wasm <función> <argumentos>` | Llama a una función e imprime su respuesta |
| `typetype-plugin protocol` | Imprime la [referencia del protocolo](/es/developers/plugins/protocol) |

`run` acepta `search <query> [page]`, `video <url>`, `channel <url> [page]`, `comments <url> [page]`,
`trending [page]`, `resolve <url>` o `playback <playing|paused|stopped> [video url] [title]`. Estas opciones valen
para `validate`, `test` y `run`:

- `-settings settings.json` da los ajustes que pondría un administrador, como `{"instances": ["framatube.org"]}`.
- `-account account.json` da los campos que rellenaría una persona, `{"settings": {...}, "secrets": {...}}`, a un
  [plugin vinculado a cuentas](/es/developers/plugins/account-plugins#test).
- `-v` imprime los registros del plugin, salvo los de las llamadas hechas para una cuenta.

`session` ejecuta un plugin vinculado a cuentas para una persona durante un rato (`-wait`, 30 s por defecto), para
que sus sockets y temporizadores puedan trabajar.

```sh
./typetype-plugin run -settings settings.json plugin.wasm resolve https://framatube.org/w/abc
```

```text
resolve took 3ms
{
  "kind": "video"
}
```

La herramienta muestra cuánto tardaron la carga y cada llamada; el servidor corta una llamada a los 10 segundos.

## En un servidor {#server}

Ejecute su propio servidor (consulte [Servidor](/es/developers/server#build)) y envíe la compilación con
`POST /admin/plugins/upload`, como muestra [Escribir un plugin de servidor](/es/developers/plugins/server-plugin#try).
Luego compruébelo en las apps: búsqueda, un vídeo, un canal, comentarios, tendencias y un enlace pegado en la búsqueda.
Corte la red del sitio o pida un vídeo que no exista para ver sus [errores](/es/developers/plugins/errors) como los vería
un espectador.

## En la CI {#ci}

La CI de la plantilla ejecuta clippy y las pruebas unitarias, compila el `.wasm` y luego ejecuta `validate` y `test` con
la herramienta compilada desde la rama `dev` del servidor, así que un cambio de protocolo aparece antes de que lo
encuentren sus usuarios.
