# 借助 AI 代理编写插件

插件模板的设计目标是让编程代理能和你一起把它变成一个可用的插件。它把规则、协议和检查写在同一份指南
`AGENTS.md` 中：必须遵守的规则、仓库结构、清单、每个函数及其类型、错误码、如何通过宿主访问网站、要运行的检查，
以及如何发布。其他文件只是把各个代理引向这份指南：

| 文件 | 读取者 |
| --- | --- |
| `AGENTS.md` | Codex、OpenCode、Cursor、GitHub Copilot，以及其他遵循 `AGENTS.md` 约定的代理 |
| `CLAUDE.md` | Claude Code，它通过该文件加载 `AGENTS.md` |
| `.claude/skills/typetype-plugin/SKILL.md` | Claude Code，作为 `typetype-plugin` skill |
| `.gemini/settings.json` | Gemini CLI，该文件让它读取 `AGENTS.md` |

## 工作方式 {#workflow}

1. 运行[插件目录中的命令](./index.md#ai-agent)，或从 [TypeType-Plugin-Template](https://github.com/TypeType-Video/TypeType-Plugin-Template) 创建你的仓库，然后用你的代理
   打开该文件夹。
2. 告诉它要支持哪个网站，以及你想要什么：搜索、视频、频道、评论、热门。如果该网站有公开的 API 文档，把它指给代理。
3. 让它修改 `src/` 和清单，并要求它运行指南中的每项检查。在宣布完成之前，它必须针对真实网站运行
   `typetype-plugin test`，并对每项能力运行一次 `typetype-plugin run`。
4. 亲自查看结果：清单中的主机，以及 `typetype-plugin validate` 显示的内容。管理员批准的正是这份列表。

## 仍然是你的职责 {#your-job}

- **许可。** 只为条款允许的网站编写插件，绝不编写绕过付费墙或账号规则的插件。索引会拒绝这类插件。
- **主机。** 只申请服务所需的最少主机。代理可能会为了消除某个错误而扩大列表；拒绝它。
- **密钥。** 插件没有自己的密钥。API 密钥是管理员填写的设置，绝不是写在代码里的值。
- **审查。** 插件以你的名义发布。在给版本打标签之前，先读一遍代码。

代理所依据的协议就是服务器检查的协议：有疑问时，它可以用 `typetype-plugin protocol` 打印参考。
