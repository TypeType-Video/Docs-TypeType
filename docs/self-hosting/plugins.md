# Plugins

Plugins add services to your instance, such as PeerTube, without changing TypeType. Once a plugin runs, its service
appears in the source picker of the web, TV, Android and Kodi apps for every user. Plugins need the
[Go server](/self-hosting/go-server).

Everything here is in the admin console, under **Plugins**.

## Turning plugins on {#turn-on}

Plugins are off on a new instance, and on an instance updated from a version without them. While they are off, no
plugin runs, the server never fetches a catalog, and plugin services disappear from every app. Turn on **Plugins on
this server** to use them. Turning them on installs nothing by itself.

Turning them off stops every plugin at once and keeps them installed with their settings. Use it as soon as you stop
trusting a plugin or a source: nothing runs again until you turn plugins back on, and you can still remove a plugin
while they are off.

## Sources {#sources}

A source is an index of plugins. Two are set up on a new instance:

| Source | Default | Content |
| --- | --- | --- |
| Official | on | Plugins maintained by TypeType |
| Community | off | Plugins written by other people |

While plugins are on, the catalog lists the plugins of the sources that are on. To use other indexes, set
`PLUGINS_OFFICIAL_INDEX_URL` or `PLUGINS_COMMUNITY_INDEX_URL` on the server.

## Turning on community plugins {#community}

Turning the community source on asks you to accept this warning:

> Community plugins are written by other people. Each build is tied to its public source, and each plugin only
> reaches the sites you approve, but TypeType does not review what they do.

What this means in practice:

- Every listed build comes from a public repository under a free license, and a build attestation proves which
  commit it was built from. You can read that code from the **Source code** link.
- A plugin runs in a sandbox and can only reach the hosts you approve, never your local network, except an address you
  type in its settings and approve. It never sees your users' accounts, history or tokens, except what a user accepts to
  give a plugin linked to accounts (see [Plugins linked to accounts](#accounts)).
- Nobody checks what it does with the sites it reaches, or whether those sites allow it. Install only what you
  would trust to run on your instance.

## Installing {#install}

Pick a plugin in the catalog and choose **Install**. Before it runs, you are asked to allow the sites it reaches:

- **Data it reads**: the hosts it calls for search, videos and pages.
- **Video and images it streams**: the hosts its media comes from. Your users' devices never contact them; the
  instance relays the media.
- **Links it opens**: links to these hosts, pasted in the search box, open in this plugin.

The plugin then runs its own tests against the real site. If they fail, it is not turned on and the error says why.
Two plugins cannot own links of the same host: the second one is refused and the message names the first.

## Settings {#settings}

Some plugins have settings, such as the PeerTube instances to use. Open **Settings** on the installed plugin. When a
change adds hosts, you approve them again before it is saved.

## Plugins linked to accounts {#accounts}

Some plugins act for each person who turns them on, for example to show what they watch somewhere else. When you
install one, the approval shows one line per permission it asks for, each with its own switch, and the hosts it keeps
connections open to:

| Permission | What it gives the plugin |
| --- | --- |
| What users play | The title, the channel and the position, as it happens |
| Watch history | What they watched before. It reads nothing for a user who keeps no history |
| The sound of what users play | The sound of YouTube videos, a few seconds ahead, which it can silence in places. TypeType never stores it, and sends it only to an address you approve |
| Addresses on your network | A service you run, such as `http://192.168.1.20:8000`, written in full |

Refuse one and the plugin works without it. To change your mind later, open **Permissions** on the installed plugin: a
switch turned off applies at once. The same place shows how many users turned the plugin on and how often it used each
permission, never who or what.

An address on your network comes from a setting you fill in. The server itself, the services TypeType runs on and public
addresses are refused even if you approve them.

<div class="tt-diagram" tabindex="0">
<!--@include: @/diagrams/en/06-account-plugins.svg-->
</div>

Installing it turns it on for nobody. Each user turns it on in **Settings > Plugins**, after a warning that lists what
it gets and the sites it can reach. From then on it gets what that user accepted, for every device. If an update asks
for more, you are asked first, then each user; until a user says yes, it gets nothing new about them. Turning it off,
removing the plugin or deleting the account deletes everything the user gave it.

Secret fields, such as a token, are stored encrypted with `PLUGIN_SECRET_ENCRYPTION_KEY`. The stack scripts create
this key when they set up the instance. If you run the server another way, set it to at least 32 random characters,
or point `PLUGIN_SECRET_ENCRYPTION_KEY_FILE` at a file that holds it. Without it, users can turn plugins on but cannot
save secrets. Keep the key: if it changes, the stored secrets can no longer be read and users have to type them again.

## Updates and rollback {#updates}

When a source lists a newer version, the plugin shows **Update to** that version. Updates are never installed by
themselves, and an update that needs new hosts or permissions asks you first.

The previous version is kept. **Go back to** puts it back in service. The server also does it by itself when, in the
30 minutes after an update, at least half of 10 or more calls fail by the plugin's own fault.

## Health and quarantine {#health}

Each plugin shows its calls, errors, response time, and its last error with a request id you can find in the
server log.

| State | Meaning |
| --- | --- |
| Running | Normal |
| Paused after failures | Five failures in a row by the plugin's own fault; it is tried again after a minute, then after longer pauses up to fifteen minutes |
| Quarantined | Paused five times within an hour. It stays off until you turn it on again |
| Disabled | You turned it off |

A missing video or a site that is down does not count against a plugin; only its own crashes, timeouts and invalid
answers do. Users see a message that names the plugin or its site, never TypeType.

## Removing {#remove}

**Remove** deletes the plugin. Its service disappears from every app. Reinstalling it later gives it the same service
number, so saved history and links keep working.

## Network {#network}

Plugins reach the sites from the server's address. To send them through a proxy or a VPN, set
`PLUGINS_OUTBOUND_PROXY_URL`. `PLUGINS_CACHE_DIR` keeps compiled plugins between restarts so the server starts faster;
by default it is in the system temporary directory.

For writing your own plugin, see [Plugins for developers](/developers/plugins/).
