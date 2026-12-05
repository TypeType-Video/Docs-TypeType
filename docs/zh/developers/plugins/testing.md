# 测试

插件在三个层面上测试：它自己的单元测试、借助 `typetype-plugin` 工具在服务器引擎中测试，以及在真实服务器上测试。

## 单元测试 {#unit}

像模板和 PeerTube 插件那样，把网站逻辑放在一个小接口之后，并在本机用预设的响应测试：

```sh
cargo test
```

这些测试几毫秒就能跑完，而且不需要网络。

## typetype-plugin 工具 {#tool}

`typetype-plugin` 把 `.wasm` 加载到与服务器相同的引擎中，使用相同的限制、沙箱和网络规则。从服务器源代码构建它：

```sh
git clone --depth 1 --branch dev https://github.com/TypeType-Video/TypeType-Server-Go server
(cd server && go build -o ../typetype-plugin ./cmd/typetype-plugin)
```

| 命令 | 作用 |
| --- | --- |
| `typetype-plugin validate plugin.wasm` | 加载插件并检查其清单和限制 |
| `typetype-plugin test plugin.wasm` | 针对真实网站运行清单测试 |
| `typetype-plugin run plugin.wasm <函数> <参数>` | 调用一个函数并打印其响应 |
| `typetype-plugin protocol` | 打印[协议参考](/zh/developers/plugins/protocol) |

`run` 接受 `search <query> [page]`、`video <url>`、`channel <url> [page]`、`comments <url> [page]`、
`trending [page]` 或 `resolve <url>`。`validate`、`test` 和 `run` 都支持两个选项：

- `-settings settings.json` 提供管理员会设置的值，例如 `{"instances": ["framatube.org"]}`。
- `-v` 打印插件的日志。

```sh
./typetype-plugin run -settings settings.json plugin.wasm resolve https://framatube.org/w/abc
```

```text
resolve took 3ms
{
  "kind": "video"
}
```

工具会打印加载和每次调用所用的时间；服务器会在 10 秒后中止一次调用。

## 在服务器上 {#server}

运行你自己的服务器（见[服务器](/zh/developers/server#build)），然后按
[编写服务器插件](/zh/developers/plugins/server-plugin#try)所示，用 `POST /admin/plugins/upload` 发送构建。接着在
各应用中检查：搜索、一个视频、一个频道、评论、热门页面，以及粘贴到搜索框的链接。切断网站的网络或请求一个不存在
的视频，以观看者的视角查看你的[错误](/zh/developers/plugins/errors)。

## 在 CI 中 {#ci}

模板的 CI 会运行 clippy 和单元测试，构建 `.wasm`，然后用从服务器 `dev` 分支构建的工具运行 `validate` 和 `test`，
这样协议变化会在你的用户遇到之前暴露出来。
