# Référence du protocole

Cette page est la sortie de `typetype-plugin protocol`, qui affiche la référence à partir des types que le serveur
décode lui-même : elle correspond donc toujours au serveur dont elle vient. Les tableaux restent en anglais, tels que
l'outil les affiche. Relancez-le après une mise à jour du serveur :

```sh
./typetype-plugin protocol
```

[Écrire un plugin serveur](/fr/developers/plugins/server-plugin) explique comment les éléments s'assemblent. Quelques
règles que les tableaux ne peuvent pas montrer :

- `id` est un nom de domaine inversé que vous contrôlez, `version` suit le versionnage sémantique, `license` est un
  identifiant SPDX, et `homepage` un lien https.
- Une liste réseau prend des noms d'hôtes, des jokers comme `*.example.org`, ou `setting:<key>` pour utiliser un réglage
  de type liste. `*` seul n'est accepté que dans `media`. `urls` demande au moins un hôte.
- Un réglage arrive au plugin par la config d'Extism : une chaîne telle quelle, une liste ou un booléen en JSON.
- `page` et `nextPage` sont des chaînes opaques ; un `nextPage` vide signifie la dernière page.
- Les dates sont en millisecondes depuis l'epoch (`publishedAt`) et les durées en secondes (`durationSeconds`).
- `account` et `network.sockets` ne sont acceptés qu'avec la capacité `playback` ou `audio`. Ce qu'un utilisateur
  remplit arrive au plugin dans le champ `account` de chaque appel, secrets compris, jamais par la configuration
  d'Extism.
- `network.local` n'accepte que `setting:<key>` d'un réglage de type liste, où l'admin saisit chaque adresse sous la
  forme `host:port`.

## Functions

Protocol version 1. Each export reads one JSON object and writes `{"ok": result}` or `{"error": PluginReport}`.

