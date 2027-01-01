# 与账号关联的插件

大多数插件用来增加服务。与账号关联的插件则不同：每个用户自己开启它，填写它需要的内容（一项设置、一个令牌），服务器把该用户
的播放内容告诉它。插件随后在外部服务上代用户操作，例如在状态页上显示他们正在观看的内容。

[模板](https://github.com/TypeType-Video/TypeType-Plugin-Template)附带一个完整示例：用 `--features account` 构建。本页
以它为例。

## 每个人需要做什么 {#people}

| 谁 | 做什么 |
| --- | --- |
| 管理员 | 安装插件，批准它可以访问的主机，并逐项回答它请求的[权限](#permissions)。 |
| 用户 | 打开**设置 > 插件**，阅读插件会得到的内容和可以访问的网站，填写字段并开启。更新请求更多内容时，再次同意。 |
| 插件 | 得到管理员和用户都允许的内容，以及该用户填写的字段，仅此而已。 |

修改字段会关闭插件为该用户打开的套接字和定时器；关闭插件还会删除用户提供给它的内容。访客账号无法开启这些插件。

## 插件能看到什么 {#data}

每次调用都带有一个 `account`：

| 字段 | 内容 |
| --- | --- |
| `id` | 不透明的值，对该用户和该插件保持不变。另一个插件会得到另一个值；插件永远不知道用户的名字、邮箱或服务器标识符。 |
| `settings` | 用户填写的 `string` 和 `bool` 类型字段，均为字符串（bool 为 `"true"`）。 |
| `secrets` | `secret` 类型的字段。 |

机密在服务器上用 `PLUGIN_SECRET_ENCRYPTION_KEY` 加密，不再向任何人显示，只会为该用户提供给该插件。没有这个密钥时，服务器
拒绝保存机密（`plugin_secrets_unavailable`）。插件永远看不到其他账号、cookie 或 TypeType 令牌，只有获得下述权限后才能读取
用户的历史。

## 权限 {#permissions}

| 权限 | 清单如何请求 | 它提供什么 |
| --- | --- | --- |
| `playback` | `"capabilities": ["playback"]` | 用户实时的播放内容 |
| `history` | `account` 中的 `"history": true` | 用户以前看过的内容，[逐页读取](#history) |
| `local` | `network.local` | 管理员[自己网络](#local)中的服务 |

管理员在安装时逐项回答，之后也可以在插件所在行收回：立即生效。随后每个用户同意与自己有关的部分。更新请求更多内容时，先询问
管理员，再询问每个用户；在用户同意之前，插件不会得到与其有关的任何新内容。

每一项都可能被拒绝，因此其余功能必须继续工作：没有历史时，示例仍会显示状态。

## 清单 {#manifest}

```json
{
  "id": "org.example.status",
  "version": "0.1.0",
  "api": 1,
  "name": "Example status",
  "description": "Shows what you play and what you watched this week on a status page, as an example of a plugin linked to accounts.",
  "license": "MIT-0",
  "capabilities": ["playback"],
  "network": { "fetch": ["status.example.org"] },
  "account": {
    "history": true,
    "settings": [
      { "key": "token", "label": "Status token", "description": "The token your status page gives you.", "type": "secret" },
      { "key": "show_channel", "label": "Show the channel", "type": "bool", "default": true }
    ]
  }
}
```

- `"capabilities": ["playback"]` 使它成为与账号关联的插件。它不声明任何服务函数。
- `account.settings` 最多列出 8 个字段，类型为 `string`、`bool` 或 `secret`。键由小写字母、数字和 `_` 组成。
- `account` 中的 `"history": true` 请求观看历史。如果插件不需要，就不要写。
- `network.fetch` 列出它调用的主机。对这类插件，`tt_http_fetch` 还接受 `PUT`、`PATCH` 和 `DELETE`。`network.sockets` 列出
  它可以保持 WebSocket 连接的主机。

## 播放事件 {#events}

当用户开始、暂停、跳转、切换视频或停止时，服务器会用 `{account, event}` 调用 `playback`；没有变化时每分钟调用一次。对同一
用户的调用逐个按顺序到达。

| `event` 的字段 | 含义 |
| --- | --- |
| `session` | 不透明的值，代表一台设备上的一次播放。同一用户的两台设备是两个会话，各有自己的停止事件 |
| `state` | `playing`、`paused` 或 `stopped` |
| `videoUrl`、`title`、`channelName`、`channelUrl`、`thumbnailUrl` | 正在播放的内容；停止时没有 |
| `positionMs`、`durationMs` | 位置和时长；直播没有时长 |
| `isLive` | 直播 |
| `speed` | 播放速度（应用报告时才有） |
| `at` | 服务器收到的时间，自 Unix 纪元起的毫秒数 |

事件来自网页、Android、电视和 Kodi 应用在播放时向服务器报告的内容。2 分钟没有报告的应用视为已停止。`playback` 的结果会被
忽略；错误报告只为管理员记录。

## Rust 示例 {#example}

根据事件和用户设置生成的状态行：

```rust
pub fn status(acct: &AccountRef, ev: &PlaybackEvent) -> Option<String> {
    if ev.state == STOPPED || ev.title.is_empty() {
        return None;
    }
    let mut line = ev.title.clone();
    if acct.settings.get(SHOW_CHANNEL).is_none_or(|v| v == "true") && !ev.channel_name.is_empty() {
        line = format!("{line} - {}", ev.channel_name);
    }
    if ev.state == PAUSED {
        line.push_str(" (paused)");
    }
    Some(line)
}
```

发送它的请求。令牌只放在请求头中，不会出现在别处：

```rust
pub fn update(acct: &AccountRef, ev: &PlaybackEvent, week: Option<&Week>) -> Result<FetchRequest, Report> {
    let token = acct.secrets.get(TOKEN).filter(|t| !t.is_empty())
        .ok_or_else(|| Report::new(BAD_INPUT, "no token in the account settings"))?;
    Ok(FetchRequest {
        method: "PUT".into(),
        url: format!("https://{HOST}/api/status"),
        headers: BTreeMap::from([
            ("Authorization".into(), format!("Bearer {token}")),
            ("Content-Type".into(), "application/json".into()),
        ]),
        body: serde_json::json!({ "text": status(acct, ev), "week": week }).to_string(),
        ..Default::default()
    })
}
```

服务器调用的导出函数：

```rust
#[plugin_fn]
pub fn playback(Json(req): Json<PlaybackRequest>) -> FnResult<Json<Envelope<Value>>> {
    let week = if req.event.state == STOPPED { None } else { week(&req) };
    let done = update(&req.account, &req.event, week.as_ref()).and_then(|fetch| {
        let Json(resp) = unsafe { tt_http_fetch(Json(fetch)) }
            .map_err(|_| Report::new(UNAVAILABLE, "tt_http_fetch failed"))?;
        outcome(&resp)
    });
    Ok(Json(done.map(|()| serde_json::json!({})).into()))
}
```

`outcome` 转换响应：2xx 表示正常，401 和 403 为 `blocked`，其他为 `unavailable`。其详情只写状态码，绝不包含带有令牌的请求。

## 观看历史 {#history}

`tt_history` 读取用户看过的内容，最新的在前。它只在插件为该用户运行时可用，并且只返回该用户自己的历史。

| | |
| --- | --- |
| 输入 | `{cursor, limit}`：默认 25 项，最多 50 项。把上一页的 `nextCursor` 发回即可得到下一页 |
| 响应 | `{items, nextCursor}`；没有 `nextCursor` 表示到底了 |
| 每项 | `videoUrl`、`title`、`channelName`、`channelUrl`、`thumbnailUrl`、`durationMs`、`progressMs`、`watchedAt` |
| 限制 | 每个用户每分钟 30 页，每个插件 600 页 |

无法读取时它返回 `{"error": {code, detail}}`：`permission_denied`（管理员或用户已拒绝）、`history_off`（用户不保留历史）、
`rate_limited`、`bad_request` 或 `unavailable`。用户删除的视频也会从后续页面中消失。

示例统计最近 7 天的视频数量，并找出观看最多的频道。遇到更早的内容时，它就停在那一页：

```rust
pub fn week(now: i64, mut read: impl FnMut(&HistoryRequest) -> HistoryPage) -> Option<Week> {
    let (mut videos, mut channels) = (0, BTreeMap::<String, usize>::new());
    let mut ask = HistoryRequest { limit: PAGE, ..Default::default() };
    for _ in 0..MAX_PAGES {
        let page = read(&ask);
        if page.error.is_some() {
            return None;
        }
        let all = page.items.len();
        let recent = page.items.into_iter().filter(|v| v.watched_at > now - WEEK_MS);
        let before = videos;
        for video in recent {
            videos += 1;
            *channels.entry(video.channel_name).or_default() += 1;
        }
        if page.next_cursor.is_empty() || videos - before < all {
            break;
        }
        ask.cursor = page.next_cursor;
    }
    channels.remove("");
    let most = channels.into_iter().max_by_key(|(_, times)| *times);
    Some(Week { videos, channel: most.map(|(name, _)| name).unwrap_or_default() })
}
```

它用 `tt_kv_set` 把结果保留 10 分钟，而不是在每个事件时重新读取历史。

## 本地网络中的服务 {#local}

插件可以调用管理员在 TypeType 旁边运行的服务。地址从不写在清单中：管理员在 `list` 类型的设置里以 `host:port` 填写。

```json
"network": { "local": ["setting:service"] },
"settings": [{ "key": "service", "label": "Service address (host:port)", "type": "list" }]
```

插件读取该设置，并用 `tt_http_fetch` 调用 `http://host:port/...`。管理员会看到完整地址，并像批准主机一样批准它；更改地址会
再次询问。

- 只限该确切的名称和端口。没有通配符，也不跟随重定向。
- 即使已批准，以下地址也会以 `refused_address` 被拒绝：服务器自身、TypeType 所用的服务、云元数据地址和公网地址。每次连接都会
  重新检查名称。
- 管理员没有批准或已收回的地址会返回 `forbidden_host`。

## 视频的声音 {#sound}

带有 `"capabilities": ["audio"]` 的插件可以将用户播放内容中的片段静音。服务器会在播放器需要之前，对每段约 10 秒的声音用
`{account, clip}` 调用一次 `audio`，并等待需要静音的时刻。其余声音逐字节保持不变。

| `clip` 的字段 | 含义 |
| --- | --- |
| `videoUrl`、`piece` | 视频，以及这一段的编号 |
| `startMs`、`endMs` | 这一段在视频中的位置 |
| `leadMs` | `startMs` 之前附带的声音时长，最多 5 秒，插件之前已经收到过，这样被两段切开的词也能完整听到 |
| `language` | 音轨的语言（已知时） |
| `waiting` | 播放器现在就需要这一段：请尽快回答 |
| `deadlineMs` | 剩余时间。之后的回答会被丢弃 |

插件本身永远拿不到声音。它通过 `tt_http_fetch` 的 `form` 告诉服务器把声音发到哪里，且只适用于[本地地址](#local)：每个字段是
`{name, value}`，其中一个 `{name, fileName, sound: true}` 就是这一段声音本身，格式为 AAC。

```rust
#[plugin_fn]
pub fn audio(Json(req): Json<AudioRequest>) -> FnResult<Json<Envelope<AudioAnswer>>> {
    let fetch = FetchRequest {
        method: "POST".into(),
        url: format!("http://{}/v1/audio/transcriptions", service()),
        form: vec![
            FormField { name: "response_format".into(), value: "verbose_json".into(), ..Default::default() },
            FormField { name: "file".into(), file_name: "piece.aac".into(), sound: true, ..Default::default() },
        ],
        ..Default::default()
    };
    let Json(resp) = unsafe { tt_http_fetch(Json(fetch)) }?;
    Ok(Json(moments(&req.clip, &resp).into()))
}
```

插件还可以用 `tt_captions` 读取视频的自动字幕，用来核对听到的内容，或在没有语音服务时作答。调用一开始就用 `waitMs: 0`
请求一次：对某个视频的第一次请求会让服务器下载字幕。字幕到达之前，以及视频没有字幕时，`ready` 都为 false。每个词都有
时间，`[ __ ]` 表示被 YouTube 隐藏的词。

回答为 `{"mute": [{"startMs", "endMs"}]}`，使用视频的时间轴，最多 200 个时刻，且都在这一段之内。可以用 `tt_kv_set`
保存回答：同一段每次播放时编号和时间都相同。

- 支持 YouTube 视频和 Twitch 点播回放：不支持直播，也不支持剪辑。Twitch 没有字幕，因此 `ready` 始终为 false。
- 等待中的播放器在 3 秒后会得到原声。在此之前，插件正在等待的请求会以 `timeout` 结束，让它仍能用已有
  内容作答；排队的片段过多时会立即如此。出错或回答不合理时也保留原声：插件永远不会让播放停止。
- 连续失败 3 次后，服务器会暂停请求一分钟，之后每次加倍，最长 8 分钟。
- 每位用户每分钟 60 段，每个插件 600 段，每个会话同时 2 段。
- 服务器既不把声音写入磁盘，也不写入日志。

用文件试一试：`./typetype-plugin audio plugin.wasm sound.aac` 会打印这些时刻，`-captions file.vtt` 则为插件提供可读的
字幕。

## 套接字和定时器 {#sockets}

有些服务需要一直保持的连接。插件为用户运行时，可以调用 `extism:host/user` 命名空间中的这些宿主函数。它们返回
`{"ok": true}` 或 `{"ok": false, "error": {code, detail}}`。

| 导入 | 输入 | 限制 |
| --- | --- | --- |
| `tt_socket_open` | `{id, url, headers}` | `network.sockets` 中某主机 443 端口的 `wss://` URL；每个用户 2 个，每个插件 200 个 |
| `tt_socket_send` | `{id, text}` | 每条消息 64 KiB，每分钟 120 条 |
| `tt_socket_close` | `{id}` | |
| `tt_timer_set` | `{id, delayMs}` | 1 秒到 15 分钟后触发一次；每个用户 8 个 |
| `tt_timer_clear` | `{id}` | |

消息到达 `socket_message`（`{account, socket, text, tooLarge, dropped, closed, reason}`），每条最多 256 KiB，每分钟 120 条。
定时器调用 `timer`（`{account, timer}`）。对端断开套接字后，下一次打开需等待 1 秒，并逐次加倍，最长 5 分钟；在此之前
`tt_socket_open` 返回 `too_soon`，因此请设置定时器，而不要立即重试。套接字和定时器属于用户：当用户关闭插件、修改字段，或在
没有任何打开内容的情况下闲置 10 分钟时，它们会关闭。

## 测试 {#test}

```sh
cargo test --features account
cargo build --release --target wasm32-unknown-unknown --features account
```

在文件中提供用户会填写的字段：

```json
{ "settings": { "show_channel": "true" }, "secrets": { "token": "test-token" } }
```

```sh
./typetype-plugin run -account account.json plugin.wasm playback playing https://example.org/watch/1 "A video"
./typetype-plugin session -account account.json -wait 1m plugin.wasm playing https://example.org/watch/1 "A video"
```

`run` 发送一个事件。`session` 让插件为一个用户持续运行，以便观察它的套接字和定时器；`-gateway host=127.0.0.1:port` 把已批准
主机的套接字转到你电脑上的普通 WebSocket 服务器，`-history history.json` 为 `tt_history` 提供一份可读取的列表。即使使用
`-v`，工具也从不打印为账号所做调用的日志。

## 发布 {#ship}

在 `Cargo.toml` 的 `[features]` 下设置 `default = ["account"]`，让 CI 和发布流程构建这个插件，然后删除服务示例。发布方式与
其他插件相同：[发布](/zh/developers/plugins/publishing)。
