# 迁移到 Go 服务器

本页说明如何把仍在运行 Kotlin 服务器的实例换成 [Go 服务器](./go-server)。账号、媒体库、播放列表、历史记录和设置都保持原样，所有应用无需改动即可继续使用。

::: warning Kotlin 服务器已归档
1.22.0 是它的最后一个版本，之后不再有任何更新，包括安全修复。Go 服务器现在就叫 [TypeType-Server](https://github.com/TypeType-Video/TypeType-Server)，旧的服务器叫 [TypeType-Server-Kotlin](https://github.com/TypeType-Video/TypeType-Server-Kotlin)。
:::

<div class="tt-diagram" tabindex="0">
<!--@include: @/diagrams/zh/05-migrate-to-go.svg-->
</div>

## 选择你的情况 {#pick}

先阅读[开始之前](#before)，然后只看符合你安装方式的那一部分：

| 你如何运行 TypeType | 请看 |
| --- | --- |
| 使用了安装脚本 | [使用安装器](#switch) |
| 克隆了 TypeType 仓库，自己运行 `docker compose` | [官方文件，手动操作](#official-files) |
| 自己写了 Compose 文件，或使用 Portainer、Dockge、Kubernetes 等 | [你自己的 Compose 文件](#own-compose) |
| 从源码构建服务器 | [从源码构建](#from-source) |

## 开始之前 {#before}

### 查看正在运行什么 {#check}

```sh
docker compose ps --format '{{.Service}} {{.Image}}'
```

| 服务器镜像 | 含义 |
| --- | --- |
| `ghcr.io/typetype-video/typetype-server` | Kotlin 服务器：请按本页操作 |
| `ghcr.io/typetype-video/typetype-server-go` | 已经是 Go 服务器：无需任何操作 |

仓库改名时镜像名称没有变：Go 服务器的镜像仍以 `-go` 结尾。

可以从任何旧版本直接迁移，不必逐个版本更新。Go 镜像从 1.21.0 开始提供，所以如果你用 `TYPETYPE_VERSION` 固定了版本，请选择 1.21.0 或更高版本。Web、Token 和 Downloader 镜像请使用相同的版本。

### 备份 {#backup}

在部署目录中运行以下命令，它会保存数据库和你的配置：

```sh
mkdir -p backup-before-go
docker compose exec -T postgres pg_dump -U typetype typetype > backup-before-go/typetype.sql
cp .env docker-compose*.yml backup-before-go/
ls -lh backup-before-go
```

如果使用自己的文件，请把 `postgres` 换成你的数据库服务名，把两个 `typetype` 换成数据库用户和数据库名。继续之前，请确认 `typetype.sql` 不是空文件。

::: danger 保留你的数据卷
绝不要运行 `docker compose down -v`：`-v` 会删除数据库。也请留在同一个目录中，因为 Compose 会根据目录名为数据卷命名。
:::

### 不需要改动的内容 {#unchanged}

- 数据库、缓存、Garage、Token、Downloader 和网页应用。
- `DATABASE_URL`，即使它以 `jdbc:` 开头。Go 服务器可以直接读取。
- `ALLOWED_ORIGINS`、登录设置（OIDC）、你的域名和反向代理。服务器仍然监听 8080 端口。

## 使用安装器 {#switch}

```sh
curl -fsSL https://raw.githubusercontent.com/TypeType-Video/TypeType/main/scripts/install-stack.sh | bash -s -- --server go
```

如果你的部署不在 `~/typetype-stack`，请加上 `--dir /你的/部署/路径`。安装器会把 `docker-compose.go.yml` 加入你的 Compose 文件，创建缺少的密钥，并重启服务器。之后更新时会保留这一选择。接下来请看[确认一切正常](#verify)。

## 官方文件，手动操作 {#official-files}

适用于使用 TypeType 仓库文件、但没有使用安装器的部署。

### 1. 获取最新文件 {#official-update}

```sh
git pull
```

`.env` 和 `docker-compose.override.yml` 不会被改动。如果 git 因为你改过 `docker-compose.yml` 而拒绝，请把改动移到 `docker-compose.override.yml`，运行 `git checkout docker-compose.yml`，然后再次拉取。

如果你下载文件时没有使用 git，请用 [main 分支](https://github.com/TypeType-Video/TypeType)中的文件替换除覆盖文件以外的所有 `docker-compose*.yml`，以及整个 `scripts` 目录。

### 2. 把 Go 文件加入部署 {#official-env}

Go 服务器只是多了一个 Compose 文件 `docker-compose.go.yml`。把以下几行加入 `.env`，这样所有 `docker compose` 命令无需 `-f` 就会使用它：

```dotenv
COMPOSE_FILE=docker-compose.yml:docker-compose.go.yml
TYPETYPE_SERVER=go
```

请列出你使用的所有文件，覆盖文件放在最后：

```dotenv
COMPOSE_FILE=docker-compose.yml:docker-compose.recommender.yml:docker-compose.twitch.yml:docker-compose.go.yml:docker-compose.override.yml
```

如果 `.env` 中有 `TYPETYPE_VERSION`，请设为你想要的版本，或留空以跟随最新版本。然后查看 Compose 将要运行什么：

```sh
docker compose config --images
```

列表中必须有 `typetype-server-go`，并且没有不带 `-go` 的 `typetype-server`。

### 3. 创建缺少的密钥 {#official-secrets}

```sh
./scripts/run-stack-init.sh
```

从 1.23.0 起，它会创建保护[账号插件](./plugins#accounts)数据的密钥。它绝不会替换你已有的密钥。如果使用了可选组件或覆盖文件，请写明对应的文件，让脚本使用同一个部署：

```sh
COMPOSE_RECOMMENDER_FILE=docker-compose.recommender.yml \
COMPOSE_TWITCH_FILE=docker-compose.twitch.yml \
COMPOSE_CUSTOM_FILE=docker-compose.override.yml \
  ./scripts/run-stack-init.sh
```

只保留你实际拥有的文件对应的行。

### 4. 启动 {#official-start}

```sh
docker compose pull
docker compose up -d --wait --wait-timeout 180
```

接下来请看[确认一切正常](#verify)。

## 你自己的 Compose 文件 {#own-compose}

适用于你自己编写或复制的文件，无论用什么工具运行。只有服务器这一个服务需要改动。

### 1. 更换镜像和健康检查 {#own-image}

```yaml
services:
  typetype-server:
    image: ghcr.io/typetype-video/typetype-server:1.22.0 # [!code --]
    image: ghcr.io/typetype-video/typetype-server-go:1.22.0 # [!code ++]
    healthcheck:
      test: ["CMD-SHELL", "wget -q -O /dev/null http://127.0.0.1:8080/health"] # [!code --]
      test: ["CMD", "/ko-app/typetype-server", "health"] # [!code ++]
```

::: warning 两处都要改
Go 镜像里只有一个程序，没有 shell、`wget` 或 `curl`。如果保留旧的健康检查，服务器本身运行正常，但 Docker 会把它标记为 `unhealthy`，等待它的网页应用就永远不会启动。这是最常见的错误。
:::

### 2. 删除 Java 专用的内容 {#own-java}

如果服务器服务中有以下内容，请删除：

- `JAVA_TOOL_OPTIONS`、`JAVA_OPTS`、`-Xmx` 以及其他 Java 选项。
- 启动 `java` 的 `command` 或 `entrypoint`。
- `user: typetype`：Go 镜像中没有这个用户。
- 为收集日志文件而挂载的目录。服务器把日志写到容器的标准输出。

为 Java 设置的内存上限可以调低。小型实例请至少保留 512 MB。

### 3. 确保密钥可读 {#own-secrets}

如果你设置过 `YOUTUBE_SESSION_ENCRYPTION_KEY`、`BILIBILI_SESSION_ENCRYPTION_KEY`、`TWITCH_TOKEN_ENCRYPTION_KEY` 和 `JWT_SECRET`，请保留原来的值。换了密钥，用户就必须重新连接 YouTube、BiliBili 或 Twitch 账号。

如果你以文件形式提供密钥（`..._FILE`），服务器必须能读取它。Go 镜像以用户 `65532` 运行，而不是 Kotlin 镜像的用户。请让文件可读（`chmod 0444`），或把 `user:` 设为文件的所有者：

```yaml
    user: "1000:1000"
```

服务器读不到的密钥等于没有设置：服务器会启动，但需要它的功能会保持关闭。

从 1.23.0 起，请为[账号插件](./plugins#accounts)添加一个密钥，并一直保留它：

```sh
openssl rand -base64 48 | tr -d '\n'
```

```yaml
    environment:
      PLUGIN_SECRET_ENCRYPTION_KEY: "刚才生成的值"
```

没有它，其他功能都正常，只有账号插件保持关闭。

### 4. 启动 {#own-start}

```sh
docker compose pull
docker compose up -d
```

- **Portainer、Dockge 等工具**：在部署的编辑器中做同样的修改，然后更新或重新部署。请修改现有的部署，不要新建：新的部署会从空数据库开始。
- **Watchtower、Renovate 等更新工具**：它们只跟随标签，不会跟随新的镜像名称。名称需要你自己修改。
- **Kubernetes**：把使用命令的探针换成 `httpGet`，路径 `/health`，端口 `8080`。

### 完整的服务示例 {#own-example}

Go 服务器的完整服务，供你对照：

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

## 从源码构建 {#from-source}

名为 `TypeType-Server` 的仓库现在存放的是 Go 服务器，所以在旧的克隆中运行 `git pull` 会失败。请重新克隆：

```sh
git clone https://github.com/TypeType-Video/TypeType-Server.git typetype-server-go
cd typetype-server-go
docker build -t my-typetype-server .
```

用这个 `Dockerfile` 构建的镜像中，程序位于 `/typetype-server`，因此健康检查是 `["CMD", "/typetype-server", "health"]`。不使用 Docker 构建的方法见[服务器](/zh/developers/server#build)。

旧代码仍可在 [TypeType-Server-Kotlin](https://github.com/TypeType-Video/TypeType-Server-Kotlin) 中查看。

## 确认一切正常 {#verify}

```sh
docker compose ps
docker compose logs --tail 20 typetype-server
```

1. 服务器状态为 `healthy`，镜像是 `typetype-server-go`。
2. 日志中有一行包含 `msg=ready`。
3. 网页应用可以打开，并且你仍处于登录状态。
4. 视频可以播放，历史记录、订阅和播放列表都在。
5. 管理控制台显示相同的用户和设置。

一切正常后，可以删除旧镜像，释放约 315 MB 空间。请使用你原来的版本号：

```sh
docker image rm ghcr.io/typetype-video/typetype-server:1.22.0
```

## 如果出现问题 {#problems}

| 现象 | 原因 | 解决办法 |
| --- | --- | --- |
| 服务器为 `unhealthy`，网页应用不启动 | 旧的健康检查需要 shell：`exec: "/bin/sh": no such file or directory` | 使用[新的健康检查](#own-image) |
| 拉取时出现 `manifest unknown` | 1.21.0 之前没有 Go 镜像，1.22.0 之后没有 Kotlin 镜像 | 把 `TYPETYPE_VERSION` 设为存在的[版本](https://github.com/TypeType-Video/TypeType/releases) |
| 运行的仍是 Kotlin 服务器 | 命令中缺少 `docker-compose.go.yml` | 在 `.env` 中设置 [`COMPOSE_FILE`](#official-env) |
| TypeType 要求创建第一个账号 | Compose 新建了空数据卷：目录或项目名不同 | 停止部署，回到原来的部署目录再启动 |
| `unable to find user typetype` | `user:` 来自 Kotlin 镜像 | [删除它](#own-java) |
| `ALLOWED_ORIGINS environment variable must be set` | 服务器没有收到任何环境变量 | 检查服务的 `environment` |
| `server stopped` 并带有 `failed to connect` | 服务器无法连接数据库 | 检查 `DATABASE_URL`、用户、密码和网络 |
| YouTube 账号断开，或账号插件关闭 | 密钥变了，或密钥文件不可读 | 见[确保密钥可读](#own-secrets) |
| `docker exec ... sh` 失败 | Go 镜像没有 shell | 改为查看日志：`docker compose logs typetype-server` |

仍然无法解决？请附上日志（去掉密钥）[提交反馈](./reporting-issues)。

## 有哪些变化 {#changes}

| | Kotlin 服务器 | Go 服务器 |
| --- | --- | --- |
| 镜像 | `typetype-server`，约 315 MB | `typetype-server-go`，30 到 45 MB |
| 空闲内存 | 约 330 MB | 约 40 MB，使用中约 200 MB |
| 健康检查 | 在 shell 中运行 `wget` | `/ko-app/typetype-server health` |
| 容器内的用户 | `typetype` | `65532`，或你用 `user:` 设置的用户 |

- 首次启动时，Go 服务器会添加它需要的数据表，例如 `go_schema_state` 和插件的数据表。你原有的数据保持不变。
- 以下设置只属于 Kotlin 服务器，现在不再起作用，可以删除：`YOUTUBE_OPENS_PER_MINUTE`、`YOUTUBE_SESSION_RENEWAL`、`YOUTUBE_LIVE_PROBE`、`YOUTUBE_REQUEST_LOG`、`STREAM_PREVIEWS`、`SABR_INITIALIZATION_RANGE`、`EXTRACTOR_SIMULTANEOUS_REQUESTS_PER_HOST` 和 `EXTRACTOR_HTTP_VERSION`。

## 紧急情况下退回 {#go-back}

Go 服务器用过数据库之后，Kotlin 服务器仍然可以读取它，所以退回时不需要备份。请只在等待修复期间使用：它停留在 1.22.0，不再有安全更新。

- **安装器**：重新运行，把 `--server go` 换成 `--server kotlin`。
- **官方文件**：从 `.env` 的 `COMPOSE_FILE` 中去掉 `docker-compose.go.yml`，设置 `TYPETYPE_SERVER=kotlin` 和 `TYPETYPE_SERVER_IMAGE=ghcr.io/typetype-video/typetype-server:1.22.0`，然后运行 `docker compose up -d`。
- **你自己的文件**：换回旧镜像 `ghcr.io/typetype-video/typetype-server:1.22.0` 和旧的健康检查。

之后请[告诉我哪里出了问题](./reporting-issues)，这样我才能修复。
