# Go 服务器

TypeType Server 使用 Go 编写：[TypeType-Server](https://github.com/TypeType-Video/TypeType-Server)。所有新安装都使用它。

它取代了已经[归档](https://github.com/TypeType-Video/TypeType-Server-Kotlin)的 Kotlin 服务器：1.22.0 是最后一个 Kotlin 版本，之后不再有任何更新，包括安全修复。Go 服务器提供相同的 API，使用相同的数据库、设置和密钥，因此网页应用以及 Android 和 TV 应用无需任何改动即可使用。

## 开始之前 {#requirements}

| 资源 | 用量 |
| --- | --- |
| 内存 | 约 200 MB |
| 磁盘 | 镜像 30 到 45 MB |

## 还在使用 Kotlin 服务器？ {#install}

请现在就迁移：[迁移到 Go 服务器](./migrate-to-go)逐步说明了每种情况，包括使用安装器、官方 Compose 文件或你自己的文件。

## 须知 {#differences}

- 服务器日志输出到容器的标准输出（`docker compose logs typetype-server`），而不是写入文件。
- 镜像中只有一个程序，没有 shell。在其中用 `docker exec` 运行 `sh`、`wget` 或 `curl` 都不起作用。
- 健康检查是 `["CMD", "/ko-app/typetype-server", "health"]`。从外部请访问 8080 端口的 `GET /health`。
