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
| Admin | Instala el plugin, aprueba los hosts a los que puede llegar y responde a cada [permiso](#permissions) que pide. |
| Persona | Abre **Ajustes > Plugins**, lee lo que recibe el plugin y los sitios a los que llega, rellena sus campos y lo activa. Vuelve a aceptar cuando una actualización pide más. |
| Plugin | Recibe lo que el admin y la persona han permitido, con los campos que rellenó, y nada más. |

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
(`plugin_secrets_unavailable`). El plugin nunca ve otras cuentas, cookies ni tokens de TypeType, y solo lee el
historial de la persona con el permiso de abajo.

## Permisos {#permissions}

| Permiso | Cómo lo pide el manifiesto | Qué da |
| --- | --- | --- |
| `playback` | `"capabilities": ["playback"]` | Lo que la persona reproduce, en el momento |
| `history` | `"history": true` en `account` | Lo que ya vio, [página a página](#history) |
| `audio` | `"capabilities": ["audio"]` | El [sonido de lo que la persona reproduce](#sound), unos segundos antes |
| `local` | `network.local` | Un servicio de la [red del admin](#local) |

El admin responde a cada uno al instalar, y puede retirarlo después desde la fila del plugin: se detiene al instante.
Cada persona acepta luego lo que le concierne. Cuando una actualización pide más, se pregunta primero al admin y luego
a cada persona; hasta que acepta, el plugin no recibe nada nuevo sobre ella.

Cualquiera puede rechazarse, así que el resto debe seguir funcionando: sin el historial, el ejemplo sigue mostrando el
estado.

## El manifiesto {#manifest}

```json
{
  "id": "org.example.status",
  "version": "0.1.0",
  "api": 1,
  "name": "Example status",
  "description": "Shows what you play and what you watched this week on a status page, as an example of a plugin linked to accounts.",
  "license": "MIT-0",
  "capabilities": ["playback"],
  "network": { "fetch": ["status.example.org"] },
  "account": {
    "history": true,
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
- `"history": true` en `account` pide el historial. No lo ponga si el plugin no lo necesita.
- `network.fetch` lista los hosts a los que llama. Para estos plugins, `tt_http_fetch` también acepta `PUT`, `PATCH` y
  `DELETE`. `network.sockets` lista los hosts con los que puede mantener un WebSocket abierto.

## Eventos de reproducción {#events}

El servidor llama a `playback` con `{account, event}` cuando la persona empieza, pausa, salta, cambia de vídeo o para,
y una vez por minuto mientras nada cambia. Las llamadas para una persona llegan de una en una y en orden.

| Campo de `event` | Significado |
| --- | --- |
| `session` | Un valor opaco para una reproducción en un dispositivo. Dos dispositivos de la misma persona dan dos sesiones, cada una con su parada |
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
pub fn update(acct: &AccountRef, ev: &PlaybackEvent, week: Option<&Week>) -> Result<FetchRequest, Report> {
    let token = acct.secrets.get(TOKEN).filter(|t| !t.is_empty())
        .ok_or_else(|| Report::new(BAD_INPUT, "no token in the account settings"))?;
    Ok(FetchRequest {
        method: "PUT".into(),
        url: format!("https://{HOST}/api/status"),
        headers: BTreeMap::from([
            ("Authorization".into(), format!("Bearer {token}")),
            ("Content-Type".into(), "application/json".into()),
        ]),
        body: serde_json::json!({ "text": status(acct, ev), "week": week }).to_string(),
        ..Default::default()
    })
}
```

La exportación que llama el servidor:

```rust
#[plugin_fn]
pub fn playback(Json(req): Json<PlaybackRequest>) -> FnResult<Json<Envelope<Value>>> {
    let week = if req.event.state == STOPPED { None } else { week(&req) };
    let done = update(&req.account, &req.event, week.as_ref()).and_then(|fetch| {
        let Json(resp) = unsafe { tt_http_fetch(Json(fetch)) }
            .map_err(|_| Report::new(UNAVAILABLE, "tt_http_fetch failed"))?;
        outcome(&resp)
    });
    Ok(Json(done.map(|()| serde_json::json!({})).into()))
}
```

`outcome` traduce la respuesta: 2xx está bien, 401 y 403 dan `blocked`, todo lo demás `unavailable`. Su detalle nombra
el estado, nunca la petición, que contiene el token.

## Historial {#history}

`tt_history` lee lo que la persona vio, de lo más reciente a lo más antiguo. Solo funciona mientras el plugin se ejecuta
para esa persona, y solo devuelve su propio historial.

| | |
| --- | --- |
| Entrada | `{cursor, limit}`: 25 elementos por defecto, 50 como máximo. Envíe el `nextCursor` de la última página para obtener la siguiente |
| Respuesta | `{items, nextCursor}`; sin `nextCursor`, es el final |
| Elemento | `videoUrl`, `title`, `channelName`, `channelUrl`, `thumbnailUrl`, `durationMs`, `progressMs`, `watchedAt` |
| Límites | 30 páginas por minuto para una persona, 600 para el plugin |

Si no puede, responde `{"error": {code, detail}}`: `permission_denied` (el admin o la persona lo rechazó),
`history_off` (la persona no guarda historial), `rate_limited`, `bad_request` o `unavailable`. Un vídeo que la persona
borra desaparece también de las páginas siguientes.

El ejemplo cuenta los vídeos de los últimos 7 días y busca el canal más visto. Se detiene en la primera página que llega
más atrás:

```rust
pub fn week(now: i64, mut read: impl FnMut(&HistoryRequest) -> HistoryPage) -> Option<Week> {
    let (mut videos, mut channels) = (0, BTreeMap::<String, usize>::new());
    let mut ask = HistoryRequest { limit: PAGE, ..Default::default() };
    for _ in 0..MAX_PAGES {
        let page = read(&ask);
        if page.error.is_some() {
            return None;
        }
        let all = page.items.len();
        let recent = page.items.into_iter().filter(|v| v.watched_at > now - WEEK_MS);
        let before = videos;
        for video in recent {
            videos += 1;
            *channels.entry(video.channel_name).or_default() += 1;
        }
        if page.next_cursor.is_empty() || videos - before < all {
            break;
        }
        ask.cursor = page.next_cursor;
    }
    channels.remove("");
    let most = channels.into_iter().max_by_key(|(_, times)| *times);
    Some(Week { videos, channel: most.map(|(name, _)| name).unwrap_or_default() })
}
```

Guarda el resultado 10 minutos con `tt_kv_set`, en vez de volver a leer el historial en cada evento.

## Un servicio de la red local {#local}

Un plugin puede llamar a un servicio que el admin ejecuta junto a TypeType. La dirección nunca está en el manifiesto: el
admin la escribe como `host:port` en un ajuste de tipo `list`.

```json
"network": { "local": ["setting:service"] },
"settings": [{ "key": "service", "label": "Service address (host:port)", "type": "list" }]
```

El plugin lee ese ajuste y llama a `http://host:port/...` con `tt_http_fetch`. El admin ve la dirección completa y la
aprueba como un host; cambiarla vuelve a preguntar.

- Solo ese nombre y ese puerto exactos. Sin comodines ni redirecciones.
- Se rechazan con `refused_address`, aunque estén aprobados: el propio servidor, los servicios que usa TypeType, las
  direcciones de metadatos de las nubes y las direcciones públicas. El nombre se comprueba en cada conexión.
- Una dirección que el admin no aprobó, o que retiró, responde `forbidden_host`.

## El sonido de un vídeo {#sound}

Un plugin con `"capabilities": ["audio"]` puede silenciar partes de lo que una persona reproduce. El servidor llama a
`audio` con `{account, clip}` una vez por cada fragmento de unos 10 segundos, antes de que el reproductor lo necesite,
y espera los momentos que hay que silenciar. Todo lo demás queda igual, byte a byte.

| Campo de `clip` | Significado |
| --- | --- |
| `videoUrl`, `piece` | El vídeo y el número de este fragmento |
| `startMs`, `endMs` | Dónde está el fragmento en el vídeo |
| `leadMs` | Cuánto sonido hay antes de `startMs`, hasta 5 segundos que el plugin ya tenía, para oír entera una palabra cortada entre dos fragmentos |
| `language` | El idioma de la pista, cuando se conoce |
| `waiting` | El reproductor necesita este fragmento ahora: responde lo antes posible |
| `deadlineMs` | El tiempo que queda. Una respuesta posterior se pierde |

El plugin nunca tiene el sonido. Le dice al servidor adónde enviarlo, con un `form` en `tt_http_fetch`, que solo
funciona con una [dirección local](#local): cada campo es un `{name, value}`, y uno de ellos,
`{name, fileName, sound: true}`, es el propio fragmento, en AAC.

```rust
#[plugin_fn]
pub fn audio(Json(req): Json<AudioRequest>) -> FnResult<Json<Envelope<AudioAnswer>>> {
    let fetch = FetchRequest {
        method: "POST".into(),
        url: format!("http://{}/v1/audio/transcriptions", service()),
        form: vec![
            FormField { name: "response_format".into(), value: "verbose_json".into(), ..Default::default() },
            FormField { name: "file".into(), file_name: "piece.aac".into(), sound: true, ..Default::default() },
        ],
        ..Default::default()
    };
    let Json(resp) = unsafe { tt_http_fetch(Json(fetch)) }?;
    Ok(Json(moments(&req.clip, &resp).into()))
}
```

También puede leer los subtítulos automáticos del vídeo con `tt_captions`, para comprobar lo que ha oído o para responder
sin el servicio. Pídelos una vez con `waitMs: 0` en cuanto empiece la llamada: la primera petición para un vídeo hace que
el servidor los descargue. `ready` sigue en false hasta que llegan, y cuando el vídeo no tiene. Cada palabra lleva su
tiempo, y `[ __ ]` sustituye a una palabra que YouTube oculta.

La respuesta es `{"mute": [{"startMs", "endMs"}]}`, en el reloj del vídeo, con un máximo de 200 momentos dentro del
fragmento. Guarda las respuestas con `tt_kv_set`: un fragmento tiene el mismo número y los mismos tiempos en cada
reproducción.

- Vídeos de YouTube y VOD de Twitch: ni directos ni clips. Twitch no tiene subtítulos: `ready` sigue en false.
- Un reproductor que espera recibe el sonido real al cabo de 3 segundos. Justo antes, lo que el plugin espera termina
  con `timeout`, para que pueda responder con lo que tiene. Es inmediato si demasiados fragmentos esperan su turno. Un
  error o una respuesta sin sentido también deja el sonido real: un plugin nunca detiene la reproducción.
- Tras 3 fallos seguidos, el servidor deja de preguntar durante un minuto, y luego el doble cada vez, hasta 8 minutos.
- 60 fragmentos por minuto para una persona, 600 para el plugin, 2 a la vez por sesión.
- El servidor no escribe el sonido ni en el disco ni en sus registros.

Pruébalo con un archivo: `./typetype-plugin audio plugin.wasm sonido.aac` muestra los momentos, y
`-captions archivo.vtt` da al plugin subtítulos para leer.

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
temporizadores; `-gateway host=127.0.0.1:port` envía los sockets de un host aprobado a un servidor WebSocket simple en
su máquina, y `-history history.json` da a `tt_history` una lista de elementos que leer. La herramienta nunca imprime
los registros de las llamadas hechas para una cuenta, ni siquiera con `-v`.

## Publicarlo {#ship}

Ponga `default = ["account"]` bajo `[features]` en `Cargo.toml`, para que la CI y la release construyan este plugin,
y después borre el ejemplo de servicio. La publicación funciona como para cualquier plugin:
[Publicación](/es/developers/plugins/publishing).
