# Security and privacy

What each component keeps and what it sends out. A change that adds a new kind of stored data or a new outgoing
request should update this page. [Security boundaries](/self-hosting/security) covers the same ground for admins:
which ports to expose and which secrets to keep.

## Server {#server}

The server is the only component that holds personal data. It keeps it in PostgreSQL:

| Data | Notes |
| --- | --- |
| Accounts | Name, email if given, Argon2id password hash, avatar, settings |
| Sign-in sessions | The SHA-256 of each refresh token, never the token itself; access tokens are signed with `JWT_SECRET` |
| Library | Subscriptions and groups, history, progress, playlists, favorites, watch later, search history |
| Filters | Blocked channels, videos and keywords, allow lists, family and focus settings |
| Notifications | Read state, push devices (their endpoint and keys), what was already pushed |
| Recommendations | Feedback and settings, when the person uses them |
| Linked services | YouTube, Bilibili and Twitch sessions, encrypted with AES-GCM |
| Plugins | Installed plugins and, for account plugins, each person's settings and secrets, encrypted with `PLUGIN_SECRET_ENCRYPTION_KEY` |
| Bug reports | What the person wrote and the context the app attached |

Some state never reaches the database: SABR sessions and caches live in Dragonfly and expire, and the playback
sessions behind presence (`/sessions/playback/*`) stay in memory.

The server writes no access log. An error logs its request id and path, not the person or their address.

### What it sends out {#server-outgoing}

- To YouTube, Bilibili and NicoNico: the requests needed to extract and play what a person asked for, from the
  server's address, never the viewer's. Media goes through the server's `/media/` and SABR routes.
- To Token, Live, the Downloader and the Recommender: what each needs for one task, on the internal network. The
  Recommender receives the history it needs for one home page and keeps it for a few minutes.
- To push services: an encrypted notification (RFC 8291) for each device a person registered.
- From plugins: only the requests a plugin's manifest declares, to hosts the admin approved, never to private
  addresses. An account plugin receives what its person plays only after they turn it on, and its data is deleted
  when they turn it off. See [Account plugins](/developers/plugins/account-plugins).

## Token, Live and Downloader {#services}

- **Token** makes PO tokens, decodes the YouTube player and prepares SABR sessions. It receives video ids from the
  server, not who asked for them.
- **Live** talks to Twitch for the server. The Twitch account a person links is stored, encrypted, by the server,
  which passes its token to Live only with the requests made for that account.
- **Downloader** keeps its jobs and the finished files until they are deleted or its cleanup removes them. It only
  downloads the streams the server gives it.

## Clients {#clients}

The web app, the Android, TV, iOS and tvOS apps, and the Kodi add-on talk only to the server. They store the
server address, the sign-in tokens, the person's local settings and caches of what they showed. None of them
includes analytics or a crash reporter. A bug report leaves only when the person sends it, and goes to their own
instance.

## Rules for code {#rules}

- Never log tokens, cookies, passwords, secrets, email addresses or IP addresses.
- A secret is read from `NAME` or from a file at `NAME_FILE`, never from a command-line flag.
- A new outgoing request goes through the server, from the server's address. Clients never call a third-party site.
- A new stored field is deleted with the account, and appears in the account export when it belongs to the person.
