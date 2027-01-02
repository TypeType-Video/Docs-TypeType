# 服务器

服务器是 [TypeType-Server](https://github.com/TypeType-Video/TypeType-Server)：一个静态 Go 二进制文件，
提供 API，提取 YouTube、Bilibili 和 NicoNico，运行 SABR 播放会话，保存账号，并运行插件。它采用 AGPL-3.0 许可证。

## 代码结构 {#layout}

| 路径 | 内容 |
| --- | --- |
| `cmd/typetype-server` | 服务器入口 |
| `cmd/typetype-plugin` | 插件工具：验证、测试和运行插件，打印协议参考 |
| `internal/api` | HTTP 路由（每个领域一个文件）和路由器 |
| `internal/auth` | 密码、访问令牌和刷新令牌、OIDC |
| `internal/youtube`、`internal/sabr` | YouTube 提取和 SABR 会话 |
| `internal/bilibili`、`internal/niconico` | 其他内置服务 |
| `internal/plugins` | WebAssembly 插件引擎、插件目录和管理操作 |
| `internal/db`、`internal/store` | 数据库结构、迁移和数据访问 |
| `internal/cache` | Dragonfly 访问 |
| `internal/netguard` | 拒绝发往私有地址的出站请求 |
| `internal/config` | 环境变量 |
| `api/` | 服务器遵循的 OpenAPI 契约 |

## 构建与运行 {#build}

需要 Go 1.27、PostgreSQL 和 Dragonfly。

```sh
go build -o bin/typetype-server ./cmd/typetype-server
DATABASE_URL=jdbc:postgresql://127.0.0.1:5432/typetype DRAGONFLY_URL=redis://127.0.0.1:6379 \
  JWT_SECRET=change-me ALLOWED_ORIGINS=http://localhost:5173 bin/typetype-server
```

服务器监听 8080 端口，同时响应 `/api/...` 和不带前缀的相同路径，因此既可以放在网页容器的代理之后，也可以单独
运行。用 `curl http://localhost:8080/instance` 检查。

## 配置 {#configuration}

服务器读取环境变量。[配置](/zh/self-hosting/configuration)列出了整套部署的设置；服务器自己读取的有：

| 变量 | 默认值 | 用途 |
| --- | --- | --- |
| `PORT` | `8080` | 监听端口 |
| `DATABASE_URL`、`DATABASE_USER`、`DATABASE_PASSWORD` | 本地 `typetype` | PostgreSQL |
| `DRAGONFLY_URL` | `redis://localhost:6379` | Dragonfly，通过 Redis 协议 |
| `JWT_SECRET` | 随机 | 签署访问令牌；不设置时，每次重启都会让登录失效 |
| `ALLOWED_ORIGINS` | 必填 | 允许从浏览器调用 API 的来源，用逗号分隔，或 `*` |
| `SUBTITLE_SERVICE_URL` | `http://typetype-token:8081` | TypeType-Token |
| `YOUTUBE_TOKEN_SERVICE_URL` | `SUBTITLE_SERVICE_URL` | 用于 YouTube 登录的 TypeType-Token（单独运行时） |
| `YOUTUBE_OUTBOUND_PROXY_URL` | | 所有 YouTube 请求使用的代理 |
| `YOUTUBE_HEALTH_CHECK_ENABLED` | `true` | 启动时和后台检查 YouTube 是否仍可播放。设为 `false` 可关闭检查：此时仅在视频需要时才更新会话 |
| `DOWNLOADER_SERVICE_URL` | `http://typetype-downloader:18093` | TypeType-Downloader |
| `PLUGINS_OFFICIAL_INDEX_URL`、`PLUGINS_COMMUNITY_INDEX_URL` | TypeType-Plugins | 插件索引 |
| `PLUGINS_OUTBOUND_PROXY_URL` | | 插件所有请求使用的代理 |
| `PLUGINS_CACHE_DIR` | 系统临时目录 | 已编译插件的缓存 |

## 数据库与迁移 {#database}

`internal/db/schema.sql` 为新数据库创建表，`internal/db/migrations.sql` 在每次启动时按顺序升级旧数据库。它们只在
已归档的 Kotlin 服务器留下的结构上添加新的表和列，绝不做会让它无法读取数据库的改动。结构变更写在 `migrations.sql` 末尾，并且必须可以重复执行（`IF NOT EXISTS`）。

## API 与认证 {#api}

`api/openapi.yaml` 是客户端依赖的契约。每条路由在 `internal/api` 中用 `rt.Handle(method, path, handler)` 注册，
并由三种守卫之一包裹：

| 守卫 | 谁可以调用 |
| --- | --- |
| 无 | 任何人；有些路由在收到令牌时仍会读取账号 |
| `authed` | 已登录的用户，带上 `Authorization: Bearer <访问令牌>` |
| `adminOnly` | 管理员 |

访问令牌有效期很短。刷新令牌通过 `refresh_token` cookie 下发；`POST /auth/refresh` 返回新的访问令牌并轮换
cookie。无法保存 cookie 的应用可以在请求体中以 `{"token": ...}` 发送。

错误是 JSON：`{"error": message, "code": code, "requestId": id}`。`code` 是稳定的，由各应用翻译；`requestId`
可以在服务器日志中找到。

## 出站网络 {#network}

服务器直接访问 YouTube、Bilibili、NicoNico 和插件的网站，或通过 `YOUTUBE_OUTBOUND_PROXY_URL` 和
`PLUGINS_OUTBOUND_PROXY_URL` 访问。插件的请求由 `internal/netguard` 检查：解析到私有、回环或链路本地地址的名称
会被拒绝，每次重定向前后都会检查。

## 测试与约定 {#tests}

```sh
go vet ./...
go test -race ./...
CGO_ENABLED=0 go build ./cmd/typetype-server
```

- API 和 JSON 必须与客户端的预期完全一致；修改路由就要修改 `api/openapi.yaml`。
- 每个文件只负责一件事；文件超过几百行之前就拆分。
- 只注释代码无法表达的内容，例如代码所依赖的 YouTube 行为。
- 不使用 CGO：镜像是运行在 distroless 上的静态二进制文件。
