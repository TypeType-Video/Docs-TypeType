# Downloader, Recommender y Signals

Otros tres repositorios rodean al servidor. Los clientes nunca los llaman directamente.

## Downloader {#downloader}

[TypeType-Downloader](https://github.com/TypeType-Video/TypeType-Downloader) hace las descargas que le pide el
servidor. Recibe una tarea con los streams que el servidor ya eligió, los descarga con peticiones HTTP de rangos en
paralelo (o segmentos SABR para YouTube), une audio y vídeo sin recodificar y guarda el archivo en el disco local o en
un almacenamiento compatible con S3 como Garage. Está escrito en Go, con libavformat mediante cgo, y guarda sus tareas
en PostgreSQL.

| Método | Ruta | Para qué |
| --- | --- | --- |
| `POST` | `/jobs` | Crear una tarea |
| `GET` | `/jobs/{id}` | Estado y progreso: `queued`, `running`, `done` o `failed` |
| `GET` | `/jobs/{id}/events` | Las mismas novedades como server-sent events |
| `GET` | `/jobs/{id}/artifact` | El archivo terminado |
| `POST` | `/jobs/{id}/cancel` | Cancelar una tarea en espera o en curso |
| `DELETE` | `/jobs/{id}` | Borrar una tarea terminada y su archivo |

El servidor llega a él por `DOWNLOADER_SERVICE_URL` y lo retransmite a las apps bajo `/downloader/...`; la extracción
se queda en el servidor.

```sh
gofmt -w cmd internal
go test ./...
go build ./...
```

Necesita Go, una cadena de compilación de C y las bibliotecas de desarrollo de libavformat, libavcodec y libavutil. Su
`docker compose up -d --build` lo arranca con su base de datos y su almacenamiento para trabajar en local.

## Recommender {#recommender}

[TypeType-Recommender](https://github.com/TypeType-Video/TypeType-Recommender) es un servicio Python opcional y
experimental que ordena la portada. El servidor le envía lo que necesita para una página y se queda con toda decisión
sobre los datos: obtiene los vídeos y aplica los bloqueos y filtros familiares a lo que vuelve. El recommender solo
elige el orden y las filas, y explica cada fila.

- Necesita PostgreSQL con `pgvector` y unos 2 GB de memoria; su modelo de lenguaje (alrededor de 1 GB) se descarga en
  el primer arranque.
- Un algoritmo nuevo es un archivo en `recommender/algorithms/`. Dice lo que lee, expone cada ajuste y explica cada
  fila que produce.
- `docker compose up -d --build` lo ejecuta en el puerto 8190; `uv run pytest` ejecuta las pruebas con un sustituto
  del modelo.

[Recommender](/es/self-hosting/recommender) explica cómo lo activa un admin.

## Signals {#signals}

[TypeType-Signals](https://github.com/TypeType-Video/TypeType-Signals) es un repositorio de investigación, no un
servicio. Estudia qué hace útil una recomendación y escribe cada hallazgo como un ejemplo concreto. Un hallazgo que
resiste el evaluador sin conexión del servidor se convierte en código en el servidor o en un servicio propio. Nada en
él elige lo que ve una persona en TypeType, y los datos estudiados nunca salen de él.
