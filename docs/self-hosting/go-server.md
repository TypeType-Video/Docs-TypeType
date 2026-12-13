# Go server

TypeType Server is written in Go: [TypeType-Server](https://github.com/TypeType-Video/TypeType-Server).
Every new install uses it.

It replaces the Kotlin server, which is [archived](https://github.com/TypeType-Video/TypeType-Server-Kotlin): 1.22.0 is
the last Kotlin version, and it gets no more updates, security fixes included. The Go server answers the same API with
the same database, the same settings and the same secrets, so the web app and the Android and TV apps work with it
unchanged.

## Before you start {#requirements}

| Resource | Amount |
| --- | --- |
| Memory | About 200 MB |
| Disk | 30 to 45 MB for the image |

## Still on the Kotlin server? {#install}

Move now: [Migrate to the Go server](./migrate-to-go) explains every case step by step, with the installer, with the
official Compose files or with your own file.

## Good to know {#differences}

- The server logs go to the container output (`docker compose logs typetype-server`), not to files.
- The image holds one program and no shell. `docker exec` with `sh`, `wget` or `curl` does not work in it.
- The healthcheck is `["CMD", "/ko-app/typetype-server", "health"]`. From outside, use `GET /health` on port 8080.