| Export | Declared by | Input | Result |
| --- | --- | --- | --- |
| `info` | always | nothing | [Manifest](#manifest) |
| `search` | search | [SearchRequest](#searchrequest) | [SearchPage](#searchpage) |
| `video` | video | [URLRequest](#urlrequest) | [Video](#video) |
| `channel` | channel | [URLRequest](#urlrequest) | [Channel](#channel) |
| `comments` | comments | [URLRequest](#urlrequest) | [CommentPage](#commentpage) |
| `trending` | trending | [PageRequest](#pagerequest) | [VideoPage](#videopage) |
| `resolve_url` | optional | [URLRequest](#urlrequest) | [Resolved](#resolved) |
| `playback` | playback | [PlaybackRequest](#playbackrequest) | ignored |
| `audio` | audio | [AudioRequest](#audiorequest) | [AudioAnswer](#audioanswer) |
| `socket_message` | a socket it opened | [SocketMessage](#socketmessage) | ignored |
| `timer` | a timer it set | [TimerRequest](#timerrequest) | ignored |

## Account host functions

Only while the plugin runs for a user, in namespace `extism:host/user`.

| Import | Input | Result |
| --- | --- | --- |
| `tt_socket_open` | [SocketOpen](#socketopen) | [HostResult](#hostresult) |
| `tt_socket_send` | [SocketSend](#socketsend) | [HostResult](#hostresult) |
| `tt_socket_close` | [Handle](#handle) | [HostResult](#hostresult) |
| `tt_timer_set` | [TimerSet](#timerset) | [HostResult](#hostresult) |
| `tt_timer_clear` | [Handle](#handle) | [HostResult](#hostresult) |
| `tt_history` | [HistoryRequest](#historyrequest) | [HistoryPage](#historypage) |
| `tt_captions` | [CaptionsRequest](#captionsrequest) | [CaptionsPage](#captionspage) |

## Values

| Name | Values |
| --- | --- |
| Capabilities | `search`, `video`, `channel`, `comments`, `trending`, `playback`, `audio` |
| Setting types | `string`, `list`, `bool` |
| Account setting types | `string`, `bool`, `secret` |
| Playback states | `playing`, `paused`, `stopped` |
| Report codes | `not_found`, `blocked`, `unavailable`, `bad_input`, `unsupported` |
| Stream file kinds | `muxed`, `video`, `audio` |
| Permissions | `playback`, `history`, `audio`, `local` |
| History errors | `permission_denied`, `rate_limited`, `bad_request`, `history_off`, `unavailable` |
| Link kinds | `video`, `channel`, `unknown` |

## Limits

| Limit | Value |
| --- | --- |
| Time per call | 10 s |
| Memory per instance | 64 MiB |
| Instances per plugin | 4 |
| Requests per call | 24 |
| Requests per batch | 8 |
| Time per request | 10 s |
| Response size | 4 MiB |
| Redirects | 3 |
| Store key length | 200 |
| Store value size | 256 KiB |
| Store lifetime | 1 h by default, 24 h at most |
| Store writes | 600 per minute |
| Hosts per network list | 64 |
| Settings | 16 |
| Account fields | 8 |
| Manifest tests | 8 |
| Sockets per user | 2 |
| Sockets per plugin | 200 |
| Socket message sent | 64 KiB |
| Socket message delivered | 256 KiB, larger ones arrive as tooLarge |
| Socket messages | 120 received and 120 sent per minute |
| Socket reopen | 1 s after the far end drops one, doubling up to 5 min while they keep dropping |
| Timers per user | 8 |
| Timer delay | 1 s to 15 min |
| History page | 25 items by default, 50 at most |
| History pages | 30 per user and 600 per plugin each minute |
| Sound pieces | 60 per user and 600 per plugin each minute, 2 at once |
| Moments per answer | 200 |
| Pause after the sound fails | 3 failures in a row, then 1 min, doubling up to 8 min |
| Local request body | 2 MiB |
| Playback reminder | every 1 min while nothing changes |
| Stopped after silence | 2 min |
| Session idle | 10 min |

## Types

A field marked optional may be left out; every other field must be present.

### Manifest

| Field | Type | Required |
| --- | --- | --- |
| `id` | string | yes |
| `version` | string | yes |
| `api` | integer | yes |
| `name` | string | yes |
| `description` | string | yes |
| `license` | string | yes |
| `homepage` | string | optional |
| `capabilities` | list of string | yes |
| `network` | [Network](#network) | yes |
| `settings` | list of [Setting](#setting) | optional |
| `account` | [Account](#account) | optional |
| `tests` | list of [Test](#test) | optional |

### Network

| Field | Type | Required |
| --- | --- | --- |
| `fetch` | list of string | yes |
| `media` | list of string | yes |
| `urls` | list of string | yes |
| `sockets` | list of string | optional |
| `local` | list of string | optional |

### Setting

| Field | Type | Required |
| --- | --- | --- |
| `key` | string | yes |
| `label` | string | yes |
| `description` | string | optional |
| `type` | string | yes |
| `default` | any JSON | optional |

### Test

| Field | Type | Required |
| --- | --- | --- |
| `function` | string | yes |
| `input` | any JSON | yes |
| `nonEmpty` | boolean | optional |

### SearchRequest

| Field | Type | Required |
| --- | --- | --- |
| `query` | string | yes |
| `page` | string | optional |

### URLRequest

| Field | Type | Required |
| --- | --- | --- |
| `url` | string | yes |
| `page` | string | optional |

### PageRequest

| Field | Type | Required |
| --- | --- | --- |
| `page` | string | optional |

### SearchPage

| Field | Type | Required |
| --- | --- | --- |
| `items` | list of [VideoItem](#videoitem) | yes |
| `channels` | list of [ChannelItem](#channelitem) | optional |
| `nextPage` | string | optional |

### VideoPage

| Field | Type | Required |
| --- | --- | --- |
| `items` | list of [VideoItem](#videoitem) | yes |
| `nextPage` | string | optional |

### VideoItem

| Field | Type | Required |
| --- | --- | --- |
| `url` | string | yes |
| `title` | string | yes |
| `thumbnailUrl` | string | optional |
| `uploaderName` | string | optional |
| `uploaderUrl` | string | optional |
| `uploaderAvatarUrl` | string | optional |
| `durationSeconds` | integer | optional |
| `viewCount` | integer | optional |
| `publishedAt` | integer | optional |
| `isLive` | boolean | optional |
| `shortDescription` | string | optional |

### ChannelItem

| Field | Type | Required |
| --- | --- | --- |
| `url` | string | yes |
| `name` | string | yes |
| `avatarUrl` | string | optional |
| `description` | string | optional |
| `subscriberCount` | integer | optional |
| `verified` | boolean | optional |

### Video

| Field | Type | Required |
| --- | --- | --- |
| `url` | string | yes |
| `title` | string | yes |
| `thumbnailUrl` | string | optional |
| `uploaderName` | string | optional |
| `uploaderUrl` | string | optional |
| `uploaderAvatarUrl` | string | optional |
| `durationSeconds` | integer | optional |
| `viewCount` | integer | optional |
| `publishedAt` | integer | optional |
| `isLive` | boolean | optional |
| `shortDescription` | string | optional |
| `description` | string | optional |
| `likeCount` | integer | optional |
| `dislikeCount` | integer | optional |
| `tags` | list of string | optional |
| `category` | string | optional |
| `license` | string | optional |
| `streams` | [Streams](#streams) | yes |
| `subtitles` | list of [Subtitle](#subtitle) | optional |
| `related` | list of [VideoItem](#videoitem) | optional |

### Streams

| Field | Type | Required |
| --- | --- | --- |
| `hls` | string | optional |
| `dash` | string | optional |
| `files` | list of [StreamFile](#streamfile) | optional |

### StreamFile

| Field | Type | Required |
| --- | --- | --- |
| `url` | string | yes |
| `mimeType` | string | yes |
| `kind` | string | yes |
| `width` | integer | optional |
| `height` | integer | optional |
| `fps` | integer | optional |
| `bitrate` | integer | optional |
| `codec` | string | optional |
| `contentLength` | integer | optional |
| `language` | string | optional |

### Subtitle

| Field | Type | Required |
| --- | --- | --- |
| `url` | string | yes |
| `language` | string | yes |
| `name` | string | optional |
| `mimeType` | string | yes |
| `autoGenerated` | boolean | optional |

### Channel

| Field | Type | Required |
| --- | --- | --- |
| `url` | string | yes |
| `name` | string | yes |
| `avatarUrl` | string | optional |
| `description` | string | optional |
| `subscriberCount` | integer | optional |
| `verified` | boolean | optional |
| `bannerUrl` | string | optional |
| `videos` | list of [VideoItem](#videoitem) | yes |
| `nextPage` | string | optional |

### CommentPage

| Field | Type | Required |
| --- | --- | --- |
| `comments` | list of [Comment](#comment) | yes |
| `nextPage` | string | optional |
| `disabled` | boolean | optional |

### Comment

| Field | Type | Required |
| --- | --- | --- |
| `id` | string | yes |
| `authorName` | string | yes |
| `authorUrl` | string | optional |
| `authorAvatarUrl` | string | optional |
| `text` | string | yes |
| `likeCount` | integer | optional |
| `publishedAt` | integer | optional |
| `replyCount` | integer | optional |
| `pinned` | boolean | optional |

### Resolved

| Field | Type | Required |
| --- | --- | --- |
| `kind` | string | yes |

### PluginReport

| Field | Type | Required |
| --- | --- | --- |
| `code` | string | yes |
| `detail` | string | optional |

### FetchRequest

| Field | Type | Required |
| --- | --- | --- |
| `method` | string | optional |
| `url` | string | yes |
| `headers` | object of string | optional |
| `body` | string | optional |
| `bodyBase64` | string | optional |
| `form` | list of [FormField](#formfield) | optional |
| `timeoutMs` | integer | optional |

### FormField

| Field | Type | Required |
| --- | --- | --- |
| `name` | string | yes |
| `value` | string | optional |
| `fileName` | string | optional |
| `sound` | boolean | optional |

### FetchResponse

| Field | Type | Required |
| --- | --- | --- |
| `status` | integer | optional |
| `url` | string | optional |
| `headers` | object of string | optional |
| `body` | string | optional |
| `error` | [PluginReport](#pluginreport) | optional |

### KVSet

| Field | Type | Required |
| --- | --- | --- |
| `key` | string | yes |
| `value` | string | yes |
| `ttlSeconds` | integer | optional |

### Account

| Field | Type | Required |
| --- | --- | --- |
| `settings` | list of [Setting](#setting) | optional |
| `history` | boolean | optional |

### AccountRef

| Field | Type | Required |
| --- | --- | --- |
| `id` | string | yes |
| `settings` | object of string | yes |
| `secrets` | object of string | yes |

### PlaybackRequest

| Field | Type | Required |
| --- | --- | --- |
| `account` | [AccountRef](#accountref) | yes |
| `event` | [PlaybackEvent](#playbackevent) | yes |

### PlaybackEvent

| Field | Type | Required |
| --- | --- | --- |
| `session` | string | optional |
| `state` | string | yes |
| `videoUrl` | string | optional |
| `title` | string | optional |
| `channelName` | string | optional |
| `channelUrl` | string | optional |
| `thumbnailUrl` | string | optional |
| `positionMs` | integer | optional |
| `durationMs` | integer | optional |
| `isLive` | boolean | optional |
| `speed` | number | optional |
| `at` | integer | yes |

### SocketMessage

| Field | Type | Required |
| --- | --- | --- |
| `account` | [AccountRef](#accountref) | yes |
| `socket` | string | yes |
| `text` | string | optional |
| `tooLarge` | boolean | optional |
| `dropped` | integer | optional |
| `closed` | boolean | optional |
| `reason` | string | optional |

### TimerRequest

| Field | Type | Required |
| --- | --- | --- |
| `account` | [AccountRef](#accountref) | yes |
| `timer` | string | yes |

### SocketOpen

| Field | Type | Required |
| --- | --- | --- |
| `id` | string | yes |
| `url` | string | yes |
| `headers` | object of string | optional |

### SocketSend

| Field | Type | Required |
| --- | --- | --- |
| `id` | string | yes |
| `text` | string | yes |

### TimerSet

| Field | Type | Required |
| --- | --- | --- |
| `id` | string | yes |
| `delayMs` | integer | yes |

### Handle

| Field | Type | Required |
| --- | --- | --- |
| `id` | string | yes |

### HostResult

| Field | Type | Required |
| --- | --- | --- |
| `ok` | boolean | yes |
| `error` | [PluginReport](#pluginreport) | optional |

### HistoryRequest

| Field | Type | Required |
| --- | --- | --- |
| `cursor` | string | optional |
| `limit` | integer | optional |

### HistoryPage

| Field | Type | Required |
| --- | --- | --- |
| `items` | list of [HistoryItem](#historyitem) | optional |
| `nextCursor` | string | optional |
| `error` | [PluginReport](#pluginreport) | optional |

### HistoryItem

| Field | Type | Required |
| --- | --- | --- |
| `videoUrl` | string | yes |
| `title` | string | yes |
| `channelName` | string | optional |
| `channelUrl` | string | optional |
| `thumbnailUrl` | string | optional |
| `durationMs` | integer | optional |
| `progressMs` | integer | optional |
| `watchedAt` | integer | yes |

### AudioRequest

| Field | Type | Required |
| --- | --- | --- |
| `account` | [AccountRef](#accountref) | yes |
| `clip` | [AudioClip](#audioclip) | yes |

### AudioClip

| Field | Type | Required |
| --- | --- | --- |
| `videoUrl` | string | yes |
| `piece` | integer | yes |
| `startMs` | integer | yes |
| `endMs` | integer | yes |
| `leadMs` | integer | yes |
| `language` | string | optional |
| `waiting` | boolean | yes |
| `deadlineMs` | integer | yes |

### AudioAnswer

| Field | Type | Required |
| --- | --- | --- |
| `mute` | list of [Moment](#moment) | yes |

### Moment

| Field | Type | Required |
| --- | --- | --- |
| `startMs` | integer | yes |
| `endMs` | integer | yes |

### CaptionsRequest

| Field | Type | Required |
| --- | --- | --- |
| `waitMs` | integer | optional |

### CaptionsPage

| Field | Type | Required |
| --- | --- | --- |
| `ready` | boolean | yes |
| `language` | string | optional |
| `words` | list of [CaptionWord](#captionword) | yes |
| `error` | [PluginReport](#pluginreport) | optional |

### CaptionWord

| Field | Type | Required |
| --- | --- | --- |
| `startMs` | integer | yes |
| `endMs` | integer | yes |
| `text` | string | yes |
