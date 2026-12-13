# Go server (beta)

TypeType Server runs in Go: [TypeType-Server](https://github.com/TypeType-Video/TypeType-Server).
New installs use it by default; it is in beta. It answers the same API with the same database, settings and
secrets as the Kotlin server, so the web app and the Android and TV apps work with it unchanged.
Installs made before it became the default keep the Kotlin server until you switch.

## Before you start {#requirements}

| Resource | Amount |
| --- | --- |
| Memory | About 200 MB |
| Disk | About 30 MB for the image |

What changes on your stack: the `typetype-server` container runs the Go image. On its first
start it adds one table, `go_schema_state`, to the database and leaves everything else as it is.

Back up the database first ([Backups](./maintenance#database)) if the instance is in use.

## Switch an older install to the Go server {#install}

If your instance still runs the Kotlin server, I recommend starting the migration now: the Go
server is faster, and your reports help finish it.

```sh
curl -fsSL https://raw.githubusercontent.com/TypeType-Video/TypeType/main/scripts/install-stack.sh | bash -s -- --server go
```

The installer keeps this choice on later updates. The Go server follows `--version` and `--rc`
like the other images. Its images carry the TypeType version from 1.21.0, so a stack pinned to an
older release keeps the Kotlin server. With `--beta`, it follows its beta images.

## Use the Kotlin server {#switch-back}

```sh
curl -fsSL https://raw.githubusercontent.com/TypeType-Video/TypeType/main/scripts/install-stack.sh | bash -s -- --server kotlin
```

This works for a new install as well as an existing one, and the installer keeps the choice on later
updates. What the Go server wrote stays readable by the Kotlin server.

## By hand {#install-by-hand}

Add `docker-compose.go.yml` to the Compose files you already use:

```sh
docker compose -f docker-compose.yml -f docker-compose.go.yml --env-file .env up -d typetype-server
```

## Good to know {#differences}

- Server logs go to the container output (`docker compose logs typetype-server`), not to files.
