# Downloader, Recommender and Signals

Three more repositories sit around the server. Clients never call them directly.

## Downloader {#downloader}

[TypeType-Downloader](https://github.com/TypeType-Video/TypeType-Downloader) runs the downloads the server asks for.
It receives a job with the streams the server already chose, downloads them with parallel HTTP range requests (or
SABR segments for YouTube), muxes audio and video without re-encoding, and stores the file on the local disk or in
S3-compatible storage such as Garage. It is written in Go, with libavformat through cgo, and keeps its jobs in
PostgreSQL.

| Method | Path | Purpose |
| --- | --- | --- |
| `POST` | `/jobs` | Create a job |
| `GET` | `/jobs/{id}` | State and progress: `queued`, `running`, `done` or `failed` |
| `GET` | `/jobs/{id}/events` | The same updates as server-sent events |
| `GET` | `/jobs/{id}/artifact` | The finished file |
| `POST` | `/jobs/{id}/cancel` | Cancel a queued or running job |
| `DELETE` | `/jobs/{id}` | Delete a finished job and its file |

The server reaches it at `DOWNLOADER_SERVICE_URL` and relays it to the apps under `/downloader/...`; extraction
stays in the server.

```sh
gofmt -w cmd internal
go test ./...
go build ./...
```

It needs Go, a C toolchain and the libavformat, libavcodec and libavutil development libraries. Its
`docker compose up -d --build` starts it with its database and storage for local work.

## Recommender {#recommender}

[TypeType-Recommender](https://github.com/TypeType-Video/TypeType-Recommender) is an optional, experimental Python
service that orders the home page. The server sends it what it needs for one page and keeps every decision about
data: it fetches the videos and applies blocking and family filters to whatever comes back. The recommender only
chooses the order and the rows, and explains each row.

- It needs PostgreSQL with `pgvector` and about 2 GB of memory; its language model (about 1 GB) downloads on first
  start.
- A new algorithm is one file in `recommender/algorithms/`. It says what it reads, exposes every setting, and
  explains every row it makes.
- `docker compose up -d --build` runs it on port 8190; `uv run pytest` runs the tests with a stand-in for the model.

[Recommender](/self-hosting/recommender) explains how an admin turns it on.

## Signals {#signals}

[TypeType-Signals](https://github.com/TypeType-Video/TypeType-Signals) is a research repository, not a service. It
studies what makes a recommendation useful and writes each finding as a concrete example. A finding that holds up
against the server's offline evaluator becomes code in the server or a service of its own. Nothing in it picks what a
TypeType user sees, and the data studied there never leaves it.
