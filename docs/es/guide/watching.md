# Reproducción y el reproductor

Abre cualquier vídeo para llegar a la página de reproducción: el reproductor, los
detalles, vídeos relacionados, y comentarios.

![Un vídeo reproduciéndose en una instancia autoalojada](/watch.gif)

## Controles del reproductor {#player-controls}

El reproductor tiene los controles habituales (reproducir y pausar, avanzar, volumen,
pantalla completa) más un menú de configuración donde eliges:

- **Calidad**, elige una resolución, o deja que se adapte. Se puede establecer un
  valor predeterminado en [Configuración](./settings#playback).
- **Velocidad de reproducción**.
- **Subtítulos**, elige una pista cuando el vídeo los tenga.
- **Pista de audio**, cambia de idioma cuando hay varias disponibles. Se puede
  establecer un idioma de audio preferido en [Configuración](./settings#languages).

La barra de progreso y los controles usan el color del reproductor elegido en
[Settings > Interface](./settings#what-you-see).

![El reproductor con una barra de progreso morada](/screenshot-player-color.png)

## Solo audio {#audio-only}

Selecciona **Audio only** bajo el vídeo para cargar solo el sonido. El reproductor
muestra la miniatura y el título en lugar de la imagen, mantiene los mismos controles
y sigue mostrando los subtítulos: actívalos con el botón **CC**. Selecciona otra vez
**Audio only** para recuperar la imagen. Para empezar así cada vídeo, activa
**Audio-only playback** en [Settings > Playback](./settings#playback).

![Reproducción en solo audio con subtítulos en inglés bajo el título](/screenshot-audio-only-subtitles.png)

Cuando reproduces una lista, su panel tiene su propio interruptor **Audio-only
playback**. Parte de tu ajuste de Playback y solo se aplica a esa lista: una lista de
música puede seguir en solo audio mientras los demás vídeos conservan la imagen.

## Modo cine e imagen en imagen {#cinema-mode-and-picture-in-picture}

- El **modo cine** amplía el reproductor y oscurece la página, para una vista
  centrada, estilo teatro.
- La **imagen en imagen** saca el vídeo a una ventana flotante para que puedas seguir
  viéndolo mientras navegas, usando la imagen en imagen nativa de tu navegador.

![Modo cine, el reproductor ampliado con la página oscurecida](/cinema.gif)

## SponsorBlock {#sponsorblock}

Los segmentos marcados por la comunidad (patrocinios, autopromoción, y más) se
muestran en la barra de progreso y pueden **omitirse o simplemente marcarse**
automáticamente. Tú decides el comportamiento y qué categorías cuentan, consulta
[Configuración](./settings#sponsorblock).

### Añadir un segmento o votar {#sponsorblock-contribute}

Desde la 1.23.0, con la sesión iniciada, el botón **SponsorBlock** bajo un vídeo de YouTube te permite participar:

- **Add a segment**: pon **Start** y **End** a mano o con **Now**, compruébalo con **Preview**, elige una categoría y
  envíalo.
- Di **This segment is right** o **This segment is wrong** para un segmento que añadió otra persona.

Lo que envías va directamente de tu navegador a [SponsorBlock](https://sponsor.ajay.app), un proyecto público, y todos los
que lo usan ven el resultado. Va firmado con un identificador privado único de tu cuenta. Si ya usas la extensión
oficial, pega su identificador en **SponsorBlock private ID**, en [Configuración](./settings#sponsorblock), para
conservar tu historial.

## Me gusta, no me gusta y comentarios {#reactions}

**Like** añade un vídeo a tus vídeos que te gustan. **Dislike** pide menos vídeos así: mira
[cómo cuenta](./algorithm). Ambos se quedan en tu instancia, YouTube nunca los recibe.

Desde la 1.23.0, **Translate** bajo un comentario en otro idioma lo muestra en el tuyo.

## Atajos de teclado {#keyboard-shortcuts}

Las teclas estándar del reproductor están disponibles:

| Tecla | Acción |
| --- | --- |
| `k` o `Espacio` | Reproducir / pausar |
| `f` | Pantalla completa |
| `m` | Silenciar |
| `c` | Subtítulos activados / desactivados |
| `i` | Imagen en imagen |
| `j` o `←` | Retroceder |
| `l` o `→` | Avanzar |
| `↑` / `↓` | Subir / bajar volumen |

Además de esas, TypeType añade:

| Tecla | Acción |
| --- | --- |
| `Espacio` (mantener) | Avance rápido mientras se mantiene, suelta para reanudar |
| `,` | Retroceder un fotograma (en pausa) |
| `.` | Avanzar un fotograma (en pausa) |

## Gestos táctiles {#touch-gestures}

En una pantalla táctil:

- **Arrastra hacia la izquierda o derecha** sobre el vídeo para desplazarte por él.
- **Mantén pulsado** el vídeo para avanzar rápidamente.

## Reproducción automática {#autoplay}

Cuando está activada, el siguiente vídeo empieza automáticamente cuando termina el
actual. Actívala en [Configuración](./settings#playback).

## Cuando el servidor está ocupado {#when-the-server-is-busy}

Si YouTube limita la instancia, el reproductor muestra **The video service is busy.
Retrying…** y vuelve a intentarlo tras la espera que pide el servidor. Si el servicio
sigue sin estar disponible, el mensaje te pide que lo intentes de nuevo en un
momento.

Desde la 1.23.0, cuando YouTube bloquea el servidor, el reproductor lo dice. **YouTube is blocking this server. Switching
to another connection...** significa que puedes esperar: el vídeo empieza por sí solo. **YouTube is blocking this server
right now. Try again later.** significa que el servidor no tiene otra conexión a la que pasar.

## Transmisiones en directo {#livestreams}

Las transmisiones en directo de YouTube usan el reproductor SABR nativo de TypeType.
El reproductor sigue el punto en directo automáticamente, sigue almacenando en búfer
durante breves interrupciones de red, y permite desplazarse dentro de la ventana DVR
cuando la transmisión la ofrece.

Desde la 1.23.0, un directo se reproduce hasta en 2160p cuando YouTube lo ofrece, y puedes retroceder desde la barra de
progreso.

## Reproductor incrustado {#embedded-player}

TypeType ofrece una ruta dedicada para incrustar vídeos de YouTube. Consulta
[Reproductor incrustado](./embedding) para el formato de URL, parámetros, marcado
iframe, y los requisitos de acceso para invitados.

## Shorts {#shorts}

Los Shorts se reproducen en un reproductor vertical dedicado, deslizable. Puedes
desactivar por completo la sección Shorts en
[Configuración](./settings#what-you-see).
