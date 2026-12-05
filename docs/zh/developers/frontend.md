# 网页应用

[TypeType-Frontend](https://github.com/TypeType-Video/TypeType-Frontend) 是网页应用及其管理控制台：一个 Bun
monorepo，`apps/web` 中是 React 19 应用，采用 MIT 许可证。

## 代码结构 {#layout}

| 路径 | 内容 |
| --- | --- |
| `apps/web/src/routes` | 页面及其数据加载器（TanStack Router） |
| `apps/web/src/components` | 共享界面和播放器外壳 |
| `apps/web/src/lib` | API 客户端、流选择、错误消息 |
| `apps/web/src/hooks` | 查询和功能行为（TanStack Query） |
| `apps/web/src/settings`、`apps/web/src/stores` | 客户端的持久化选项（Zustand） |
| `apps/web/messages` | 翻译，每种语言一个 JSON 文件 |
| `apps/web/tests` | 单元测试（`bun test`） |

## 连接本地服务器运行 {#run}

```sh
bun install --frozen-lockfile
bun run dev
```

应用在 `http://localhost:5173` 打开，并期望 API 位于 `http://localhost:8080`。如需连接其他服务器，在
`apps/web/.env` 中设置 `VITE_DEV_PROXY_TARGET`（开发代理转发 `/api` 的目标）和 `VITE_API_URL`。启动
[服务器](/zh/developers/server#build)时设置 `ALLOWED_ORIGINS=http://localhost:5173`。

## 翻译 {#translations}

每段可见文字都是 `apps/web/messages/en.json` 中的一条消息，在同一文件夹的其他文件中翻译，并由 Paraglide 编译
（`bun run localize`，构建时也会执行）。代码通过 `m.message_key()` 读取。新消息要加入每个语言文件；
`bun run localization:report -- --markdown` 会列出缺失的内容。

## 检查 {#checks}

推送前全部运行；CI 也会运行相同的检查：

```sh
bun run check
bun run test
bun run knip
bun run sherif
bun run build
```

`check` 编译消息、检查每种语言是否齐全，并运行 Biome（格式和 lint）；`knip` 查找未使用的文件和导出，`sherif`
检查 monorepo，`build` 在 Vite 之前运行 `tsc -b`。

## 约定 {#conventions}

- 服务器错误按其 `code` 通过消息显示，从不显示原始文本。
- YouTube 的播放引擎是 [`@typetype/mse`](/zh/developers/player)，锁定到确切版本。
- 组件保持小巧并按职责拆分；共享逻辑放在 `lib` 或 `hooks` 中。
