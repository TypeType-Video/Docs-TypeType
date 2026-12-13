# 开发者

本部分面向修改 TypeType 或在其基础上开发的人：服务器、各个应用、播放引擎和插件。运营实例请看
[自托管](/zh/self-hosting/introduction)；观看视频请看[用户指南](/zh/guide/)。

## 组件 {#components}

| 组件 | 仓库 | 语言 | 作用 |
| --- | --- | --- | --- |
| 服务器 | [TypeType-Server](https://github.com/TypeType-Video/TypeType-Server) | Go | API、提取、播放会话、账号、插件 |
| Token | [TypeType-Token](https://github.com/TypeType-Video/TypeType-Token) | TypeScript (Bun) | YouTube PO 令牌、播放器解码、SABR 会话元数据 |
| 网页应用 | [TypeType-Frontend](https://github.com/TypeType-Video/TypeType-Frontend) | TypeScript (React) | 网站、播放器、管理控制台 |
| 播放器 | [TypeType-Player](https://github.com/TypeType-Video/TypeType-Player) | TypeScript | `@typetype/mse`，网页应用的 SABR 播放引擎 |
| 电视应用 | [TypeType-TV](https://github.com/TypeType-Video/TypeType-TV) | Kotlin | Android TV 客户端 |
| Android 应用 | [TypeType-Android](https://github.com/TypeType-Video/TypeType-Android) | Kotlin | 手机和平板客户端 |
| Live | [TypeType-Live](https://github.com/TypeType-Video/TypeType-Live) | Go | Twitch 直播和聊天 |
| Kodi 插件 | [TypeType-Kodi](https://github.com/TypeType-Video/TypeType-Kodi) | Python | Kodi 客户端 |
| 插件 | [TypeType-Plugins](https://github.com/TypeType-Video/TypeType-Plugins) | TOML 索引 | 服务器可以安装的插件列表 |

Kotlin 服务器 [TypeType-Server-Kotlin](https://github.com/TypeType-Video/TypeType-Server-Kotlin) 已归档，1.22.0 是它的最后一个版本。
如果有实例仍在使用它，见[迁移到 Go 服务器](/zh/self-hosting/migrate-to-go)。

## 它们如何通信 {#how-they-talk}

```mermaid
flowchart LR
    W[网页应用] -->|/api| S[服务器]
    TV[电视、Android、Kodi] -->|/api| S
    S --> P[(PostgreSQL)]
    S --> D[(Dragonfly)]
    S -->|令牌、解码| T[Token]
    S -->|Twitch| L[Live]
    S -->|WebAssembly| X[插件]
    S -->|提取、媒体| Y[YouTube、Bilibili、NicoNico]
```

客户端只与服务器通信，从不直接访问 YouTube 或其他网站。服务器把账号和设置保存在 PostgreSQL 中，把短期状态
（SABR 会话、缓存、登录码）保存在 Dragonfly 中。

## 一次 YouTube 播放 {#youtube-playback}

1. 客户端向 `/streams/youtube/sabr?url=` 请求视频：标题、格式及其 itag。
2. 服务器从 Token 获取会话元数据和 PO 令牌，然后与 YouTube 建立 SABR 会话。
3. 网页应用用 `@typetype/mse` 播放，电视应用用它自己的 Media3 SABR 数据源播放。两者都从服务器获取所选 itag 的
   初始化分段和媒体分段，由服务器从 YouTube 转发。
4. 只能打开一个地址的播放器（如 Kodi）使用 `/sabr/manifest/{videoId}`：同一会话上的静态 MPD。

[播放与下载](/zh/project/playback)详细介绍了会话、缓冲和恢复机制。

## 一次 Bilibili 或 NicoNico 播放 {#provider-playback}

服务器提取直接流，并通过它转发的 `/media/` 链接返回，因此观看者的地址永远不会到达该网站。网页和电视应用同时
播放视频轨和音频轨。Kodi 使用 `/streams/manifest?url=`：基于直接流的静态 MPD；或加上 `format=hls`，得到一个
覆盖 NicoNico 分离播放列表的 HLS 主列表。

## 账号与同步 {#accounts}

每个客户端都登录同一台服务器，可以用密码、OIDC，或另一台已登录设备上输入的代码（`/auth/device/start`，然后
在网页上打开 `/link?code=`）。历史、进度、订阅、播放列表和设置都保存在服务器上，所以在电视上开始的视频可以在
网页上继续。客户端用 `PUT /progress?url=` 保存位置，用 `POST /history` 保存历史。

## 下一步 {#next}

- [服务器](/zh/developers/server)、[网页应用](/zh/developers/frontend)、[播放器](/zh/developers/player)、
  [电视和 Android 应用](/zh/developers/apps)、[Live 和 Token](/zh/developers/live-and-token)。
- [插件](/zh/developers/plugins/)：为服务器添加服务，或开发新的客户端。
- [参与贡献](/zh/developers/contributing)：分支、提交、拉取请求和版本发布。
