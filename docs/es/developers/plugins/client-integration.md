# Escribir una integración cliente

Una integración cliente es una aplicación que habla con un servidor TypeType, como las apps oficiales. Esta página
sigue el [complemento de Kodi](https://github.com/TypeType-Video/TypeType-Kodi): inicio de sesión con código, llamadas
a la API, reproducción y la posición guardada en el servidor. Los mismos pasos sirven para cualquier reproductor o
centro multimedia.

## 1. Encontrar la API {#instance}

Pida al espectador solo la dirección del servidor. Pruebe `https://<dirección>/api/instance` y luego
`https://<dirección>/instance`: la primera que responda con `"apiVersion": 1` da la base de la API. Cada ruta de abajo
es relativa a ella.

Detrás del contenedor web, la forma normal de publicar una instancia, la base es siempre `/api`. La dirección sin
`/api` solo sirve para un cliente que llama directamente al puerto del servidor, como `http://localhost:8080`. El
servidor responde ahí con y sin el prefijo, así que un cliente que siempre usa `/api` funciona en ambos casos.

## 2. Iniciar sesión con un código {#device-code}

Escribir una contraseña con el mando es pesado, así que el complemento usa un código:

```text
POST auth/device/start   {"deviceName": "Kodi (salón)"}
-> {"deviceCode": "...", "userCode": "ABCD-EFGH", "expiresIn": 600, "interval": 2}
```

Muestre `userCode` y la página `<instancia>/link`, donde una persona con la sesión iniciada lo introduce. Después
consulte cada `interval` segundos:

```text
POST auth/device/token   {"deviceCode": "..."}
```

| Respuesta | Significado |
| --- | --- |
| `200 {"accessToken": ...}` | Aprobado. El token de renovación llega en la cookie `refresh_token`. |
| `400 authorization_pending`, `authorization_scanned` | Siga consultando. |
| `400 slow_down` | Consulte un segundo más despacio. |
| `400 access_denied` | La persona lo rechazó. |
| `400 expired_token` | El código caducó; vuelva a empezar. |
| `403 device_login_disabled` | El administrador desactivó el inicio de sesión con código. |

Guarde ambos tokens donde solo su app pueda leerlos. Envíe `Authorization: Bearer <accessToken>`; ante un `401`, llame
a `POST auth/refresh` con `{"token": "<token de renovación>"}`, guarde el nuevo token de acceso y la nueva cookie
`refresh_token`, y reintente una vez. `POST auth/logout` con la cookie cierra la sesión.

## 3. Listar vídeos {#lists}

| Menú | Llamada |
| --- | --- |
| Suscripciones | `GET subscriptions/feed?limit=24&cursor=` -> `videos`, `nextpage` |
| Inicio | `GET recommendations/home?service=&limit=24&cursor=` -> `items`, `nextCursor`, `hasMore` |
| Tendencias | `GET trending?service=` |
| Historial | `GET history?limit=60&offset=` |
| Ver más tarde, favoritos | `GET watch-later`, `GET favorites` |
| Listas | `GET playlists`, luego `GET playlists/{id}` |
| Búsqueda | `GET search?q=&service=&nextpage=` -> `items`, `channels`, `nextpage` |
| Canal | `POST channel/page` con `{"url": ..., "nextpage": ...}` |
| Servicios | `GET services` |

`services` lista los servicios integrados (YouTube `0`, Bilibili `5`, NicoNico `6`) y cada servicio de plugin en uso,
desde el id `1000`, con `"kind": "plugin"`, sus `capabilities` y si está `available`. Pase su `id` como `service` para
buscar o navegar en él. Los enlaces de imágenes que empiezan por `/` son relativos a la base de la API.

## 4. Reproducir {#playback}

Kodi reproduce una dirección por vídeo con InputStream Adaptive, así que el complemento elige una por servicio:

| Servicio | Dirección |
| --- | --- |
| YouTube | `sabr/manifest/{videoId}?videoItag=&audioItag=`, un MPD estático sobre una sesión SABR |
| Bilibili | `streams/manifest?url=`, un MPD estático sobre los flujos directos |
| NicoNico | `streams/manifest?url=&format=hls`, un único maestro HLS sobre sus listas separadas |
| Plugin | `hlsUrl` de `streams/plugin?url=`, un enlace firmado de la instancia |

Para YouTube, lea primero los formatos de `streams/youtube/sabr?url=` y elija usted los itags: por defecto el servidor
toma el vídeo de mayor altura, que puede ser VP9 en 4K. El complemento toma el más alto por debajo de un límite que fija
el espectador, H.264 primero a igual altura, y audio AAC. Envíe el token de acceso en las peticiones de manifiesto y de
segmentos.

## 5. Guardar la posición {#progress}

- Antes de reproducir, `GET progress/{url}` (el enlace del vídeo, codificado en porcentaje como un solo segmento de
  ruta) da la posición guardada, o `404`. Ofrezca continuar o empezar de nuevo.
- Al empezar la reproducción, `POST history` con el título, la miniatura, la duración y el canal del vídeo, y `progress`
  en segundos.
- Durante la reproducción y al detenerla, `PUT progress?url=` con `{"position": <milisegundos>}`. El complemento guarda
  cada 10 segundos.
- Omita ambos cuando `GET settings` de la cuenta tenga `disableWatchHistory`.

## 6. Mostrar los errores {#errors}

Cada cuerpo de error tiene un `code`. Cuando respondió un plugin, también tiene `plugin.name`: muestre el mensaje que lo
nombra, como se indica en [Errores](/es/developers/plugins/errors), para que el espectador sepa que la culpa es del
plugin o de su sitio.

## Comprobar {#check}

El complemento separa la lógica que no necesita Kodi (cliente de la API, inicio de sesión, elección del flujo) y la
prueba con dobles:

```sh
python3 -m unittest discover -s tests -t .
python3 tools/build.py
```

`tools/build.py` escribe el zip del complemento y un repositorio de Kodi (`addons.xml`, sumas de verificación) en
`dist/`.

Para publicar una integración, abra una pull request en
[TypeType-Plugins](https://github.com/TypeType-Video/TypeType-Plugins) que añada un archivo en `integrations/`:
consulte [Publicación](/es/developers/plugins/publishing#integrations).
