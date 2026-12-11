# Live 和 Token

服务器背后有两个服务。客户端从不直接调用它们。

## Token {#token}

[TypeType-Token](https://github.com/TypeType-Video/TypeType-Token) 是一个 Bun 服务，完成本应由浏览器完成的
YouTube 工作：

- 获取访客数据和 BotGuard 挑战，并生成 PO 令牌；
- 在本地解码播放器签名和限速参数，不依赖第三方服务；
- 返回服务器所需的 WEB 和 MWEB SABR 会话元数据；
- 解析字幕轨道，并运行一次性的 YouTube 登录会话。

服务器通过 `SUBTITLE_SERVICE_URL`（默认 `http://typetype-token:8081`）访问它。它的路由（如 `/potoken?videoId=`
和 `/youtube/sabr/session?videoId=`）是内部接口：永远不要把它放在公开代理后面。

```sh
bun install --frozen-lockfile
bun run start
bun run lint
bun test
```

## Live {#live}

[TypeType-Live](https://github.com/TypeType-Video/TypeType-Live) 是一个用于 Twitch 的 Go 服务：

- 以 Twitch 自家应用的方式读取直播，并重写每个 HLS 播放列表，让分段经由实例的签名链接传输；观看者的浏览器
  从不联系 Twitch；
- 在 Twitch 提供无广告备用流时切换过去以跳过广告，否则剪掉广告分段；
- 每个频道只保持一个匿名聊天连接，并与所有观看者共享；发言需要关联账号，在 twitch.tv/activate 用代码关联。

<div class="tt-diagram" tabindex="0">
<!--@include: @/diagrams/zh/10-twitch-live.svg-->
</div>

它与服务器共享一个密钥（`LIVE_SECRET`），从不对外开放端口。它的 `check.sh` 会运行测试和 linter。
[Twitch](/zh/self-hosting/twitch) 介绍了如何启用它。
