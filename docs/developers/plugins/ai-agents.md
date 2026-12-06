# Write a plugin with an AI agent

The plugin template is made so that a coding agent can turn it into a working plugin with you. It carries the
rules, the protocol and the checks in one guide, `AGENTS.md`: the rules that are never optional, the repository
layout, the manifest, every function and its types, the error codes, how to call the site through the host, the
checks to run, and how to publish. The other files only point each agent at that guide:

| File | Read by |
| --- | --- |
| `AGENTS.md` | Codex, OpenCode, Cursor, GitHub Copilot and the other agents that follow the `AGENTS.md` convention |
| `CLAUDE.md` | Claude Code, which loads `AGENTS.md` from it |
| `.claude/skills/typetype-plugin/SKILL.md` | Claude Code, as the `typetype-plugin` skill |
| `.gemini/settings.json` | Gemini CLI, which it tells to read `AGENTS.md` |

## How to work with it {#workflow}

1. Run the [command from the plugin catalog](./index.md#ai-agent), or create your repository from
   [TypeType-Plugin-Template](https://github.com/TypeType-Video/TypeType-Plugin-Template), and open the folder
   with your agent.
2. Tell it which site to support and what you want: search, videos, channels, comments, trending. Point it at the
   site's public API documentation if it has one.
3. Let it change `src/` and the manifest, and ask it to run every check in the guide. It must run
   `typetype-plugin test` and one `typetype-plugin run` of each capability against the real site before it says the
   work is done.
4. Read the result yourself: the hosts in the manifest, and what `typetype-plugin validate` shows. The admin approves
   exactly that list.

## What stays your job {#your-job}

- **Permission.** Only write a plugin for a site whose terms let you, and never one that works around a paywall or an
  account rule. The index refuses those.
- **Hosts.** Ask for the fewest hosts the service needs. An agent may widen the list to make an error go away; refuse
  it.
- **Secrets.** A plugin has no secret of its own. API keys are settings the admin enters, never a value in the code.
- **Review.** You publish the plugin under your name. Read the code before you tag a release.

The protocol the agent works against is the one the server checks: when in doubt, it can print the reference with
`typetype-plugin protocol`.
