# 错误

插件失败时，三个人需要的东西各不相同。**观看者**需要知道这不是 TypeType 的问题，以及值不值得重试。**管理员**
需要详细信息。**作者**需要知道该报告哪个码。

## 插件报告什么 {#report}

函数要么返回结果，要么返回带有五个码之一的错误，以及给管理员看的详情：

| 码 | 何时使用 |
| --- | --- |
| `not_found` | 视频、频道或页面在该网站上不存在。 |
| `blocked` | 网站拒绝了：要求登录、地区限制、频率限制。 |
| `unavailable` | 网站宕机、太慢，或返回了插件无法读取的内容。 |
| `bad_input` | 请求对本插件没有意义，例如不属于它的链接。 |
| `unsupported` | 插件不提供此功能。 |

其他任何码都会被视为插件的缺陷（`plugin_invalid_output`）。

## 各应用收到什么 {#api}

服务器把它转换为 API 错误，带有稳定的 `code`、作出响应的插件，以及重试是否有用：

```json
{
  "error": "upstream_unavailable",
  "code": "upstream_unavailable",
  "source": "upstream",
  "plugin": {"id": "video.typetype.peertube", "name": "PeerTube", "version": "1.0.0"},
  "retryable": true,
  "requestId": "..."
}
```

| API 码 | HTTP | 来源 | 可重试 | 观看者看到的内容 |
| --- | --- | --- | --- | --- |
| `upstream_not_found` | 404 | `not_found` | 否 | PeerTube 读取的网站上已不存在此内容。 |
| `upstream_blocked` | 502 | `blocked` | 否 | PeerTube 读取的网站拒绝了该请求。 |
| `upstream_unavailable` | 503 | `unavailable` | 是 | PeerTube 读取的网站暂时没有响应。 |
| `plugin_bad_input` | 400 | `bad_input` | 否 | PeerTube 无法识别此链接或请求。 |
| `plugin_unsupported` | 400 | `unsupported` | 否 | PeerTube 不提供此功能。 |
| `plugin_timeout` | 504 | 达到时间限制 | 是 | PeerTube 响应超时，请稍后再试。 |
| `plugin_error` | 502 | 崩溃、内存限制 | 否 | PeerTube 处理此请求失败。问题出在插件，而不是 TypeType。 |
| `plugin_invalid_output` | 502 | 服务器无法读取的输出 | 否 | 与 `plugin_error` 相同。 |
| `plugin_disabled` | 503 | 已暂停或已隔离 | 是 | PeerTube 多次失败后已在此服务器上暂停，请稍后再试。 |

网页、电视和 Kodi 应用会带上插件名称显示这些消息。可重试的错误还带有 `Retry-After: 5`。

## 什么会算在插件头上 {#breaker}

只有插件自身造成的失败才会推动它的熔断器：`plugin_timeout`、`plugin_error` 和 `plugin_invalid_output`。视频不存在、
网站宕机或请求错误都不算。连续出现五次这类失败后，插件会暂停一分钟，暂停时间每次翻倍，最长十五分钟；一小时内
被暂停五次，就会被隔离，直到管理员重新启用。

## 管理员看到什么 {#admin}

管理控制台为每个插件显示其状态、调用次数、错误和响应时间，以及最近一次错误的码、来源、详情和请求 ID。同一个
请求 ID 也在服务器日志中，因此可以追查观看者的反馈。

管理操作有自己的错误码：

| 码 | HTTP | 含义 |
| --- | --- | --- |
| `plugin_approval_required` | 409 | 把 `"approve"` 设为响应中的策略，再发送同样的请求。在其中的 `denied` 列出你拒绝的权限。 |
| `plugin_host_taken` | 409 | 另一个已启用的插件已经拥有 `host` 的链接。 |
| `community_warning_not_acknowledged` | 400 | 开启社区来源需要接受警告。 |
| `plugin_not_installed` | 404 | 没有该 id 的插件。 |
| `plugin_no_previous_version` | 409 | 没有可以回退的版本。 |
| `plugin_change_failed` | 422 | 插件无法加载、清单测试未通过或违反了某条规则；`error` 会说明是哪一条。 |
