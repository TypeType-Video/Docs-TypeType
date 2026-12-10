# Apps de TV y Android

Las dos apps están escritas en Kotlin y Jetpack Compose, solo hablan con un servidor TypeType y no comparten código.
Funcionan desde Android 6 (API 23) y se compilan con el JDK 17 o posterior y el SDK de Android, con `ANDROID_HOME`
definido.

## App de TV {#tv}

[TypeType-TV](https://github.com/TypeType-Video/TypeType-TV) es el cliente de Android TV, con licencia GPL-3.0. Usa
solo Compose foundation con su propia gestión del foco, ningún componente Material y una pequeña pila de rutas en
lugar de una biblioteca de navegación.

| Módulo | Función |
| --- | --- |
| `app` | Actividad, arranque y pila de rutas |
| `core:data` | Modelos, API, sesión y red |
| `core:playback` | Elección de formato, reproductores SABR y estándar |
| `core:ui`, `core:resources` | Tema, componentes, ayudas para el foco, textos e imágenes |
| `core:testing` | Sustitutos compartidos por las pruebas unitarias e instrumentadas |
| `feature:*` | Un módulo por familia de pantallas: inicio de sesión, inicio, búsqueda, biblioteca, suscripciones, ajustes, colecciones, detalle, reproductor, actualización |
| `player` | La fuente Media3 para la reproducción SABR |

Las funciones solo dependen de `core:*`, salvo el reproductor, que también usa la pantalla de detalle. La
configuración Gradle común vive en los plugins de convención de `build-logic`.

```sh
./gradlew testDebugUnitTest :app:compileDebugAndroidTestKotlin lintDebug
./gradlew :app:assembleDebug
```

Las pruebas de interfaz Compose (`connectedDebugAndroidTest`) necesitan un emulador de Android TV; ejecútelas en uno
creado para ello, a 1080p.

Lo que da forma al código:

- **Mando a distancia.** Cada pantalla funciona con las flechas, OK y Atrás. Cada fila, columna y lista se desplaza
  hasta el elemento con el foco, aunque hoy quepa, y cada elemento enfocable dice a TalkBack qué es y qué hace OK.
  Antes de una versión, cada pantalla se recorre con Abajo hasta el último elemento y Arriba hasta el primero.
- **Memoria.** Los aparatos dan a una app unos 128 MB de heap de Java. Las listas se cargan página a página, unos
  elementos antes del final, con esqueletos mientras carga una página. Los búferes de medios tienen un límite en
  bytes, y SABR pide la misma ventaja de 10 segundos que el reproductor web.
- **Velocidad.** Júzguela con una versión release en un aparato real; una versión debug es varias veces más lenta.

## App de Android {#android}

[TypeType-Android](https://github.com/TypeType-Video/TypeType-Android) es el cliente para teléfonos y tabletas. Usa
Material 3, Media3, Retrofit y OkHttp, Room y DataStore, WorkManager y Hilt.

| Módulo | Función |
| --- | --- |
| `app` | Actividad, navegación, push y las entradas desde enlaces |
| `core:model`, `core:data` | Modelos, clientes de la API, repositorios, base local |
| `core:playback` | Reproductores, elección de formato, reproducción en segundo plano |
| `core:notifications` | Avisos de vídeos nuevos y directos, push y la comprobación local |
| `core:ui`, `core:resources`, `core:testing` | Componentes, textos, sustitutos compartidos |
| `feature:*` | Un módulo por pantalla: inicio, búsqueda, canal, reproductor, directo, shorts, biblioteca, ajustes y otras |
| `player` | La fuente Media3 para la reproducción SABR |
| `baseline-profile` | El perfil de arranque que se entrega con las versiones release |

```sh
./gradlew testDebugUnitTest lintDebug :app:assembleDebug
```

Su `CONTRIBUTING.md` lista las comprobaciones antes de una pull request, incluidas las pruebas instrumentadas
(`./gradlew :feature:home:connectedDebugAndroidTest`). Las notificaciones llegan por UnifiedPush cuando la instancia
tiene el push activado; una tarea de WorkManager también consulta al servidor cada 15 minutos, y cada aviso se muestra
una sola vez.

## Publicación {#publication}

Las dos apps se compilan en GitHub Actions. Un push a `beta` construye una beta firmada, y una release desde `main`
construye la versión estable; la clave de firma solo está disponible para esas dos ramas. La app de Android llega a
las personas por las releases de GitHub y los repositorios F-Droid de TypeType, uno por canal. La app de TV publica su
APK con un archivo de actualización que ella misma lee, para que un aparato se actualice sin tienda.

## Las dos apps {#both}

- Descubren en tiempo de ejecución lo que ofrece una instancia (`/instance`), así que una función puede depender de la
  versión del servidor.
- El inicio de sesión con código usa `/auth/device/start` y `/auth/device/token`; la persona lo aprueba en `/link`.
- Informan de lo que se reproduce a `/sessions/playback/*`, directos incluidos, para que los plugins vinculados a una
  cuenta y la vista de presencia lo vean.
- Los textos son recursos traducidos; un texto nuevo va en cada archivo de idioma.
