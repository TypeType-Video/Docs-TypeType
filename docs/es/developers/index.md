# Desarrolladores

Esta sección es para quienes modifican TypeType o construyen sobre él: el servidor, las apps, el motor de reproducción
y los plugins. Para administrar una instancia, consulte [Autoalojamiento](/es/self-hosting/introduction); para ver
vídeos, la [Guía del usuario](/es/guide/).

## Los componentes {#components}

| Componente | Repositorio | Lenguaje | Función |
| --- | --- | --- | --- |
| Servidor | [TypeType-Server](https://github.com/TypeType-Video/TypeType-Server) | Go | API, extracción, sesiones de reproducción, cuentas, plugins |
| Token | [TypeType-Token](https://github.com/TypeType-Video/TypeType-Token) | TypeScript (Bun) | Tokens PO de YouTube, descifrado del reproductor, metadatos de las sesiones SABR |
| Aplicación web | [TypeType-Frontend](https://github.com/TypeType-Video/TypeType-Frontend) | TypeScript (React) | El sitio, su reproductor, la consola de administración |
| Reproductor | [TypeType-Player](https://github.com/TypeType-Video/TypeType-Player) | TypeScript | `@typetype/mse`, el motor de reproducción SABR de la aplicación web |
| App de TV | [TypeType-TV](https://github.com/TypeType-Video/TypeType-TV) | Kotlin | Cliente de Android TV |
| App de Android | [TypeType-Android](https://github.com/TypeType-Video/TypeType-Android) | Kotlin | Cliente para móvil y tableta |
| Live | [TypeType-Live](https://github.com/TypeType-Video/TypeType-Live) | Go | Directos y chat de Twitch |
| Complemento de Kodi | [TypeType-Kodi](https://github.com/TypeType-Video/TypeType-Kodi) | Python | Cliente de Kodi |
| App de iOS | [TypeType-IOS](https://github.com/TypeType-Video/TypeType-IOS) | Swift | Cliente de iPhone y iPad |
| App de tvOS | [TypeType-tvOS](https://github.com/TypeType-Video/TypeType-tvOS) | Swift | Cliente de Apple TV |
| Downloader | [TypeType-Downloader](https://github.com/TypeType-Video/TypeType-Downloader) | Go | Tareas de descarga, muxing, almacenamiento |
| Recommender | [TypeType-Recommender](https://github.com/TypeType-Video/TypeType-Recommender) | Python | Orden opcional de la portada, experimental |
| Signals | [TypeType-Signals](https://github.com/TypeType-Video/TypeType-Signals) | Investigación | Estudios para las recomendaciones, no es un servicio |
| Stack | [TypeType](https://github.com/TypeType-Video/TypeType) | Compose, shell | Los archivos Compose, el instalador y el script de release |
| Plugins | [TypeType-Plugins](https://github.com/TypeType-Video/TypeType-Plugins) | Índice TOML | La lista de plugins que un servidor puede instalar |

El servidor Kotlin, [TypeType-Server-Kotlin](https://github.com/TypeType-Video/TypeType-Server-Kotlin), todavía hace funcionar
instalaciones antiguas. El servidor Go responde a la misma API con la misma base de datos, así que cada cliente funciona
con ambos; el trabajo nuevo se hace en Go.

## Cómo se comunican {#how-they-talk}

```mermaid
flowchart LR
    W[Aplicación web] -->|/api| S[Servidor]
    TV[TV, Android, Kodi] -->|/api| S
    S --> P[(PostgreSQL)]
    S --> D[(Dragonfly)]
    S -->|tokens, descifrado| T[Token]
    S -->|Twitch| L[Live]
    S -->|WebAssembly| X[Plugins]
    S -->|tareas| DL[Downloader]
    S -.->|opcional| R[Recommender]
    S -->|extracción, medios| Y[YouTube, Bilibili, NicoNico]
```

Los clientes solo hablan con el servidor, nunca con YouTube ni con otro sitio. El servidor guarda las cuentas y los
ajustes en PostgreSQL, y el estado de corta duración (sesiones SABR, cachés, códigos de inicio de sesión) en Dragonfly.

## Una reproducción de YouTube {#youtube-playback}

1. El cliente pide el vídeo a `/streams/youtube/sabr?url=`: título, formatos y sus itags.
2. El servidor obtiene los metadatos de la sesión y un token PO de Token, y abre una sesión SABR con YouTube.
3. La aplicación web la reproduce con `@typetype/mse`; la app de TV, con su propia fuente SABR de Media3. Ambas piden al
   servidor los segmentos de inicialización y de medios de los itags elegidos, y el servidor los transmite desde YouTube.
4. Los reproductores que solo abren una dirección, como Kodi, usan `/sabr/manifest/{videoId}`: un MPD estático sobre la
   misma sesión.

[Reproducción y descargas](/es/project/playback) describe en detalle la sesión, los búferes y la recuperación.

## Una reproducción de Bilibili o NicoNico {#provider-playback}

El servidor extrae los flujos directos y los devuelve mediante enlaces `/media/` que él mismo retransmite, así que la
dirección del espectador nunca llega al sitio. Las apps web y de TV reproducen juntas las pistas de vídeo y audio. Kodi
usa `/streams/manifest?url=`: un MPD estático sobre los flujos directos, o con `format=hls` un único maestro HLS sobre
las listas separadas de NicoNico.

## Cuentas y sincronización {#accounts}

Cada cliente inicia sesión en el mismo servidor, con contraseña, OIDC o un código desde otro dispositivo con la sesión
iniciada (`/auth/device/start`, y luego `/link?code=` en la web). Historial, progreso, suscripciones, listas y ajustes
viven en el servidor, así que un vídeo empezado en la TV continúa en la web. Un cliente guarda su posición con
`PUT /progress?url=` y su historial con `POST /history`.

## Glosario {#glossary}

| Término | Significado |
| --- | --- |
| SABR | El protocolo de streaming de YouTube: el reproductor pide el siguiente tramo con el estado de su búfer, en lugar de direcciones de segmentos fijas. |
| Sesión SABR | Lo que el servidor guarda por reproducción (`/sabr/playback/*`): el vídeo, sus formatos, la posición y el estado de reproducción que devolvió YouTube. |
| PO token | Token Proof of Origin que YouTube pide en cada reproducción. Token lo genera; el servidor lo adjunta. |
| Atestación | La comprobación que hace YouTube para emitir PO tokens. Cuando falla, YouTube sirve vistas previas cortas o rechaza el vídeo. |
| itag | El número que YouTube da a cada formato (resolución, códec, audio o vídeo). |
| Código de dispositivo | Inicio de sesión en una TV o en Kodi con un código aprobado desde un teléfono u ordenador con sesión iniciada. |
| Plugin | Un módulo WebAssembly que el servidor ejecuta para añadir un servicio o actuar por una cuenta; nunca se ejecuta en un cliente. |
| Plugin vinculado a una cuenta | Un plugin que recibe lo que reproduce una persona, después de que lo active y lo vincule con un secreto. |
| RC | Release candidate: la próxima versión, publicada para probarla antes de que sea una release. |

## Siguientes pasos {#next}

- [Primeros pasos](/es/developers/getting-started): toda la stack en su máquina.
- [Servidor](/es/developers/server), [Referencia de la API](/es/developers/api), [Aplicación web](/es/developers/frontend),
  [Reproductor](/es/developers/player), [Live y Token](/es/developers/live-and-token),
  [Downloader, Recommender y Signals](/es/developers/services).
- [Apps de TV y Android](/es/developers/apps), [Apps de iOS y tvOS](/es/developers/apple),
  [Complemento de Kodi](/es/developers/kodi).
- [Plugins](/es/developers/plugins/): añadir un servicio al servidor, actuar por una cuenta o escribir un cliente nuevo.
- [Contribuir](/es/developers/contributing): ramas, commits, CI, pull requests y versiones.
- [Seguridad y privacidad](/es/developers/security): lo que guarda y envía cada componente.
