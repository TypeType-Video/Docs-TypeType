# 插件

插件可以在不修改代码的情况下为 TypeType 增加内容。插件分为两类。

| 类型 | 运行位置 | 示例 | 安装者 |
| --- | --- | --- | --- |
| 服务器插件 | 服务器上的 WebAssembly 沙箱 | [PeerTube](https://github.com/TypeType-Video/TypeType-Plugin-PeerTube) | 实例管理员，在控制台中安装 |
| 客户端集成 | 另一个应用 | [Kodi 插件](https://github.com/TypeType-Video/TypeType-Kodi) | 每位观看者，在该应用中安装 |

服务器插件增加一个**服务**：它的搜索、视频、频道、评论和热门页面会同时出现在网页、电视、Android 和 Kodi 应用中，
无需更新任何应用。客户端集成是一个独立的应用，像官方应用一样与 TypeType API 通信。

## 从你的 AI 智能体开始 {#ai-agent}

在你的实例的插件目录中选择你的智能体，即可得到一条命令：它会根据模板创建一个插件项目，并附带你的智能体会读取的说明。
你也可以自己运行它：

```sh
curl -fsSL https://raw.githubusercontent.com/TypeType-Video/TypeType-Plugin-Template/main/install.sh | sh -s -- claude
```

如需使用其他智能体，请把 `claude` 换成 `codex`、`opencode`、`gemini`、`cursor` 或 `copilot`。

## 官方与社区 {#tiers}

[TypeType-Plugins](https://github.com/TypeType-Video/TypeType-Plugins) 索引同时列出两者：

- **官方**插件在 TypeType-Video 的仓库中维护。官方来源默认开启。
- **社区**插件来自其他作者。在管理员开启并接受警告之前，它们的来源保持关闭。每个社区插件都必须公开、采用自由
  许可证，并由它自己的 CI 构建，附带把 `.wasm` 与源代码提交绑定在一起的构建证明；没有人审查它们的代码。

## 安全模型 {#security}

即使作者有意为之，服务器插件也无法伤害服务器或其用户：

- **沙箱。** 它运行在 WebAssembly（[Extism](https://extism.org/)）中。WASI 提供给需要它的语言使用，但没有目录也
  没有套接字：没有文件系统，也没有自己的网络。每次调用都有时间限制、内存限制和请求预算。
- **网络。** 它唯一的出口是宿主提供的 `tt_http_fetch`，且仅限于清单中声明并经管理员批准的主机。与账号关联的
  插件还可以与它为此声明的主机保持 WebSocket 连接。私有地址和本地地址会被拒绝，重定向后也一样，除非是管理员为该插件
  填写并批准的服务地址。观看者的设备从不联系该网站：图片和视频都经由实例的签名链接传输。
- **数据。** 它永远看不到账号、历史、cookie 或令牌。它只收到请求（一次搜索、一个链接、一页）和管理员给它的设置，
  并在自己的存储中保存少量数据。与账号关联的插件还会以不透明标识符获得每个开启它的用户所同意的内容（播放内容，以及
  它请求时的观看历史）和该用户填写的字段。
- **批准。** 安装、更新或修改设置时，只要主机或权限列表变长，就会再次征求管理员同意。
- **故障。** 不断失败的插件会被暂停，然后被隔离；大部分调用失败的更新会自动回退到上一个版本。它的错误会指明是
  哪个插件，而不是 TypeType。

## 本部分内容 {#pages}

1. [编写服务器插件](/zh/developers/plugins/server-plugin)：从头到尾完成 PeerTube。
2. [与账号关联的插件](/zh/developers/plugins/account-plugins)：为每个开启它的用户执行操作。
3. [编写客户端集成](/zh/developers/plugins/client-integration)：Kodi 插件。
4. [协议参考](/zh/developers/plugins/protocol)，由服务器代码生成。
5. [错误](/zh/developers/plugins/errors)：错误码以及每个人看到的内容。
6. 用 `typetype-plugin` 工具[测试](/zh/developers/plugins/testing)。
7. [发布](/zh/developers/plugins/publishing)：版本、构建证明和索引。
8. [借助 AI 代理](/zh/developers/plugins/ai-agents)：模板及其 skill。

管理员：[插件](/zh/self-hosting/plugins)介绍了如何安装和运行插件。
