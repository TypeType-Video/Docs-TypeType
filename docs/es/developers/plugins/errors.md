# Errores

Cuando un plugin falla, tres personas necesitan cosas distintas. El **espectador** necesita saber que no es culpa de
TypeType y si vale la pena reintentar. El **administrador** necesita el detalle. El **autor** necesita saber qué código
informar.

## Lo que informa un plugin {#report}

Una función devuelve su resultado o un error con uno de cinco códigos, y un detalle para el administrador:

| Código | Cuándo |
| --- | --- |
| `not_found` | El vídeo, el canal o la página no existe en el sitio. |
| `blocked` | El sitio se negó: muro de inicio de sesión, región, límite de peticiones. |
| `unavailable` | El sitio está caído, lento o respondió algo que el plugin no sabe leer. |
| `bad_input` | La petición no tiene sentido para este plugin, como un enlace que no es suyo. |
| `unsupported` | El plugin no ofrece esta función. |

Cualquier otro código se trata como un fallo del plugin (`plugin_invalid_output`).

## Lo que reciben las apps {#api}

El servidor lo convierte en un error de la API con un `code` estable, el plugin que respondió y si reintentar ayuda:

```json
{
  "error": "upstream_unavailable",
  "code": "upstream_unavailable",
  "source": "upstream",
  "plugin": {"id": "video.typetype.peertube", "name": "PeerTube", "version": "1.0.0"},
  "retryable": true,
  "requestId": "..."
}
```

Las apps muestran estos mensajes en su idioma, con el nombre del plugin; aquí aparece el texto en inglés.

| Código de la API | HTTP | Origen | Reintentable | Lo que lee el espectador |
| --- | --- | --- | --- | --- |
| `upstream_not_found` | 404 | `not_found` | no | This no longer exists on the site PeerTube reads from. |
| `upstream_blocked` | 502 | `blocked` | no | The site PeerTube reads from refused the request. |
| `upstream_unavailable` | 503 | `unavailable` | sí | The site PeerTube reads from is not answering right now. |
| `plugin_bad_input` | 400 | `bad_input` | no | PeerTube does not understand this link or request. |
| `plugin_unsupported` | 400 | `unsupported` | no | PeerTube does not offer this. |
| `plugin_timeout` | 504 | límite de tiempo alcanzado | sí | PeerTube took too long to answer. Try again in a moment. |
| `plugin_error` | 502 | caída, límite de memoria | no | PeerTube failed on this request. The problem is in the plugin, not in TypeType. |
| `plugin_invalid_output` | 502 | respuesta ilegible para el servidor | no | Igual que `plugin_error`. |
| `plugin_disabled` | 503 | en pausa o en cuarentena | sí | PeerTube is paused on this server after repeated failures. Try again later. |

Un error reintentable también lleva `Retry-After: 5`.

## Lo que cuenta contra el plugin {#breaker}

Solo los fallos de los que es responsable el propio plugin mueven su cortacircuitos: `plugin_timeout`, `plugin_error` y
`plugin_invalid_output`. Un vídeo que no existe, un sitio caído o una petición incorrecta no cuentan. Tras cinco fallos
así seguidos, el plugin se pausa un minuto, una pausa que se duplica hasta quince minutos; pausado cinco veces en una
hora, pasa a cuarentena hasta que un administrador lo vuelva a activar.

## Lo que ve el administrador {#admin}

La consola de administración muestra, para cada plugin, su estado, sus llamadas, errores y tiempo de respuesta, y el
último error con su código, origen, detalle e identificador de petición. El mismo identificador está en el registro del
servidor, así que se puede rastrear el aviso de un espectador.

Las acciones de administración tienen sus propios códigos:

| Código | HTTP | Significado |
| --- | --- | --- |
| `plugin_approval_required` | 409 | Envíe la misma petición con `"approve"` igual a la política de la respuesta. Ponga en su `denied` los permisos que rechaza. |
| `plugin_host_taken` | 409 | Otro plugin activo ya posee los enlaces de `host`. |
| `community_warning_not_acknowledged` | 400 | Activar una fuente de la comunidad exige aceptar la advertencia. |
| `plugin_not_installed` | 404 | No hay ningún plugin con ese id. |
| `plugin_no_previous_version` | 409 | No hay versión anterior a la que volver. |
| `plugin_change_failed` | 422 | El plugin no se cargó, no pasó sus pruebas de manifiesto o incumplió una regla; `error` dice cuál. |
