# Complemento de Kodi

[TypeType-Kodi](https://github.com/TypeType-Video/TypeType-Kodi) es un complemento de vídeo para Kodi en Python, para
Kodi 21 (Omega) o posterior. Como las otras apps, solo habla con un servidor TypeType.

## Organización del código {#layout}

| Ruta | Contenido |
| --- | --- |
| `main.py` | El punto de entrada que Kodi llama para cada pantalla |
| `resources/lib/typetype/routes.py` | Las pantallas: inicio, búsqueda, suscripciones, biblioteca, canales |
| `resources/lib/typetype/client.py`, `session.py` | Llamadas a la API, tokens y su renovación |
| `resources/lib/typetype/device_login.py` | El inicio de sesión con un código |
| `resources/lib/typetype/streams.py` | El manifiesto que reproduce Kodi |
| `resources/lib/typetype/player.py`, `presence.py` | Progreso, historial y lo que se reproduce, informados al servidor |
| `resources/lib/typetype/store.py` | Los ajustes y tokens propios del complemento |
| `tests` | Pruebas unitarias con sustitutos de los módulos de Kodi |
| `tools` | Archivos de textos y la construcción del repositorio |

## Cómo reproduce {#playback}

Kodi abre una sola dirección por vídeo, así que el complemento da a InputStream Adaptive un manifiesto del servidor:
`/sabr/manifest/{videoId}` para YouTube y `/streams/manifest?url=` para Bilibili y NicoNico. El ajuste de calidad
máxima (1080p por defecto) limita la resolución que pide, y a igual resolución prefiere H.264, que los aparatos
pequeños decodifican por hardware.

Mientras se reproduce un vídeo, el complemento guarda la posición (`PUT /progress`), lo añade al historial e informa
del inicio, el progreso, las pausas, los saltos, la velocidad y la parada a `/sessions/playback/*`, directos
incluidos.

## Inicio de sesión {#sign-in}

El complemento pide un código a `/auth/device/start`, lo muestra con un enlace y consulta `/auth/device/token` hasta
que la persona lo aprueba en la web. Sin iniciar sesión, la búsqueda y la navegación funcionan, y la biblioteca queda
vacía. El admin del servidor debe permitir el inicio de sesión con código.

## Desarrollar {#develop}

```sh
python3 -m unittest discover -s tests -t .
python3 tools/strings.py
python3 tools/build.py
```

`tools/strings.py` escribe los archivos de textos en inglés y francés a partir de una tabla; un texto nuevo va ahí.
`tools/build.py` escribe `dist/`: el zip del complemento, el zip del complemento de repositorio, `addons.xml` y las
sumas de control que comprueba Kodi. La CI los ejecuta en Woodpecker y comprueba que los archivos de textos están al
día. Un push a `main` publica el repositorio desde el que instala Kodi, en GitHub Pages.

Para probar un cambio, comprima la carpeta del complemento en un zip y use **Instalar desde un archivo zip** en un
perfil de Kodi reservado para pruebas.
