# 发布

插件通过 [TypeType-Plugins](https://github.com/TypeType-Video/TypeType-Plugins) 索引到达各服务器。索引用 sha256
锁定每个版本，因此版本一旦列入就不能再改变。

## 1. 发布版本 {#release}

在 `Cargo.toml` 中设置版本，提交，然后推送一个与之一致的标签：

```sh
git tag v1.0.0
git push origin v1.0.0
```

随后模板的 CI 会检查标签与 crate 版本一致，构建 `.wasm`，运行 `validate` 和清单测试，创建一个把文件与该标签提交
绑定的 GitHub 构建证明，并发布一个只包含该文件的版本。

## 2. 加入索引 {#index}

Fork TypeType-Plugins，并添加 `community/<你的 id 的最后一部分>.toml`：

```toml
id = "org.example.myservice"
name = "My service"
description = "One sentence that says what people get."
category = "service"
repository = "https://github.com/you/typetype-plugin-myservice"
author = "you"
license = "GPL-3.0-only"
homepage = "https://example.org"

[[versions]]
version = "1.0.0"
```

然后构建索引，它会下载你的版本、进行检查并写出生成的文件：

```sh
python3 tools/build_index.py --tool path/to/typetype-plugin
```

把你的条目和生成的文件一起提交，然后创建拉取请求。CI 会运行相同的检查。

发布新版本时，再添加一个 `[[versions]]` 块并重新构建。保留旧版本：运行旧版 TypeType 的服务器可能仍然需要它们。

## 图标 {#icon}

在仓库根目录放一个名为 `icon.png` 的正方形 PNG：边长 64 到 512 像素，最大 64 KiB。如果使用其他路径，请在条目中添加
`icon = "path/to/icon.png"`。SVG 会被拒绝，因为它可以包含脚本。

索引会把图标固定在你最新版本的提交上，并记录它的 sha256。服务器只下载一次，检查哈希和格式后由自己提供，因此用户的设备
从不访问 GitHub。没有图标时，插件目录和来源选择会显示一个中性的拼图图标。

## 检查哪些内容 {#criteria}

除非满足以下条件，否则构建会失败，条目会被拒绝：

- 仓库是公开的，且许可证是自由的 SPDX 许可证（GPL、AGPL、LGPL、MPL、EUPL、MIT、Apache、BSD、ISC、0BSD、MIT-0、
  Unlicense）；
- 版本中恰好有一个小于 32 MiB 的 `.wasm`，并带有该仓库在标签提交上的构建证明；
- 服务器引擎接受其清单，id 和版本与条目一致，且清单测试通过。

我还会人工审核条目，拒绝申请超出服务所需主机的插件，以及绕过网站付费墙或账号规则的插件。官方插件位于
TypeType-Video 的仓库和 `official/` 中。

## 客户端集成 {#integrations}

像 Kodi 插件这样的集成列在 `integrations/` 中，用一个链接代替版本：

```toml
id = "video.typetype.kodi"
name = "Kodi"
description = "Watch your TypeType server from Kodi: sign in with a code, subscriptions, search, history and playback."
category = "integration"
repository = "https://github.com/TypeType-Video/TypeType-Kodi"
author = "Priveetee"
license = "GPL-3.0-only"
link = "https://github.com/TypeType-Video/TypeType-Kodi#install"
```

管理控制台会在插件目录中显示它，并提供一个通向 `link` 的**打开**按钮。
