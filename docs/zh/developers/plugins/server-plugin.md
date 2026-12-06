# 编写服务器插件

本教程跟随 [PeerTube 插件](https://github.com/TypeType-Video/TypeType-Plugin-PeerTube)，从一个空仓库走到出现在
所有应用中的服务。它用 Rust 和 Extism PDK 编写；任何能用 Extism 构建 WebAssembly 的语言都可以，但模板和示例都是
Rust。

你需要带 `wasm32-unknown-unknown` 目标的 Rust、用于测试工具的 Go 1.27，以及一台你拥有管理员权限的 TypeType 服务器。

## 1. 从模板开始 {#template}

从 [TypeType-Plugin-Template](https://github.com/TypeType-Video/TypeType-Plugin-Template) 创建仓库（在 GitHub 上
点击 **Use this template**）并克隆。它已经能用假视频响应 `search` 和 `video`，在 `src/protocol.rs` 中包含协议类型，
带有测试，以及一个构建、检查并发布插件的 CI。

```sh
rustup target add wasm32-unknown-unknown
cargo test
```

在 `Cargo.toml`、`.github/workflows/release.yml` 的 `CRATE` 以及 `.woodpecker/ci.yaml` 中的 `.wasm` 路径里重命名
crate，然后在 `src/lib.rs` 中编写清单。发布工作流保留在 GitHub Actions 上：只有它能签署索引所检查的构建证明。
Woodpecker 文件在每次推送时运行相同的检查；请将其移植到你自己的 CI，或将其删除。

## 2. 编写清单 {#manifest}

清单说明插件是谁、响应什么、可以访问什么。PeerTube 是联邦式的：由管理员选择实例，因此主机来自一项设置。

```rust
"capabilities": ["search", "video", "channel", "comments", "trending"],
"network": {"fetch": ["setting:instances"], "media": ["*"], "urls": ["setting:instances"]},
"settings": [{
    "key": "instances",
    "label": "Instances",
    "type": "list",
    "default": ["framatube.org", "tilvids.com"]
}],
"tests": [
    {"function": "search", "input": {"query": "peertube"}, "nonEmpty": true},
    {"function": "trending", "input": {}, "nonEmpty": true}
]
```

- `fetch` 列出插件调用的主机，这里是管理员选择的实例。
- `media` 为 `*`，因为联邦视频的文件可能位于任何实例；管理员看到的是“任意公共网站”。
- `urls` 是由本插件打开其链接的主机：指向这些实例之一的链接会交给 PeerTube。
- `tests` 在服务器启用某个版本之前运行，必须针对真实服务通过。

[协议参考](/zh/developers/plugins/protocol#manifest)列出了每个字段和每项限制。

## 3. 通过宿主访问网站 {#fetch}

插件没有自己的网络。它通过 `tt_http_fetch` 请求服务器代为访问，或用 `tt_http_fetch_all` 一次发出最多八个请求。
PeerTube 把这些放在一个小 trait 后面，这样服务逻辑可以脱离宿主进行测试：

```rust
pub trait Http {
    fn get(&self, url: &str) -> Result<String, Report>;
    fn get_all(&self, urls: &[String], timeout_ms: u32) -> Vec<Result<String, Report>>;
}
```

`src/host.rs` 用宿主函数实现它，`src/service_tests.rs` 用预设的响应实现它。一次搜索用 `get_all` 同时查询所有实例，
每个实例限时 6 秒，因此慢的实例会被跳过，而不会拖住整页。

## 4. 说明是谁的问题 {#errors}

每次失败都会变成一个报告码。各应用会把它变成一条指明插件或其网站的消息：

```rust
pub fn status(url: &str, code: u16) -> Result<(), Report> {
    match code {
        200..=299 => Ok(()),
        400 | 404 | 410 => Err(Report::new(NOT_FOUND, format!("{url}: HTTP {code}"))),
        401 | 403 | 451 => Err(Report::new(BLOCKED, format!("{url}: HTTP {code}"))),
        _ => Err(Report::new(UNAVAILABLE, format!("{url}: HTTP {code}"))),
    }
}
```

宿主错误（`timeout`、`network`、`too_large`）同样是 `unavailable`。详情只给管理员看：写上 URL 和状态码。
[错误](/zh/developers/plugins/errors)说明了每个码最终会变成什么。

## 5. 把网站映射到协议 {#map}

- `src/links.rs` 读取 PeerTube 显示的链接（`/w/<id>`、`/videos/watch/<id>`、`/c/<handle>`、`/a/<handle>`），
  并支撑 `resolve_url`，告诉服务器一个链接是视频还是频道。
- `src/api.rs` 保存它读取的 PeerTube JSON；`src/map.rs` 把它转换成协议类型。
- `video` 在 `streams.hls` 中返回 PeerTube 提供的 HLS 播放列表，或在 `streams.files` 中返回它的文件，并把字幕放在
  `subtitles` 中。两者都没有时，报告 `unavailable` 并说明原因。
- 分页是一个不透明的字符串：返回 `nextPage`，服务器会在请求下一页时原样传回。

## 6. 测试 {#test}

```sh
cargo test
cargo build --release --target wasm32-unknown-unknown
```

然后用 `typetype-plugin` 工具在服务器的引擎中、按服务器的限制运行 `.wasm`
（[测试](/zh/developers/plugins/testing)说明了如何获取该工具）：

```sh
WASM=target/wasm32-unknown-unknown/release/typetype_plugin_peertube.wasm
./typetype-plugin validate $WASM
./typetype-plugin test $WASM
echo '{"instances": ["framatube.org"]}' > settings.json
./typetype-plugin run -settings settings.json $WASM search blender
```

```text
loaded video.typetype.peertube 1.0.0 in 201ms
search took 404ms
```

## 7. 在你的服务器上试用 {#try}

在管理控制台中，索引里的插件一键即可安装。你自己的构建可以用 `{"wasm": "<base64>"}` 发送到
`POST /admin/plugins/upload`：第一次的响应是 `409 plugin_approval_required`，附带需要批准的主机；带上
`"approve": <该策略>` 再发送同样的请求体即可启用。之后，它的服务会出现在每个应用的来源选择中。

## 8. 发布 {#publish}

推送一个与 `Cargo.toml` 一致的 `v<version>` 标签。CI 会为构建生成证明并发布版本，然后把插件加入索引：见
[发布](/zh/developers/plugins/publishing)。
