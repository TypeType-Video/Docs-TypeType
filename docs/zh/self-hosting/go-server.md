# Go 服务器（测试版）

TypeType Server 以 Go 运行：[TypeType-Server](https://github.com/TypeType-Video/TypeType-Server)。
新安装默认使用它，目前处于测试版阶段。它提供与 Kotlin 服务器相同的 API，使用相同的数据库、设置和密钥，因此网页应用以及
Android 和 TV 应用无需任何改动即可使用。在它成为默认选项之前完成的安装会继续使用 Kotlin 服务器，直到你切换。

## 开始之前 {#requirements}

| 资源 | 用量 |
| --- | --- |
| 内存 | 约 200 MB |
| 磁盘 | 镜像约 30 MB |

你的部署会有以下变化：`typetype-server` 容器改用 Go 镜像。首次启动时，它会在数据库中新增一张表
`go_schema_state`，其余内容保持不变。

如果实例正在使用，请先备份数据库（[备份](./maintenance#database)）。

## 将旧安装切换到 Go 服务器 {#install}

如果你的实例仍在运行 Kotlin 服务器，我建议现在就开始迁移：Go 服务器更快，你的反馈有助于完善它。

```sh
curl -fsSL https://raw.githubusercontent.com/TypeType-Video/TypeType/main/scripts/install-stack.sh | bash -s -- --server go
```

安装器会在之后的更新中保留这一选择。Go 服务器和其他镜像一样遵循 `--version` 和 `--rc`。它的镜像从 1.21.0 起
使用 TypeType 的版本号，所以固定在更早版本的部署会继续使用 Kotlin 服务器。使用 `--beta` 时，它跟随自己的 beta 镜像。

## 使用 Kotlin 服务器 {#switch-back}

```sh
curl -fsSL https://raw.githubusercontent.com/TypeType-Video/TypeType/main/scripts/install-stack.sh | bash -s -- --server kotlin
```

新安装和已有安装都适用，安装程序会在之后的更新中保留这个选择。Go 服务器写入的数据，Kotlin 服务器仍然可以读取。

## 手动配置 {#install-by-hand}

将 `docker-compose.go.yml` 加入你已经在用的 Compose 文件：

```sh
docker compose -f docker-compose.yml -f docker-compose.go.yml --env-file .env up -d typetype-server
```

## 须知 {#differences}

- 服务器日志输出到容器的标准输出（`docker compose logs typetype-server`），而不是写入文件。
