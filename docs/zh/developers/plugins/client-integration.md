# 编写客户端集成

客户端集成是一个像官方应用一样与 TypeType 服务器通信的应用。本页跟随
[Kodi 插件](https://github.com/TypeType-Video/TypeType-Kodi)：用代码登录、调用 API、播放，以及把播放位置保存在
服务器上。同样的步骤适用于任何播放器或媒体中心。

## 1. 找到 API {#instance}

只向观看者询问服务器地址。先尝试 `https://<地址>/api/instance`，再尝试 `https://<地址>/instance`：第一个返回
`"apiVersion": 1` 的地址就是 API 根路径。下文的每个路径都相对于它。

实例通常通过 Web 容器发布，此时根路径始终是 `/api`。不带 `/api` 的地址只用于直接访问服务器端口的客户端，例如
`http://localhost:8080`。服务器在该端口上带或不带前缀都会响应，因此始终使用 `/api` 的客户端在两种情况下都能工作。

## 2. 用代码登录 {#device-code}

用遥控器输入密码很麻烦，所以 Kodi 插件使用代码登录：

```text
POST auth/device/start   {"deviceName": "Kodi (客厅)"}
-> {"deviceCode": "...", "userCode": "ABCD-EFGH", "expiresIn": 600, "interval": 2}
```

显示 `userCode` 和 `<实例>/link` 页面，由一位已登录的用户在那里输入。然后每隔 `interval` 秒轮询一次：

```text
POST auth/device/token   {"deviceCode": "..."}
```

| 响应 | 含义 |
| --- | --- |
| `200 {"accessToken": ...}` | 已批准。刷新令牌通过 `refresh_token` cookie 下发。 |
| `400 authorization_pending`、`authorization_scanned` | 继续轮询。 |
| `400 slow_down` | 轮询间隔增加一秒。 |
| `400 access_denied` | 用户拒绝了。 |
| `400 expired_token` | 代码已过期，重新开始。 |
| `403 device_login_disabled` | 管理员关闭了代码登录。 |

把两个令牌保存在只有你的应用能读取的地方。发送 `Authorization: Bearer <accessToken>`；遇到 `401` 时，用
`{"token": "<刷新令牌>"}` 调用 `POST auth/refresh`，保存新的访问令牌和新的 `refresh_token` cookie，然后重试一次。
带上 cookie 调用 `POST auth/logout` 即可结束会话。

## 3. 列出视频 {#lists}

| 菜单 | 调用 |
| --- | --- |
| 订阅 | `GET subscriptions/feed?limit=24&cursor=` -> `videos`、`nextpage` |
| 首页 | `GET recommendations/home?service=&limit=24&cursor=` -> `items`、`nextCursor`、`hasMore` |
| 热门 | `GET trending?service=` |
| 历史 | `GET history?limit=60&offset=` |
| 稍后观看、收藏 | `GET watch-later`、`GET favorites` |
| 播放列表 | `GET playlists`，然后 `GET playlists/{id}` |
| 搜索 | `GET search?q=&service=&nextpage=` -> `items`、`channels`、`nextpage` |
| 频道 | `POST channel/page`，请求体 `{"url": ..., "nextpage": ...}` |
| 服务 | `GET services` |

`services` 列出内置服务（YouTube `0`、Bilibili `5`、NicoNico `6`）以及每个正在使用的插件服务（从 id `1000` 开始），
带有 `"kind": "plugin"`、它的 `capabilities` 以及是否 `available`。把它的 `id` 作为 `service` 传入即可在其中搜索
或浏览。以 `/` 开头的图片链接相对于 API 根路径。

## 4. 播放 {#playback}

Kodi 通过 InputStream Adaptive 为每个视频播放一个地址，所以 Kodi 插件为每个服务选择一种地址：

| 服务 | 地址 |
| --- | --- |
| YouTube | `sabr/manifest/{videoId}?videoItag=&audioItag=`，基于 SABR 会话的静态 MPD |
| Bilibili | `streams/manifest?url=`，基于直接流的静态 MPD |
| NicoNico | `streams/manifest?url=&format=hls`，覆盖其分离播放列表的单个 HLS 主列表 |
| 插件 | `streams/plugin?url=` 返回的 `hlsUrl`，实例上的签名链接 |

对于 YouTube，先从 `streams/youtube/sabr?url=` 读取格式并自行选择 itag：服务器默认选择最高分辨率的视频，可能是
4K VP9。Kodi 插件选择观看者设定上限以内最高的视频，同等高度优先 H.264，音频选 AAC。请求清单和分段时都要带上访问令牌。

## 5. 保存播放位置 {#progress}

- 播放前，`GET progress/{url}`（视频链接，按百分号编码为单个路径段）返回已保存的位置或 `404`。让用户选择继续播放
  还是从头开始。
- 开始播放时，`POST history`，带上视频的标题、缩略图、时长和频道，以及以秒为单位的 `progress`。
- 播放期间和停止时，`PUT progress?url=`，请求体 `{"position": <毫秒>}`。Kodi 插件每 10 秒保存一次。
- 如果账号的 `GET settings` 中有 `disableWatchHistory`，两者都跳过。

## 6. 显示错误 {#errors}

每个错误响应体都有一个 `code`。如果是插件作出的响应，还会有 `plugin.name`：按[错误](/zh/developers/plugins/errors)
中所列显示指明插件的消息，让观看者知道问题出在插件或其网站。

## 检查 {#check}

Kodi 插件把不依赖 Kodi 的逻辑（API 客户端、登录、流选择）单独放置，并用测试替身进行测试：

```sh
python3 -m unittest discover -s tests -t .
python3 tools/build.py
```

`tools/build.py` 把插件的 zip 包和一个 Kodi 仓库（`addons.xml`、校验和）写入 `dist/`。

要发布一个集成，请在 [TypeType-Plugins](https://github.com/TypeType-Video/TypeType-Plugins) 上提交一个在
`integrations/` 中添加文件的拉取请求：见[发布](/zh/developers/plugins/publishing#integrations)。
