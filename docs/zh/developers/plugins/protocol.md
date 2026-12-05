# 协议参考

本页是 `typetype-plugin protocol` 的输出，它根据服务器自身解码时使用的类型打印参考，因此始终与生成它的服务器一致。
表格保持英文，与工具的输出相同。服务器更新后请重新运行：

```sh
./typetype-plugin protocol
```

[编写服务器插件](/zh/developers/plugins/server-plugin)介绍了各部分如何组合。以下是表格无法体现的几条规则：

- `id` 是你掌控的反向域名，`version` 遵循语义化版本，`license` 是 SPDX 标识符，`homepage` 是 https 链接。
- 网络列表接受主机名、`*.example.org` 这样的通配符，或用 `setting:<key>` 引用列表类型的设置。单独的 `*` 只能用于
  `media`。`urls` 至少需要一个主机。
- 设置通过 Extism 的配置传给插件：字符串原样传入，列表或布尔值以 JSON 传入。
- `page` 和 `nextPage` 是不透明的字符串；`nextPage` 为空表示最后一页。
- 时间以自 Unix 纪元起的毫秒表示（`publishedAt`），时长以秒表示（`durationSeconds`）。

## Functions

Protocol version 1. Each export reads one JSON object and writes `{"ok": result}` or `{"error": PluginReport}`.

