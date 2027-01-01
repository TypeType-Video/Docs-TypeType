# Plugins

A plugin adds something to TypeType without changing its code. There are two kinds.

| Kind | Runs on | Example | Installed by |
| --- | --- | --- | --- |
| Server plugin | The server, in a WebAssembly sandbox | [PeerTube](https://github.com/TypeType-Video/TypeType-Plugin-PeerTube) | The instance admin, from the console |
| Client integration | Another application | [Kodi add-on](https://github.com/TypeType-Video/TypeType-Kodi) | Each viewer, in that application |

A server plugin adds a **service**: its search, videos, channels, comments and trending page appear in the web, TV,
Android and Kodi apps at once, with no app update. A server plugin can also be **linked to accounts**: each user
turns it on for themselves, and it acts for them on another site with what they play
([Plugins linked to accounts](/developers/plugins/account-plugins)). A client integration is an app of its own that
talks to the TypeType API, like the official apps do.

## Start with your AI agent {#ai-agent}

In the plugin catalog of your instance, pick your agent to get a command that creates a plugin project from the
template, with the instructions your agent reads. You can also run it yourself:

```sh
curl -fsSL https://raw.githubusercontent.com/TypeType-Video/TypeType-Plugin-Template/main/install.sh | sh -s -- claude
```

Replace `claude` with `codex`, `opencode`, `gemini`, `cursor` or `copilot` for another agent.

## Official and community {#tiers}

The [TypeType-Plugins](https://github.com/TypeType-Video/TypeType-Plugins) index lists both:

- **Official** plugins are maintained in TypeType-Video repositories. The official source is on by default.
- **Community** plugins come from other authors. Their source is off until an admin turns it on and accepts a
  warning. Each one must be public, under a free license, and built by its own CI with a build attestation that ties
  the `.wasm` to its source commit; nobody reviews their code.

## Security model {#security}

A server plugin cannot harm the server or its users, even if its author wants to:

- **Sandbox.** It runs in WebAssembly ([Extism](https://extism.org/)). WASI is there for languages that need it,
  with no folder and no socket: no file system, no network of its own. Each call has a time limit, a memory limit
  and a request budget.
- **Network.** Its only way out is the host's `tt_http_fetch`, limited to the hosts its manifest declares and the
  admin approved; a plugin linked to accounts can also keep a WebSocket open to the hosts it declares for that.
  Private and local addresses are refused, redirects included, except a service address the admin typed in and
  approved for that plugin. The viewer's device never contacts the site: images and video go through signed links on
  the instance.
- **Data.** It never sees accounts, history, cookies or tokens. It gets the request (a query, a link, a page) and the
  settings the admin gave it, and keeps small values in its own store. A plugin linked to accounts also gets, for
  each user who turned it on, what that user accepted (what they play, and their watch history if it asks) and the
  fields they filled in, under an opaque id.
- **Approval.** Installing, updating or changing settings asks the admin again whenever the list of hosts
  or permissions grows.
- **Failure.** A plugin that keeps failing is paused, then quarantined; an update that fails most of its calls is
  rolled back by itself. Its errors name the plugin, never TypeType.

## In this section {#pages}

1. [Write a server plugin](/developers/plugins/server-plugin): PeerTube from start to finish.
2. [Plugins linked to accounts](/developers/plugins/account-plugins): act for each user who turns it on.
3. [Write a client integration](/developers/plugins/client-integration): the Kodi add-on.
4. [Protocol reference](/developers/plugins/protocol), generated from the server code.
5. [Errors](/developers/plugins/errors): the codes and what each person sees.
6. [Testing](/developers/plugins/testing) with the `typetype-plugin` tool.
7. [Publishing](/developers/plugins/publishing): release, attestation and the index.
8. [With an AI agent](/developers/plugins/ai-agents): the template and its skill.

Admins: [Plugins](/self-hosting/plugins) explains how to install and run them.
