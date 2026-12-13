# Migrate to the Go server

This page moves an instance that still runs the Kotlin server to the [Go server](./go-server). Accounts, libraries,
playlists, history and settings stay as they are, and every app keeps working without a change.

::: warning The Kotlin server is archived
1.22.0 is its last version. It gets no more updates, security fixes included. The Go server is now simply
[TypeType-Server](https://github.com/TypeType-Video/TypeType-Server), and the old one is
[TypeType-Server-Kotlin](https://github.com/TypeType-Video/TypeType-Server-Kotlin).
:::

<div class="tt-diagram" tabindex="0">
<!--@include: @/diagrams/en/05-migrate-to-go.svg-->
</div>

## Pick your case {#pick}

Read [Before you start](#before) first, then follow the one part that matches how you run TypeType:

| How you run TypeType | Follow |
| --- | --- |
| You used the install script | [With the installer](#switch) |
| You cloned the TypeType repository and run `docker compose` yourself | [Official files, by hand](#official-files) |
| You wrote your own Compose file, or you use Portainer, Dockge, Kubernetes... | [Your own Compose file](#own-compose) |
| You build the server from source | [From source](#from-source) |

## Before you start {#before}

### Check what you run {#check}

```sh
docker compose ps --format '{{.Service}} {{.Image}}'
```

| Image of the server | Meaning |
| --- | --- |
| `ghcr.io/typetype-video/typetype-server` | The Kotlin server: follow this page |
| `ghcr.io/typetype-video/typetype-server-go` | Already the Go server: nothing to do |

The image names did not change when the repositories were renamed: the Go server still has `-go` at the end.

You can come from any older version, there is no need to update step by step. The Go images exist from 1.21.0, so if
you pin a version with `TYPETYPE_VERSION`, pick 1.21.0 or later. Use the same version for the web, Token and
Downloader images.

### Back up {#backup}

Run this in the folder of your stack. It saves the database and your configuration:

```sh
mkdir -p backup-before-go
docker compose exec -T postgres pg_dump -U typetype typetype > backup-before-go/typetype.sql
cp .env docker-compose*.yml backup-before-go/
ls -lh backup-before-go
```

With your own file, replace `postgres` with the name of your database service, and the two `typetype` with your
database user and database name. Check that `typetype.sql` is not empty before you go on.

::: danger Keep your volumes
Never run `docker compose down -v`: `-v` deletes the database. Stay in the same folder too, because Compose names the
volumes after it.
:::

### What you do not need to touch {#unchanged}

- The database, the cache, Garage, Token, Downloader and the web app.
- `DATABASE_URL`, even when it starts with `jdbc:`. The Go server reads it as it is.
- `ALLOWED_ORIGINS`, the sign-in settings (OIDC), your domain and your reverse proxy. The server still listens on
  port 8080.

## With the installer {#switch}

```sh
curl -fsSL https://raw.githubusercontent.com/TypeType-Video/TypeType/main/scripts/install-stack.sh | bash -s -- --server go
```

If your stack is not in `~/typetype-stack`, add `--dir /path/to/your/stack`. The installer adds
`docker-compose.go.yml` to your Compose files, creates the missing secrets and restarts the server. It keeps this
choice on later updates. Go to [Check that it works](#verify).

## Official files, by hand {#official-files}

For a stack made from the files of the TypeType repository, without the installer.

### 1. Get the current files {#official-update}

```sh
git pull
```

`.env` and `docker-compose.override.yml` are not touched. If git refuses because you edited `docker-compose.yml`,
move your changes to `docker-compose.override.yml`, run `git checkout docker-compose.yml`, then pull again.

If you downloaded the files without git, replace every `docker-compose*.yml` except your override, and the whole
`scripts` folder, with the ones of the [main branch](https://github.com/TypeType-Video/TypeType).

### 2. Add the Go file to your stack {#official-env}

The Go server is one more Compose file, `docker-compose.go.yml`. Add these lines to `.env`, so that every
`docker compose` command uses it without `-f`:

```dotenv
COMPOSE_FILE=docker-compose.yml:docker-compose.go.yml
TYPETYPE_SERVER=go
```

List all the files you use, with your override last:

```dotenv
COMPOSE_FILE=docker-compose.yml:docker-compose.recommender.yml:docker-compose.twitch.yml:docker-compose.go.yml:docker-compose.override.yml
```

If `.env` has a `TYPETYPE_VERSION`, set it to the version you want, or leave it empty to follow the latest release.
Then look at what Compose is going to run:

```sh
docker compose config --images
```

The list must contain `typetype-server-go`, and no `typetype-server` alone.

### 3. Create the missing secrets {#official-secrets}

```sh
./scripts/run-stack-init.sh
```

From 1.23.0, it creates the key that protects the data of [account plugins](./plugins#accounts). It never replaces a
secret you already have. With an optional part or an override, name its file so the script uses the same stack:

```sh
COMPOSE_RECOMMENDER_FILE=docker-compose.recommender.yml \
COMPOSE_TWITCH_FILE=docker-compose.twitch.yml \
COMPOSE_CUSTOM_FILE=docker-compose.override.yml \
  ./scripts/run-stack-init.sh
```

Keep only the lines for the files you have.

### 4. Start {#official-start}

```sh
docker compose pull
docker compose up -d --wait --wait-timeout 180
```

Go to [Check that it works](#verify).

## Your own Compose file {#own-compose}

For a file you wrote or copied yourself, whatever tool runs it. Only the server service changes.

### 1. Change the image and the healthcheck {#own-image}

```yaml
services:
  typetype-server:
    image: ghcr.io/typetype-video/typetype-server:1.22.0 # [!code --]
    image: ghcr.io/typetype-video/typetype-server-go:1.22.0 # [!code ++]
    healthcheck:
      test: ["CMD-SHELL", "wget -q -O /dev/null http://127.0.0.1:8080/health"] # [!code --]
      test: ["CMD", "/ko-app/typetype-server", "health"] # [!code ++]
```

::: warning Change both
The Go image holds one program and nothing else: no shell, no `wget`, no `curl`. With the old healthcheck the server
runs fine, but Docker marks it `unhealthy` and never starts the web app that waits for it. This is the most common
mistake.
:::

### 2. Remove what was for Java {#own-java}

Delete these from the server service if you have them:

- `JAVA_TOOL_OPTIONS`, `JAVA_OPTS`, `-Xmx` and other Java options.
- A `command` or an `entrypoint` that starts `java`.
- `user: typetype`: this user does not exist in the Go image.
- A folder mounted to collect log files. The server writes its logs to the container output.

You can lower a memory limit made for Java. Keep at least 512 MB for a small instance.

### 3. Keep your secrets readable {#own-secrets}

Keep the same values for `YOUTUBE_SESSION_ENCRYPTION_KEY`, `BILIBILI_SESSION_ENCRYPTION_KEY`,
`TWITCH_TOKEN_ENCRYPTION_KEY` and `JWT_SECRET` if you set them. With another key, people have to connect their
YouTube, BiliBili or Twitch account again.

If you give a secret as a file (`..._FILE`), the server must be able to read it. The Go image runs as user `65532`,
not as the user of the Kotlin image. Either make the file readable (`chmod 0444`), or set `user:` to its owner:

```yaml
    user: "1000:1000"
```

A secret the server cannot read counts as missing: the server starts, but the feature that needs it stays off.

From 1.23.0, add a key for [account plugins](./plugins#accounts), and keep it for good:

```sh
openssl rand -base64 48 | tr -d '\n'
```

```yaml
    environment:
      PLUGIN_SECRET_ENCRYPTION_KEY: "the value you just made"
```

Without it, everything else works and only account plugins stay off.

### 4. Start {#own-start}

```sh
docker compose pull
docker compose up -d
```

- **Portainer, Dockge and similar tools**: make the same edits in the editor of the stack, then update or redeploy
  the stack. Edit the existing stack, do not create a new one: a new stack starts with an empty database.
- **Watchtower, Renovate and other updaters**: they follow a tag, never a new image name. You have to change the name
  yourself.
- **Kubernetes**: replace the command probes with an `httpGet` on path `/health`, port `8080`.

### The whole service {#own-example}

A complete server service for the Go server, to compare with yours:

```yaml
services:
  typetype-server:
    image: ghcr.io/typetype-video/typetype-server-go:latest
    environment:
      DATABASE_URL: jdbc:postgresql://postgres:5432/typetype
      DATABASE_USER: typetype
      DATABASE_PASSWORD: your-database-password
      DRAGONFLY_URL: redis://dragonfly:6379
      ALLOWED_ORIGINS: https://watch.example.com
      SUBTITLE_SERVICE_URL: http://typetype-token:8081
      DOWNLOADER_SERVICE_URL: http://typetype-downloader:18093
      YOUTUBE_SESSION_ENCRYPTION_KEY: the-key-you-already-have
      PLUGIN_SECRET_ENCRYPTION_KEY: the-value-from-step-3
    depends_on:
      postgres:
        condition: service_healthy
    healthcheck:
      test: ["CMD", "/ko-app/typetype-server", "health"]
      interval: 5s
      timeout: 3s
      retries: 12
    restart: unless-stopped
```

## From source {#from-source}

The repository named `TypeType-Server` now holds the Go server, so `git pull` in an old clone does not work. Make a
new clone:

```sh
git clone https://github.com/TypeType-Video/TypeType-Server.git typetype-server-go
cd typetype-server-go
docker build -t my-typetype-server .
```

In an image built from this `Dockerfile` the program is at `/typetype-server`, so the healthcheck is
`["CMD", "/typetype-server", "health"]`. To build without Docker, see [Server](/developers/server#build).

The old code is still there to read, at
[TypeType-Server-Kotlin](https://github.com/TypeType-Video/TypeType-Server-Kotlin).

## Check that it works {#verify}

```sh
docker compose ps
docker compose logs --tail 20 typetype-server
```

1. The server is `healthy`, and its image is `typetype-server-go`.
2. The logs show a line with `msg=ready`.
3. The web app opens and you are still signed in.
4. A video plays, and your history, subscriptions and playlists are there.
5. The admin console shows the same users and settings.

Once everything is fine, you can delete the old image to free about 315 MB. Use the version you had:

```sh
docker image rm ghcr.io/typetype-video/typetype-server:1.22.0
```

## If something goes wrong {#problems}

| What you see | Why | What to do |
| --- | --- | --- |
| The server is `unhealthy` and the web app does not start | The old healthcheck looks for a shell: `exec: "/bin/sh": no such file or directory` | Use the [new healthcheck](#own-image) |
| `manifest unknown` when pulling | No Go image before 1.21.0, no Kotlin image after 1.22.0 | Set `TYPETYPE_VERSION` to a [release](https://github.com/TypeType-Video/TypeType/releases) that exists |
| The server is still the Kotlin one | `docker-compose.go.yml` is missing from the command | Set [`COMPOSE_FILE`](#official-env) in `.env` |
| TypeType asks to create the first account | Compose made a new, empty volume: other folder or other project name | Stop it, go back to the folder of your old stack and start from there |
| `unable to find user typetype` | `user:` comes from the Kotlin image | [Remove it](#own-java) |
| `ALLOWED_ORIGINS environment variable must be set` | The server got no environment | Check the `environment` of the service |
| `server stopped` with `failed to connect` | The server does not reach the database | Check `DATABASE_URL`, the user, the password and the network |
| YouTube accounts are disconnected, or account plugins are off | A key changed, or its file cannot be read | See [Keep your secrets readable](#own-secrets) |
| `docker exec ... sh` fails | The Go image has no shell | Read the logs instead: `docker compose logs typetype-server` |

Still stuck? [Report it](./reporting-issues) with the logs, without your secrets.

## What changes {#changes}

| | Kotlin server | Go server |
| --- | --- | --- |
| Image | `typetype-server`, about 315 MB | `typetype-server-go`, 30 to 45 MB |
| Memory at rest | About 330 MB | About 40 MB, then about 200 MB in use |
| Healthcheck | `wget` in a shell | `/ko-app/typetype-server health` |
| User in the container | `typetype` | `65532`, or the one you set with `user:` |

- On its first start, the Go server adds the tables it needs, such as `go_schema_state` and those of plugins. Your
  existing data stays in place.
- These settings belonged to the Kotlin server and do nothing now. You can delete them: `YOUTUBE_OPENS_PER_MINUTE`,
  `YOUTUBE_SESSION_RENEWAL`, `YOUTUBE_LIVE_PROBE`, `YOUTUBE_REQUEST_LOG`, `STREAM_PREVIEWS`,
  `SABR_INITIALIZATION_RANGE`, `EXTRACTOR_SIMULTANEOUS_REQUESTS_PER_HOST` and `EXTRACTOR_HTTP_VERSION`.

## Go back in an emergency {#go-back}

The Kotlin server can still read the database after the Go server used it, so you do not need the backup for this.
Use it only while you wait for a fix: it stays at 1.22.0 and gets no security updates.

- **With the installer**: run it again with `--server kotlin` instead of `--server go`.
- **Official files**: remove `docker-compose.go.yml` from `COMPOSE_FILE` in `.env`, set `TYPETYPE_SERVER=kotlin` and
  `TYPETYPE_SERVER_IMAGE=ghcr.io/typetype-video/typetype-server:1.22.0`, then run `docker compose up -d`.
- **Your own file**: put the old image, `ghcr.io/typetype-video/typetype-server:1.22.0`, and the old healthcheck back.

Then [tell me what went wrong](./reporting-issues), so I can fix it.
