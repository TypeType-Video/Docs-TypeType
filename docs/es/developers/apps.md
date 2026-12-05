# Apps de TV y Android

Las dos apps están escritas en Kotlin y Jetpack Compose, solo hablan con un servidor TypeType y no comparten código
entre sí.

## App de TV {#tv}

[TypeType-TV](https://github.com/TypeType-Video/TypeType-TV) es el cliente de Android TV, con licencia GPL-3.0.

| Módulo | Función |
| --- | --- |
| `app` | Actividad, arranque y la pila de rutas |
| `core:data` | Modelos, API, sesión y red |
| `core:playback` | Elección de formatos, reproductores SABR y estándar |
| `core:ui`, `core:resources` | Tema, componentes, textos e imágenes |
| `feature:*` | Un módulo por familia de pantallas: inicio, búsqueda, biblioteca, ajustes, colecciones, detalle, reproductor, inicio de sesión |
| `player` | La fuente de Media3 para la reproducción SABR |

```sh
./gradlew testDebugUnitTest :app:assembleDebug
```

Necesita JDK 17 o posterior y el SDK de Android, con `ANDROID_HOME` definido.

Lo que da forma al código:

- **El mando a distancia.** Cada pantalla funciona con las flechas, OK y Atrás. Cada lista se desplaza hasta el elemento
  enfocado, y cada elemento enfocable le dice a TalkBack qué es y qué hace OK.
- **La memoria.** Los TV box dan unos 128 MB de heap de Java a una app. Las listas se cargan página a página, unos
  elementos antes del final, y los búferes multimedia tienen un límite en bytes.
- **La velocidad.** Mídala con una compilación release en un TV box real; una compilación debug es varias veces más
  lenta.

## App de Android {#android}

[TypeType-Android](https://github.com/TypeType-Video/TypeType-Android) es el cliente para móvil y tableta. Usa
Material 3, Media3, Retrofit y OkHttp, Room y DataStore, WorkManager y Hilt, y funciona desde Android 6 (API 23).

```sh
./gradlew :app:assembleDebug
```

Su `CONTRIBUTING.md` describe los módulos y las comprobaciones antes de una pull request, incluidas las pruebas
instrumentadas (`./gradlew :feature:home:connectedDebugAndroidTest`).

## Ambas apps {#both}

- Descubren en tiempo de ejecución lo que ofrece una instancia (`/instance`), así que una función puede depender de la
  versión del servidor.
- El inicio de sesión con código usa `/auth/device/start` y `/auth/device/token`; la persona lo aprueba en `/link`.
- Los textos son recursos traducidos; un texto nuevo va en cada archivo de idioma.