| Export | Declared by | Input | Result |
| --- | --- | --- | --- |
| `info` | always | nothing | [Manifest](#manifest) |
| `search` | search | [SearchRequest](#searchrequest) | [SearchPage](#searchpage) |
| `video` | video | [URLRequest](#urlrequest) | [Video](#video) |
| `channel` | channel | [URLRequest](#urlrequest) | [Channel](#channel) |
| `comments` | comments | [URLRequest](#urlrequest) | [CommentPage](#commentpage) |
| `trending` | trending | [PageRequest](#pagerequest) | [VideoPage](#videopage) |
| `resolve_url` | optional | [URLRequest](#urlrequest) | [Resolved](#resolved) |

## Values

| Name | Values |
| --- | --- |
| Capabilities | `search`, `video`, `channel`, `comments`, `trending` |
| Setting types | `string`, `list`, `bool` |
| Report codes | `not_found`, `blocked`, `unavailable`, `bad_input`, `unsupported` |
| Stream file kinds | `muxed`, `video`, `audio` |
| Link kinds | `video`, `channel`, `unknown` |

## Limits

| Limit | Value |
| --- | --- |
| Time per call | 10 s |
| Memory per instance | 64 MiB |
| Instances per plugin | 4 |
| Requests per call | 24 |
| Requests per batch | 8 |
| Time per request | 10 s |
| Response size | 4 MiB |
| Redirects | 3 |
| Store key length | 200 |
| Store value size | 256 KiB |
| Store lifetime | 1 h by default, 24 h at most |
| Store writes | 600 per minute |
| Hosts per network list | 64 |
| Settings | 16 |
| Manifest tests | 8 |

## Types

A field marked optional may be left out; every other field must be present.

### Manifest

| Field | Type | Required |
| --- | --- | --- |
| `id` | string | yes |
| `version` | string | yes |
| `api` | integer | yes |
| `name` | string | yes |
| `description` | string | yes |
| `license` | string | yes |
| `homepage` | string | optional |
| `capabilities` | list of string | yes |
| `network` | [Network](#network) | yes |
| `settings` | list of [Setting](#setting) | optional |
| `tests` | list of [Test](#test) | optional |

### Network

| Field | Type | Required |
| --- | --- | --- |
| `fetch` | list of string | yes |
| `media` | list of string | yes |
| `urls` | list of string | yes |

### Setting

| Field | Type | Required |
| --- | --- | --- |
| `key` | string | yes |
| `label` | string | yes |
| `description` | string | optional |
| `type` | string | yes |
| `default` | any JSON | optional |

### Test

| Field | Type | Required |
| --- | --- | --- |
| `function` | string | yes |
| `input` | any JSON | yes |
| `nonEmpty` | boolean | optional |

### SearchRequest

| Field | Type | Required |
| --- | --- | --- |
| `query` | string | yes |
| `page` | string | optional |

### URLRequest

| Field | Type | Required |
| --- | --- | --- |
| `url` | string | yes |
| `page` | string | optional |

### PageRequest

| Field | Type | Required |
| --- | --- | --- |
| `page` | string | optional |

### SearchPage

| Field | Type | Required |
| --- | --- | --- |
| `items` | list of [VideoItem](#videoitem) | yes |
| `channels` | list of [ChannelItem](#channelitem) | optional |
| `nextPage` | string | optional |

### VideoPage

| Field | Type | Required |
| --- | --- | --- |
| `items` | list of [VideoItem](#videoitem) | yes |
| `nextPage` | string | optional |

### VideoItem

| Field | Type | Required |
| --- | --- | --- |
| `url` | string | yes |
| `title` | string | yes |
| `thumbnailUrl` | string | optional |
| `uploaderName` | string | optional |
| `uploaderUrl` | string | optional |
| `uploaderAvatarUrl` | string | optional |
| `durationSeconds` | integer | optional |
| `viewCount` | integer | optional |
| `publishedAt` | integer | optional |
| `isLive` | boolean | optional |
| `shortDescription` | string | optional |

### ChannelItem

| Field | Type | Required |
| --- | --- | --- |
| `url` | string | yes |
| `name` | string | yes |
| `avatarUrl` | string | optional |
| `description` | string | optional |
| `subscriberCount` | integer | optional |
| `verified` | boolean | optional |

### Video

| Field | Type | Required |
| --- | --- | --- |
| `url` | string | yes |
| `title` | string | yes |
| `thumbnailUrl` | string | optional |
| `uploaderName` | string | optional |
| `uploaderUrl` | string | optional |
| `uploaderAvatarUrl` | string | optional |
| `durationSeconds` | integer | optional |
| `viewCount` | integer | optional |
| `publishedAt` | integer | optional |
| `isLive` | boolean | optional |
| `shortDescription` | string | optional |
| `description` | string | optional |
| `likeCount` | integer | optional |
| `dislikeCount` | integer | optional |
| `tags` | list of string | optional |
| `category` | string | optional |
| `license` | string | optional |
| `streams` | [Streams](#streams) | yes |
| `subtitles` | list of [Subtitle](#subtitle) | optional |
| `related` | list of [VideoItem](#videoitem) | optional |

### Streams

| Field | Type | Required |
| --- | --- | --- |
| `hls` | string | optional |
| `dash` | string | optional |
| `files` | list of [StreamFile](#streamfile) | optional |

### StreamFile

| Field | Type | Required |
| --- | --- | --- |
| `url` | string | yes |
| `mimeType` | string | yes |
| `kind` | string | yes |
| `width` | integer | optional |
| `height` | integer | optional |
| `fps` | integer | optional |
| `bitrate` | integer | optional |
| `codec` | string | optional |
| `contentLength` | integer | optional |
| `language` | string | optional |

### Subtitle

| Field | Type | Required |
| --- | --- | --- |
| `url` | string | yes |
| `language` | string | yes |
| `name` | string | optional |
| `mimeType` | string | yes |
| `autoGenerated` | boolean | optional |

### Channel

| Field | Type | Required |
| --- | --- | --- |
| `url` | string | yes |
| `name` | string | yes |
| `avatarUrl` | string | optional |
| `description` | string | optional |
| `subscriberCount` | integer | optional |
| `verified` | boolean | optional |
| `bannerUrl` | string | optional |
| `videos` | list of [VideoItem](#videoitem) | yes |
| `nextPage` | string | optional |

### CommentPage

| Field | Type | Required |
| --- | --- | --- |
| `comments` | list of [Comment](#comment) | yes |
| `nextPage` | string | optional |
| `disabled` | boolean | optional |

### Comment

| Field | Type | Required |
| --- | --- | --- |
| `id` | string | yes |
| `authorName` | string | yes |
| `authorUrl` | string | optional |
| `authorAvatarUrl` | string | optional |
| `text` | string | yes |
| `likeCount` | integer | optional |
| `publishedAt` | integer | optional |
| `replyCount` | integer | optional |
| `pinned` | boolean | optional |

### Resolved

| Field | Type | Required |
| --- | --- | --- |
| `kind` | string | yes |

### PluginReport

| Field | Type | Required |
| --- | --- | --- |
| `code` | string | yes |
| `detail` | string | optional |

### FetchRequest

| Field | Type | Required |
| --- | --- | --- |
| `method` | string | optional |
| `url` | string | yes |
| `headers` | object of string | optional |
| `body` | string | optional |
| `timeoutMs` | integer | optional |

### FetchResponse

| Field | Type | Required |
| --- | --- | --- |
| `status` | integer | optional |
| `url` | string | optional |
| `headers` | object of string | optional |
| `body` | string | optional |
| `error` | [PluginReport](#pluginreport) | optional |

### KVSet

| Field | Type | Required |
| --- | --- | --- |
| `key` | string | yes |
| `value` | string | yes |
| `ttlSeconds` | integer | optional |
