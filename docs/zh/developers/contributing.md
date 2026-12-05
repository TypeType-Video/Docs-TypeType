# 参与贡献

每个仓库都有自己的 `CONTRIBUTING.md`，列出各自的检查。以下规则对所有仓库通用。

## 分支 {#branches}

| 分支 | 作用 |
| --- | --- |
| `dev` | 开发工作合入的地方。拉取请求以 `dev` 为目标。 |
| `staging` | 下一个版本的候选发布版，仅在有候选版的组件中存在。 |
| `main` | 已发布的代码。只随版本发布而前进。 |

播放器和插件仓库只有 `dev` 和 `main`：在那里，从 `main` 发布即为正式发布。[分支与版本](/zh/project/releases)
介绍了一个版本如何从 `dev` 进入候选发布版再到 `main`，以及每一步构建哪些镜像。

## 提交 {#commits}

```text
type: short description in the imperative
```

`type` 是 `feat`、`fix`、`refactor`、`perf`、`test`、`docs`、`build`、`ci`、`chore` 或 `style` 之一。整行不超过
72 个字符，每个提交只做一项改动：涉及多个领域的提交要按领域拆分。提交信息使用英文。

## 拉取请求 {#pull-requests}

- 以 `dev` 为目标创建，并说明改了什么、如何验证的。
- 先运行仓库的检查；CI 会再次运行，只有全部通过的拉取请求才会被合并。
- 不要在代码、日志或截图中放入令牌、cookie、密码或私有地址。

## 问题反馈 {#issues}

所有组件的错误和需求都提交到[中央问题跟踪](https://github.com/TypeType-Video/TypeType/issues)，即使修复属于其他
仓库。[报告问题](/zh/self-hosting/reporting-issues)说明了需要包含哪些内容。
