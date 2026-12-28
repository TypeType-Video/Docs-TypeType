# Signals, el servicio de recomendaciones

[TypeType Signals](https://github.com/TypeType-Video/TypeType-Signals) es el servicio opcional que contiene los algoritmos de la
página de inicio. Esta página explica cómo encaja con Server y cómo se escribe un
algoritmo. Para lo que ven los usuarios, lee
[Elegir tu algoritmo](/es/guide/algorithm); para ejecutarlo, lee
[Servicio de recomendaciones](/es/self-hosting/recommender).

## Quién hace qué {#roles}

| | TypeType-Server | Signals |
| --- | --- | --- |
| Cuentas, sesiones, datos de los usuarios | Es su dueño | No tiene ninguno: una petición nunca nombra a un usuario |
| Hablar con YouTube | Obtiene cada vídeo, con su extracción y su caché | Nunca lo hace |
| Bloqueo, filtros familiares | Los aplica a todo lo que vuelve | No puede saltárselos |
| Elegir y ordenar los vídeos | Recurre a su página de inicio integrada | Es dueño de los algoritmos |
| Lo que se conserva | Elecciones, correcciones, opiniones, páginas construidas | Vectores de títulos públicos y catálogo público de vídeos; instantáneas temporales del historial asociadas a una clave |

Server es el único que llama al servicio. Si el servicio no está, va lento o falla,
Server sirve su página de inicio integrada, así que una página de inicio nunca se
rompe.

## Una página de inicio, paso a paso {#flow}

```text
browser ── GET /recommendations/home ─▶ Server
Server  ── POST /v1/history (once, when the history changed) ─▶ Signals
Server  ── POST /v1/plan (snapshot) ─▶ Signals
Server  ◀─ the sources to fetch ───── Signals
Server:    fetches those sources, filters the candidates
Server  ── POST /v1/rank (plan id, candidates) ─▶ Signals
Server  ◀─ rows, reasons, trace ───── Signals
Server:    filters the rows again, keeps the page, serves it in slices
browser ◀─ rows ───────────────────── Server
```

1. **Instantánea.** Server describe a la persona sin nombrarla: el algoritmo que
   eligió y sus ajustes, la hora y el idioma, sus suscripciones, y solo las categorías
   de datos que el algoritmo anuncia y que la persona permite. Un historial largo se
   envía una vez con una clave y después se nombra por esa clave.
2. **Plan.** El algoritmo responde con las fuentes que quiere: el feed de
   suscripciones, los vídeos relacionados con un vídeo dado, los vídeos de un canal,
   una búsqueda, las tendencias o vídeos concretos para reanudar. Cada fuente lleva la
   razón por la que se pidió.
3. **Obtención.** Server obtiene las fuentes, a través de su caché compartida, y
   cuenta cada vídeo que tiene que abrir en el proveedor dentro del límite de la
   instancia.
4. **Clasificación.** El algoritmo puntúa los candidatos y los ordena en filas. Las
   filas nombran los vídeos solo por su URL: el servicio no puede poner en pantalla un
   vídeo que Server no haya obtenido y filtrado.
5. **Segundo filtro.** Server vuelve a aplicar el bloqueo y los filtros familiares a
   las filas. Un error en un algoritmo no puede mostrar un vídeo bloqueado.

Una página que no está lista dentro del plazo de Server se sustituye por la página de
inicio integrada en esa visita, y sigue construyéndose para la siguiente.

## Los siguientes Shorts, paso a paso {#shorts}

Los Shorts se resuelven en un solo viaje de ida y vuelta, porque alguien está
desplazándose: Server espera 150 ms como máximo.

```text
app     ── POST /recommendations/shorts/next (what was just played) ─▶ Server
Server:    keeps the viewings, gathers Shorts it already has
Server  ── POST /v1/shorts/next (viewings, candidates) ─▶ Signals
Server  ◀─ Shorts in order, reasons, what to fetch ────── Signals
Server:    filters them again, completes the page if some are missing
app     ◀─ Shorts ─────────────────────────────────────── Server
Server:    fetches what Signals asked for, for the next request
```

1. **Una petición lo contiene todo.** Los últimos 300 Shorts vistos como máximo, y hasta
   300 Shorts que Server ya tiene a mano. Signals no recuerda nada entre dos peticiones:
   lo que aprendió de la persona está en `memory`, que Server guarda y le devuelve tal cual.
   Reiniciarlo en mitad de una visita no cambia nada. `key` es el número que
   Server da a un Short.
2. **Signals elige y ordena.** Los Shorts se nombran por su URL, entre los que recibió.
   Un Short que no recibió se ignora.
3. **Signals dice qué obtener.** Los temas y canales que pide sirven para la petición
   *siguiente*, mediante estantes comunes a todos y con el mismo límite de peticiones al
   proveedor. De un canal, Server también pregunta a YouTube qué reproduce después de su
   Short más reciente. Nadie espera al proveedor mientras se desplaza.
4. **Server tiene la última palabra.** Lo ya visto, bloqueado, oculto o no permitido se
   retira después de Signals, y la elección de Server completa lo que falte.
5. **Algunos Shorts se miran.** Un título suele decir poco: Signals nombra algunos Shorts en
   `pictures`, y Server le envía tres imágenes pequeñas de cada uno, una sola vez para
   todos. Signals guarda números sobre lo que muestran, nunca las imágenes.
   `RECOMMENDER_PICTURES=0` lo desactiva.

Una petición tiene este aspecto:

```json
{
  "now": 1798365600000,
  "seed": 42,
  "limit": 6,
  "watches": [
    { "key": 101, "title": "Hand cut dovetail", "channel_url": "https://www.youtube.com/channel/UCa",
      "subject": "woodworking", "duration_s": 32, "watched_s": 41, "at": 1798365540000 },
    { "key": 102, "title": "Easy bread", "channel_url": "https://www.youtube.com/channel/UCb",
      "subject": "bread", "duration_s": 25, "watched_s": 1.2, "refused": true, "at": 1798365572000 }
  ],
  "finished": [],
  "recent": [],
  "candidates": [
    { "key": 103, "url": "https://www.youtube.com/shorts/aaaaaaaaaaa", "title": "A Japanese joint",
      "channel_url": "https://www.youtube.com/channel/UCc", "subject": "woodworking",
      "gain": 0.8, "views": 120000, "uploaded": 1798000000000 }
  ],
  "interests": ["joinery"],
  "hidden": [],
  "channels": ["https://www.youtube.com/channel/UCd"],
  "memory": ""
}
```

Y su respuesta. `kind` es `taste`, `subject`, `channel`, `followed` o `discovery`:

```json
{
  "videos": [
    { "url": "https://www.youtube.com/shorts/aaaaaaaaaaa",
      "reason": { "kind": "subject", "about": "woodworking" } }
  ],
  "subjects": ["woodworking", "joinery", "dovetail", "hand"],
  "channels": ["https://www.youtube.com/channel/UCa", "https://www.youtube.com/channel/UCd"],
  "pictures": ["https://www.youtube.com/shorts/aaaaaaaaaaa"]
}
```

Cada veinte Shorts vistos, más o menos, la respuesta trae también una nueva `memory`, que
sustituye a la anterior.

Cuando Signals no está, está desactivado, tarda o falla, Server elige la página por sí
mismo. Tras tres fallos seguidos deja a Signals en reposo un minuto y luego lo prueba con
una sola petición. Una versión de Signals sin esta ruta queda en reposo diez minutos.
Mientras tanto, Server mantiene al día su propia idea de los gustos de la persona, de modo
que su elección es buena desde la primera página.

Los Shorts vistos y esa memoria solo se guardan para quienes usan Signals y le permiten leer sus Shorts.
Desaparecen cuando la persona borra lo aprendido de los Shorts o desactiva Signals.

## Una página de inicio sin música {#music}

Una persona puede dejar la música fuera de su página de inicio, en los ajustes de su
cuenta. Server decide qué es música; Signals la deja fuera de la página y llena el
espacio con lo demás.

1. **Server dice qué es música.** Un título escrito como música (vídeo oficial, letra,
   mix, actuación en directo) es música. Si no, decide la categoría que dio YouTube
   cuando alguien de la instancia abrió el vídeo, después lo que YouTube dijo de los
   demás vídeos de su canal, y después la insignia de artista del canal. Las reacciones,
   las clases y los documentales sobre música no son música.
2. **La instantánea lleva la elección.** `overrides.hide_music` vale `true`, y cada
   vídeo visto del historial lleva `music: true` cuando es música. El algoritmo Signals
   parte entonces de los demás intereses de la persona: ningún vídeo junto a una canción
   vista, ninguna búsqueda sobre un tema hecho de música, ningún catálogo de un canal
   visto por su música.
3. **Los candidatos van marcados.** Cada candidato que es música lleva `music: true`. El
   algoritmo los deja fuera antes de llenar las filas, con `music` como motivo en la
   traza: la página es tan larga como sin el ajuste.
4. **Reanudar no cambia.** Las filas que continúan o repiten lo que la persona vio
   conservan su música.
5. **Server tiene la última palabra.** Quita de la respuesta la música que haya quedado
   fuera de esas dos filas: una versión de Signals que no conoce el ajuste no puede
   mostrarla.

Ocultar no es bloquear: la música sigue reproduciéndose, y sigue en la búsqueda, el feed
de suscripciones, el historial, las listas y los vídeos junto al que se está viendo. Sin
Signals, la página de inicio integrada deja fuera los mismos vídeos.

La elección en una instantánea, un vídeo visto en un historial y un candidato:

```json
{ "overrides": { "hide_music": true } }
```

```json
{ "id": "history:42", "video_url": "https://www.youtube.com/watch?v=aaaaaaaaaaa",
  "channel_url": "https://www.youtube.com/channel/UCa",
  "title": "A band - A song (Official Video)", "watched_at": 1798365540000, "music": true }
```

```json
{ "url": "https://www.youtube.com/watch?v=bbbbbbbbbbb",
  "title": "A band - Another song (Lyrics)", "music": true }
```

Los tres campos son opcionales: un Server más antiguo no envía ninguno, y Signals
entonces no cambia nada.

## Rutas del servicio {#routes}

Todas las rutas salvo `/health` requieren la cabecera `X-Internal-Token`, el secreto
compartido con Server.

| Ruta | Función |
| --- | --- |
| `GET /health` | Disponibilidad y versión |
| `GET /version` | Versión, revisión y fecha de compilación, como las da todo servicio de TypeType |
| `GET /v1/algorithms` | Los algoritmos, sus textos, los datos que lee cada uno y cada ajuste con sus límites y su valor por defecto. La interfaz se construye a partir de esta respuesta: un algoritmo nuevo no requiere ningún cambio en el frontend. |
| `POST /v1/history` | Un historial y los «me gusta» con una clave elegida por Server, en una llamada o en varias partes |
| `POST /v1/catalogue` | Lo que los vídeos abiertos en la instancia dicen de sí mismos (título, canal, categoría, palabras clave, comienzo de la descripción), por lotes, sin relación con quién los abrió |
| `POST /v1/plan` | Entra la instantánea, salen las fuentes que hay que obtener |
| `POST /v1/rank` | Entran los candidatos, salen las filas con sus razones, y la traza cuando se pide |
| `POST /v1/shorts/next` | Entran los últimos Shorts vistos y los candidatos, salen los siguientes Shorts con sus razones y lo que hay que obtener |
| `POST /v1/shorts/pictures` | Entran tres imágenes pequeñas de los Shorts que nombró, no sale nada |
| `POST /v1/profile` | Lo que el algoritmo deduce de una instantánea: intereses, canales, vídeos recientes |
| `POST /v1/topics` | Para una lista de títulos, el interés al que pertenece cada uno |

Un plan o un historial que el servicio ya no conserva recibe un `409`; Server lo
vuelve a enviar. Las formas exactas son los modelos de [`recommender/contract.py`](https://github.com/TypeType-Video/TypeType-Signals/blob/dev/recommender/contract.py) y de los archivos
`contract_*.py` que están junto a él.

## Reglas que sigue todo algoritmo {#principles}

1. **Dice lo que lee.** Un algoritmo lista las categorías de datos que usa, y el motor
   quita las demás de la instantánea antes de llamarlo. «Nunca lee tu historial» es
   cierto por construcción.
2. **Cada ajuste está expuesto.** Cada peso, umbral, tope y tiempo de atenuación se
   declara con su tipo, sus límites y su valor por defecto, y se muestra al usuario.
3. **Cada fila tiene una razón.** Una fila lleva el tipo de razón y el elemento o la
   conclusión que hay detrás; cada vídeo lleva lo que lo trajo.
4. **Las conclusiones se muestran.** Lo que se dedujo (intereses, canales, vídeos
   recientes) sale del mismo código que clasifica, con el origen de cada conclusión.
5. **Las decisiones del usuario mandan.** Los intereses ocultos o fijados, los canales
   ignorados y los elementos excluidos se respetan en todos los algoritmos.
6. **El azar se declara.** Un algoritmo que sortea lo dice y toma una semilla: la
   misma semilla y los mismos datos dan la misma página.
7. **Un solo camino de código.** El perfil y la traza que ve un usuario salen del
   cálculo que construyó su página. No hay una explicación aparte.

## Escribir un algoritmo {#write}

Un algoritmo es un archivo en `recommender/algorithms/`. Declara su nombre y sus
textos, los datos que lee, sus ajustes, e implementa dos pasos: planificar las fuentes
y después clasificar los candidatos en filas. Regístralo en `recommender/registry.py`.

Parte de [`subscriptions.py`](https://github.com/TypeType-Video/TypeType-Signals/blob/dev/recommender/algorithms/subscriptions.py), el más pequeño, y lee primero [`CONTRIBUTING.md`](https://github.com/TypeType-Video/TypeType-Signals/blob/dev/CONTRIBUTING.md): explica cómo se escribe el
código y cómo demostrar que un cambio no alteró ninguna página.

```sh
docker compose up -d --build
uv run pytest
```

El primer comando arranca el servicio en el puerto `8190` con su propia base de datos
y su propia caché. Las pruebas usan un sustituto del modelo de lenguaje basado en el
hash de las palabras, así que no necesitan ninguna descarga.

## Cómo lee Signals un historial {#signals}

La familia Signals (Signals, channels, videos, mix) comparte una misma lectura del
historial:

- **Canales.** Un canal cuenta por los vídeos distintos que se vieron de él, con una
  atenuación a la mitad cada 30 días. Los minutos vistos no cuentan.
- **Intereses.** Los títulos de los vídeos vistos hasta el final se comparan por su
  significado con un modelo multilingüe de frases, y se agrupan cuando están lo
  bastante cerca en promedio. Un grupo lleva el nombre de las palabras que comparten
  sus títulos. Los títulos que no dicen nada sobre un tema se dejan fuera.
- **Vídeos recientes.** Un vídeo recién visto orienta la página de inmediato; su
  efecto se reduce a la mitad con el tiempo y se detiene tras unas horas.

Los Shorts se registran por separado y, por defecto, no influyen en las recomendaciones de vídeos normales.
En la familia Signals, **Let Shorts shape the home page** está desactivado por defecto;
al activarlo, los Shorts también pueden influir en los vídeos normales del feed.

El modelo se ejecuta localmente en el servicio, en la CPU. Se descarga una vez en el
primer arranque y después no se envía nada a terceros.

## Versiones {#versions}

Signals sigue el [versionado semántico](https://semver.org). Un parche no cambia
ninguna página, una versión menor puede cambiar lo que muestran las páginas o añadir
ajustes, y una versión mayor cambia el contrato con Server. Mientras el número empiece
por 0, todo puede cambiar todavía. La versión que se ejecuta en una instancia se
muestra en su página About.

El servicio tiene licencia GNU Affero General Public License, versión 3.

## Referencias {#source-references}

- [Repositorio de Signals](https://github.com/TypeType-Video/TypeType-Signals)
- [Modelos del contrato](https://github.com/TypeType-Video/TypeType-Signals/blob/dev/recommender/contract.py)
- [Integración del servicio en Server](https://github.com/TypeType-Video/TypeType-Server/blob/dev/internal/recommender/client.go)
