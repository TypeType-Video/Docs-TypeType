# Migrate to the Go server

This page moves an instance that still runs the Kotlin server to the
[Go server](./go-server). The Go server answers the same API with the same database, settings and secrets, so
accounts, libraries and sign-in sessions stay as they are, and every app keeps working without a change.

<div class="tt-diagram" tabindex="0">
<!--@include: @/diagrams/en/05-migrate-to-go.svg-->
</div>

## Check what you run {#check}

```sh
docker compose ps --format '{{.Service}} {{.Image}}' typetype-server
```

An image named `typetype-server-go` means the instance already runs the Go server, and there is nothing to do. An
image named `typetype-server` is the Kotlin server.

The Go server has the TypeType version from 1.21.0. A stack pinned to an older version with `TYPETYPE_VERSION`
updates to 1.21.0 or later first ([Updating](./maintenance#updating)).

## 1. Back up {#backup}

Save the database before the switch, as in [Backups](./maintenance#database). The Go server only adds one table,
`go_schema_state`, but a backup lets you go back to the exact state you had.

## 2. Switch {#switch}

```sh
curl -fsSL https://raw.githubusercontent.com/TypeType-Video/TypeType/main/scripts/install-stack.sh | bash -s -- --server go
```

The installer adds `docker-compose.go.yml` to your Compose files, creates the secret that encrypts account plugin
data, and restarts the server. It keeps the choice on later updates, with `--version`, `--rc` and `--beta` alike.

By hand, add the file to the Compose files you already use:

```sh
docker compose -f docker-compose.yml -f docker-compose.go.yml --env-file .env up -d typetype-server
```

## 3. Check {#verify}

- `docker compose ps typetype-server` shows the server as healthy.
- The web app opens, and you are still signed in.
- A video plays, and your history and subscriptions are there.
- The admin console shows the same users and settings.

## What changes {#changes}

- Logs go to the container output: `docker compose logs typetype-server`. The Kotlin server wrote files.
- The server needs about 200 MB of memory, far less than the Java server.
- Settings that only the Kotlin server read, such as its Java memory options, have no effect.

## Go back {#go-back}

```sh
curl -fsSL https://raw.githubusercontent.com/TypeType-Video/TypeType/main/scripts/install-stack.sh | bash -s -- --server kotlin
```

What the Go server wrote stays readable by the Kotlin server. If something went wrong, restore the backup from
step 1 and [report it](./reporting-issues).
