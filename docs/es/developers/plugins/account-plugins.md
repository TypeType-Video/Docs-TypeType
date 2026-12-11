# Plugins vinculados a una cuenta

La mayoría de los plugins añaden un servicio. Un plugin vinculado a una cuenta hace otra cosa: cada persona lo activa
para sí misma, le da lo que necesita (un ajuste, un token), y el servidor le dice lo que esa persona reproduce. El
plugin actúa entonces por ella en un servicio externo, por ejemplo para mostrar en una página de estado lo que ve.

<div class="tt-diagram" tabindex="0">
<!--@include: @/diagrams/es/06-account-plugins.svg-->
</div>

La [plantilla](https://github.com/TypeType-Video/TypeType-Plugin-Template) incluye un ejemplo completo: compílelo con
`--features account`. Esta página lo sigue.

## Qué cambia para cada uno {#people}

| Quién | Qué hace |
| --- | --- |
| Admin | Instala el plugin, aprueba los hosts a los que puede llegar y le permite recibir lo que reproducen las personas. Hasta entonces nadie puede activarlo. |
| Persona | Abre **Ajustes > Plugins**, lee lo que recibe el plugin y los sitios a los que llega, rellena sus campos y lo activa. |
| Plugin | Recibe los eventos de reproducción de la persona, con los campos que rellenó, y nada más. |

Cambiar sus campos cierra los sockets y temporizadores que tenía abiertos para esa persona; desactivarlo también borra
lo que ella le dio. Las cuentas de invitado no pueden activar estos plugins.

## Lo que ve el plugin {#data}

Cada llamada lleva un `account`:

| Campo | Contenido |
| --- | --- |
| `id` | Un valor opaco, estable para esta persona y este plugin. Otro plugin recibe otro valor; el plugin nunca conoce el nombre, el correo ni el id de servidor de la persona. |
| `settings` | Los campos de tipo `string` y `bool` que rellenó, como cadenas (`"true"` para un bool). |
| `secrets` | Los campos de tipo `secret`. |

Un secreto se cifra en el servidor con `PLUGIN_SECRET_ENCRYPTION_KEY`, nunca se vuelve a mostrar a nadie y solo se da
a este plugin para esta persona. Sin esa clave, el servidor se niega a guardar secretos
(`plugin_secrets_unavailable`). El plugin nunca ve el historial de la persona, otras cuentas, cookies ni tokens de
TypeType.

## El manifiesto {#manifest}

```json
{
  "id": "org.example.status",
  "version": "0.1.0",
  "api": 1,
  "name": "Example status",
  "description": "Shows what you play on a status page, as an example of a plugin linked to accounts.",
  "license": "MIT-0",
  "capabilities": ["playback"],
  "network": { "fetch": ["status.example.org"] },
  "account": {
    "settings": [
      { "key": "token", "label": "Status token", "description": "The token your status page gives you.", "type": "secret" },
      { "key": "show_channel", "label": "Show the channel", "type": "bool", "default": true }
    ]
  }
}
```

- `"capabilities": ["playback"]` lo convierte en un plugin vinculado a cuentas. No declara ninguna función de
  servicio.
- `account.settings` lista como mucho 8 campos, de tipo `string`, `bool` o `secret`. Las claves son letras
  minúsculas, cifras y `_`.
- `network.fetch` lista los hosts a los que llama. Para estos plugins, `tt_http_fetch` también acepta `PUT`, `PATCH` y
  `DELETE`. `network.sockets` lista los hosts con los que puede mantener un WebSocket abierto.

## Eventos de reproducción {#events}

El servidor llama a `playback` con `{account, event}` cuando la persona empieza, pausa, salta, cambia de vídeo o para,
y una vez por minuto mientras nada cambia. Las llamadas para una persona llegan de una en una y en orden.

| Campo de `event` | Significado |
| --- | --- |
| `state` | `playing`, `paused` o `stopped` |
| `videoUrl`, `title`, `channelName`, `channelUrl`, `thumbnailUrl` | Lo que se reproduce; ausente al parar |
| `positionMs`, `durationMs` | Posición y duración; sin duración en un directo |
| `isLive` | Un directo |
| `speed` | La velocidad de reproducción, cuando la app la informa |
| `at` | Cuándo lo recibió el servidor, en milisegundos desde la época |

Los eventos vienen de lo que las apps web, Android, TV y Kodi informan al servidor mientras reproducen. Una app que deja
de informar durante 2 minutos cuenta como parada. El resultado de `playback` se ignora; un informe de error solo se
registra para el admin.

## El ejemplo, en Rust {#example}

La línea de estado, a partir del evento y los ajustes de la persona:

```rust
pub fn status(acct: &AccountRef, ev: &PlaybackEvent) -> Option<String> {
    if ev.state == STOPPED || ev.title.is_empty() {
        return None;
    }
    let mut line = ev.title.clone();
    if acct.settings.get(SHOW_CHANNEL).is_none_or(|v| v == "true") && !ev.channel_name.is_empty() {
        line = format!("{line} - {}", ev.channel_name);
    }
    if ev.state == PAUSED {
        line.push_str(" (paused)");
    }
    Some(line)
}
```

La petición que la envía. El token va en una cabecera y en ningún otro sitio:

```rust
pub fn update(acct: &AccountRef, ev: &PlaybackEvent) -> Result<FetchRequest, Report> {
    let token = acct.secrets.get(TOKEN).filter(|t| !t.is_empty())
        .ok_or_else(|| Report::new(BAD_INPUT, "no token in the account settings"))?;
    Ok(FetchRequest {
        method: "PUT".into(),
        url: format!("https://{HOST}/api/status"),
        headers: BTreeMap::from([
            ("Authorization".into(), format!("Bearer {token}")),
            ("Content-Type".into(), "application/json".into()),
        ]),
        body: serde_json::json!({ "text": status(acct, ev) }).to_string(),
        ..Default::default()
    })
}
```

La exportación que llama el servidor:

```rust
#[plugin_fn]
pub fn playback(Json(req): Json<PlaybackRequest>) -> FnResult<Json<Envelope<Value>>> {
    let done = update(&req.account, &req.event).and_then(|fetch| {
        let Json(resp) = unsafe { tt_http_fetch(Json(fetch)) }
            .map_err(|_| Report::new(UNAVAILABLE, "tt_http_fetch failed"))?;
        outcome(&resp)
    });
    Ok(Json(done.map(|()| serde_json::json!({})).into()))
}
```

`outcome` traduce la respuesta: 2xx está bien, 401 y 403 dan `blocked`, todo lo demás `unavailable`. Su detalle nombra
el estado, nunca la petición, que contiene el token.

## Sockets y temporizadores {#sockets}

Algunos servicios necesitan una conexión que siga abierta. Mientras el plugin funciona para una persona, puede llamar
a estas funciones del host en el espacio de nombres `extism:host/user`. Responden `{"ok": true}` o
`{"ok": false, "error": {code, detail}}`.

| Import | Entrada | Límites |
| --- | --- | --- |
| `tt_socket_open` | `{id, url, headers}` | Una URL `wss://` en el puerto 443 de un host de `network.sockets`; 2 por persona, 200 por plugin |
| `tt_socket_send` | `{id, text}` | 64 KiB por mensaje, 120 por minuto |
| `tt_socket_close` | `{id}` | |
| `tt_timer_set` | `{id, delayMs}` | Se dispara una vez, tras 1 s a 15 min; 8 por persona |
| `tt_timer_clear` | `{id}` | |

Los mensajes llegan a `socket_message` (`{account, socket, text, tooLarge, dropped, closed, reason}`), como mucho
256 KiB cada uno y 120 por minuto. Los temporizadores llaman a `timer` (`{account, timer}`). Cuando el otro extremo
corta un socket, la siguiente apertura espera 1 segundo, doblando hasta 5 minutos; `tt_socket_open` responde
`too_soon` hasta entonces, así que ponga un temporizador en lugar de reintentar enseguida. Sockets y temporizadores
pertenecen a la persona: se cierran cuando desactiva el plugin, cambia sus campos o pasa 10 minutos inactiva sin nada
abierto.

## Probarlo {#test}

```sh
cargo test --features account
cargo build --release --target wasm32-unknown-unknown --features account
```

Dé a la herramienta los campos que rellenaría una persona, en un archivo:

```json
{ "settings": { "show_channel": "true" }, "secrets": { "token": "test-token" } }
```

```sh
./typetype-plugin run -account account.json plugin.wasm playback playing https://example.org/watch/1 "A video"
./typetype-plugin session -account account.json -wait 1m plugin.wasm playing https://example.org/watch/1 "A video"
```

`run` envía un evento. `session` mantiene el plugin en marcha para una persona, para observar sus sockets y
temporizadores; `-gateway host=127.0.0.1:port` envía los sockets de un host aprobado a un servidor WebSocket simple
en su máquina. La herramienta nunca imprime los registros de las llamadas hechas para una cuenta, ni siquiera con
`-v`.

## Publicarlo {#ship}

Ponga `default = ["account"]` bajo `[features]` en `Cargo.toml`, para que la CI y la release construyan este plugin,
y después borre el ejemplo de servicio. La publicación funciona como para cualquier plugin:
[Publicación](/es/developers/plugins/publishing).
