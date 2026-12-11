# API-Referenz

Jeder Client spricht mit dem Server über HTTP und JSON. Der Vertrag ist `api/openapi.yaml` in
[TypeType-Server-Go](https://github.com/TypeType-Video/TypeType-Server-Go/tree/dev/api), von Hand gepflegt. Diese
Seite liefert ihn als eine Datei, [`openapi.yaml`](https://typetype-video.github.io/Docs-TypeType/openapi.yaml), zum
Öffnen in Swagger UI, Redoc, Postman oder einem Client-Generator. Diese Seite listet ihn auf, dann die Routen, die der
Server beantwortet, die der Vertrag aber noch nicht beschreibt. Beides stammt vom Branch `dev` bei Commit `b898c32`.
Die Zusammenfassungen bleiben wie im Vertrag auf Englisch.

So rufen Sie sie auf:

- Der Server beantwortet jeden Pfad mit und ohne Präfix `/api`. Hinter dem Web-Container nehmen Sie `/api`.
- Angemeldete Aufrufe senden `Authorization: Bearer <access token>`. [Server](/de/developers/server#api) erklärt die
  Tokens, die Schutzfunktionen und das Fehlerformat `{"error", "code", "requestId"}`.
- Ein Pfad, der auf `...` endet, nimmt den Rest der URL, etwa einen Videolink: `/progress/https://...`.

## Im Vertrag {#contract}

### content

| Methode | Pfad | Zusammenfassung |
| --- | --- | --- |
| `GET` | `/videos/titles` | Titles of Bilibili and NicoNico videos named by their id |

### downloader

| Methode | Pfad | Zusammenfassung |
| --- | --- | --- |
| `GET` | `/downloader/health` | Downloader liveness check |
| `GET` | `/downloader/health/deep` | Downloader dependency health check |
| `POST` | `/downloader/jobs` | Create a download job |
| `DELETE` | `/downloader/jobs/{id}` | Delete a completed download job |
| `GET` | `/downloader/jobs/{id}` | Get a download job |
| `GET` | `/downloader/jobs/{id}/artifact` | Download or redirect to a completed artifact |
| `POST` | `/downloader/jobs/{id}/cancel` | Cancel a queued or running download job |
| `GET` | `/downloader/jobs/{id}/events` | Stream download progress events |

### extraction

| Methode | Pfad | Zusammenfassung |
| --- | --- | --- |
| `GET` | `/channel` | Get channel metadata and videos |
| `POST` | `/channel/page` | Get channel metadata and videos with pagination cursor in JSON body |
| `GET` | `/channel/playlists` | Get channel playlists |
| `GET` | `/channel/posts` | Get YouTube channel community posts |
| `GET` | `/comments` | Get comments for a stream |
| `GET` | `/comments/replies` | Get replies for a comment thread |
| `GET` | `/comments/voice` | Get the audio of a YouTube comment voice reply |
| `GET` | `/live-chat` | Stream read-only YouTube live chat messages |
| `GET` | `/playlist` | Get public YouTube playlist videos |
| `GET` | `/podcasts` | Get YouTube channel podcasts and episodes |
| `GET` | `/podcasts/episodes` | Get YouTube podcast playlist episodes |
| `GET` | `/proxy` | Retrieve proxied media |
| `GET` | `/search` | Search videos by service |
| `GET` | `/search/filters` | Get search filters by service |
| `GET` | `/streams/audio-only` | Resolve a progressive audio-only media source |
| `GET` | `/streams/audio-only/source` | Stream a signed audio-only media source |
| `GET` | `/streams/bilibili` | Extract BiliBili stream metadata |
| `GET` | `/streams/niconico` | Extract NicoNico stream metadata |
| `GET` | `/streams/youtube/live` | Resolve a known YouTube live stream directly to HLS |
| `GET` | `/streams/youtube/sabr` | Resolve YouTube playback metadata with HLS for live streams and SABR for VOD |
| `GET` | `/streams/youtube/sabr/bootstrap` | Resolve early playback metadata with HLS for live streams and SABR formats for VOD |

### health

| Methode | Pfad | Zusammenfassung |
| --- | --- | --- |
| `GET` | `/health` | Server liveness check |

### links

| Methode | Pfad | Zusammenfassung |
| --- | --- | --- |
| `GET` | `/links/b23/{code}` | Resolve a b23.tv share link to its bilibili.com page |

### metadata

| Methode | Pfad | Zusammenfassung |
| --- | --- | --- |
| `DELETE` | `/admin/server/notice` | Drop the active server notice |
| `POST` | `/admin/server/notice` | Announce a restart, an update or a maintenance to every client |
| `GET` | `/instance` | Public instance metadata |
| `GET` | `/server/events` | Stream server notices for every client |

### playback

| Methode | Pfad | Zusammenfassung |
| --- | --- | --- |
| `GET` | `/media/{handle}` | Retrieve provider media through an opaque temporary handle |
| `GET` | `/sabr/download/{videoId}` | Stream selected YouTube SABR tracks for the Downloader |
| `DELETE` | `/sabr/playback/{id}` | Release a SABR playback session the client no longer plays |
| `POST` | `/sabr/playback/{id}` | Create a SABR session or transfer a matching prewarmed session |
| `POST` | `/sabr/playback/{sessionId}/position` | Update the SABR playhead, active formats, ranges, and playback rate |
| `POST` | `/sabr/playback/{sessionId}/prefetch` | Advance demand-driven SABR preparation for the current window |
| `POST` | `/sabr/playback/{sessionId}/segments` | Read the currently prepared SABR segment window without starting demand |
| `POST` | `/sabr/playback/{sessionId}/window` | Update playback state and return the current playable SABR window |
| `GET` | `/subtitles/youtube/{videoId}` | Retrieve a YouTube subtitle track |

### portability

| Methode | Pfad | Zusammenfassung |
| --- | --- | --- |
| `POST` | `/portability/exports` | Create an account export |
| `GET` | `/portability/formats` | List supported portability adapters |
| `POST` | `/portability/imports` | Upload and analyze an account backup |
| `DELETE` | `/portability/jobs/{id}` | Delete an owned portability job and its temporary files |
| `GET` | `/portability/jobs/{id}` | Read an owned portability job |
| `POST` | `/portability/jobs/{id}/apply` | Apply selected previewed categories |
| `GET` | `/portability/jobs/{id}/artifact` | Download a completed export artifact |
| `POST` | `/portability/jobs/{id}/cancel` | Cancel an active portability job |
| `GET` | `/portability/jobs/{id}/report` | Read the durable result and compatibility report for an owned job |

### rss

| Methode | Pfad | Zusammenfassung |
| --- | --- | --- |
| `GET` | `/admin/rss/feeds` | List private RSS feeds across the instance |
| `DELETE` | `/admin/rss/feeds/{id}` | Revoke and delete one RSS feed as an admin |
| `PUT` | `/admin/rss/feeds/{id}/enabled` | Enable or disable one RSS feed as an admin |
| `PUT` | `/admin/rss/users/{id}/enabled` | Enable or disable RSS for one account |
| `GET` | `/rss/feeds` | List private RSS feeds for the current account |
| `POST` | `/rss/feeds` | Create a private RSS feed |
| `DELETE` | `/rss/feeds/{id}` | Delete a private RSS feed |
| `PUT` | `/rss/feeds/{id}` | Replace a private RSS feed configuration |
| `GET` | `/rss/feeds/{id}.xml` | Read a private RSS 2.0 document |
| `PUT` | `/rss/feeds/{id}/enabled` | Enable or disable a private RSS feed |
| `POST` | `/rss/feeds/{id}/regenerate` | Revoke the current secret and issue a new private URL |

### twitch

| Methode | Pfad | Zusammenfassung |
| --- | --- | --- |
| `DELETE` | `/twitch/account` | Unlink the Twitch account and revoke its token |
| `GET` | `/twitch/account` | Linked Twitch account of the signed in user |
| `POST` | `/twitch/account/device` | Start a Twitch device code login (code to type on twitch.tv/activate) |
| `POST` | `/twitch/account/poll` | Poll the device code login; stores the encrypted token when Twitch confirms |
| `GET` | `/twitch/channels/{login}` | Twitch channel and its current live |
| `GET` | `/twitch/channels/{login}/clips` | Clips of a channel |
| `GET` | `/twitch/channels/{login}/videos` | Past broadcasts of a channel |
| `GET` | `/twitch/chat/assets` | Global chat badges and emotes |
| `GET` | `/twitch/chat/{login}/assets` | Chat badges and 7TV, BTTV and FFZ emotes of a channel |
| `GET` | `/twitch/chat/{login}/events` | Live chat as server sent events |
| `GET` | `/twitch/chat/{login}/highlights` | The running poll and the pinned message of a live chat |
| `POST` | `/twitch/chat/{login}/messages` | Send a chat message with the linked account |
| `GET` | `/twitch/clips/{slug}` | Clip with proxied MP4 qualities |
| `GET` | `/twitch/games` | Top Twitch categories |
| `GET` | `/twitch/games/{slug}/streams` | Lives of a Twitch category |
| `GET` | `/twitch/live/{login}` | Current live with a signed HLS link served by TypeType-Live |
| `GET` | `/twitch/me/emotes/{login}` | Twitch emotes the linked account can use in a channel |
| `GET` | `/twitch/me/follows` | Channels the linked account follows |
| `DELETE` | `/twitch/me/follows/{login}` | Unfollow a channel with the linked account |
| `GET` | `/twitch/me/follows/{login}` | Whether the linked account follows a channel |
| `PUT` | `/twitch/me/follows/{login}` | Follow a channel with the linked account |
| `GET` | `/twitch/me/live` | Live channels the linked account follows |
| `GET` | `/twitch/me/videos` | Past broadcasts of the channels the linked account follows, newest first |
| `POST` | `/twitch/polls/vote` | Vote in the running poll of a chat with the linked account |
| `GET` | `/twitch/search` | Search Twitch channels, categories or lives |
| `GET` | `/twitch/streams` | Most watched Twitch lives |
| `GET` | `/twitch/tags/{tag}/streams` | Lives carrying a Twitch tag, most watched first |
| `GET` | `/twitch/videos/{id}` | Past broadcast with a signed HLS link |
| `GET` | `/twitch/videos/{id}/chapters` | Game chapters of a past broadcast |
| `GET` | `/twitch/videos/{id}/comments` | Chat of a past broadcast, from an offset in seconds or a page cursor |

### user-data

| Methode | Pfad | Zusammenfassung |
| --- | --- | --- |
| `GET` | `/admin/allowed/playlists` | List global allowed playlists |
| `POST` | `/admin/allowed/playlists` | Add a global allowed playlist |
| `DELETE` | `/admin/allowed/playlists/{playlistUrl}` | Delete a global allowed playlist |
| `GET` | `/admin/recommender/feedback` | What users chose and said about the recommender |
| `GET` | `/admin/recommender/status` | State of the optional recommender |
| `GET` | `/admin/settings` | Get instance admin settings |
| `PUT` | `/admin/settings` | Replace instance admin settings |
| `GET` | `/admin/users` | List users for admin management |
| `GET` | `/admin/users/managed-access` | List users whose access mode was explicitly managed by admin |
| `GET` | `/admin/users/search` | Search users for admin allow-list management |
| `PUT` | `/admin/users/{id}/access-mode` | Update a user's family allow-list access mode |
| `GET` | `/admin/users/{id}/allow-list` | Get effective admin allow-list view for a user |
| `POST` | `/admin/users/{id}/allowed/channels` | Add a user-specific allowed channel |
| `DELETE` | `/admin/users/{id}/allowed/channels/{channelUrl}` | Delete a user-specific allowed channel |
| `POST` | `/admin/users/{id}/allowed/playlists` | Add a user-specific allowed playlist |
| `DELETE` | `/admin/users/{id}/allowed/playlists/{playlistUrl}` | Delete a user-specific allowed playlist |
| `GET` | `/allowed/channels` | List channels allowed for the current user |
| `POST` | `/allowed/channels` | Add an allowed channel |
| `DELETE` | `/allowed/channels/{channelUrl}` | Delete an allowed channel by URL |
| `POST` | `/auth/device/approve` | Sign the device into the authenticated account |
| `POST` | `/auth/device/deny` | Refuse the device sign-in |
| `GET` | `/auth/device/lookup` | Show which device asks to sign in, and mark its code as scanned |
| `POST` | `/auth/device/start` | Start a QR code sign-in for a device without a keyboard |
| `POST` | `/auth/device/token` | Ask whether the sign-in was approved and receive the session once |
| `GET` | `/backup/typetype` | Export selected TypeType user data |
| `GET` | `/blocked/keywords` | List blocked title keywords |
| `POST` | `/blocked/keywords` | Block a title keyword |
| `DELETE` | `/blocked/keywords/{keyword}` | Delete a blocked title keyword |
| `GET` | `/favorites/status` | Check whether a video is in the current user's favorites |
| `GET` | `/focus` | Read the focus mode of the current profile |
| `PUT` | `/focus` | Turn the focus mode on, schedule its exit, or change it while off |
| `DELETE` | `/focus/study-channels` | Remove a channel from the profile's study group |
| `POST` | `/focus/study-channels` | Subscribe to a channel if needed and add it to the profile's study group |
| `GET` | `/notifications` | List new videos from the current profile's subscriptions |
| `GET` | `/notifications/channel-preferences` | List notification preferences for followed channels |
| `PUT` | `/notifications/channel-preferences` | Enable or disable notifications for a followed channel |
| `PUT` | `/notifications/channel-preferences/bulk` | Enable or disable notifications for many followed channels at once |
| `POST` | `/notifications/push/deliveries/acknowledgement` | Report whether Android displayed a push notification |
| `GET` | `/notifications/push/devices` | List registered UnifiedPush devices |
| `POST` | `/notifications/push/devices` | Register or replace a UnifiedPush device subscription |
| `DELETE` | `/notifications/push/devices/{deviceId}` | Unregister a UnifiedPush device |
| `POST` | `/notifications/read-all` | Mark all current-profile notifications as read |
| `GET` | `/notifications/unread-count` | Read the current profile's unread notification count |
| `POST` | `/notifications/{notificationId}/read` | Mark one current-profile notification as read |
| `GET` | `/presence/keys` | List presence access keys |
| `POST` | `/presence/keys` | Create a presence-only access key |
| `DELETE` | `/presence/keys/{id}` | Revoke a presence access key |
| `GET` | `/presence/now-playing` | Read the user's current playback presence |
| `GET` | `/profiles` | List the profiles available to the authenticated account |
| `POST` | `/profiles` | Create an isolated account profile |
| `DELETE` | `/profiles/{profileId}` | Delete an account profile and its private data |
| `PUT` | `/profiles/{profileId}` | Rename an account profile |
| `POST` | `/profiles/{profileId}/default` | Set the default profile used after sign-in |
| `POST` | `/profiles/{profileId}/switch` | Switch the authenticated session to another profile |
| `POST` | `/progress/batch` | Read playback progress for multiple videos |
| `PUT` | `/progress/batch` | Save playback progress for multiple videos |
| `GET` | `/recommendations/algorithms` | Algorithms the instance offers |
| `GET` | `/recommendations/data` | The person's data by family, and what the algorithm may read of it |
| `GET` | `/recommendations/feedback` | The opinions the person gave |
| `POST` | `/recommendations/feedback` | Give an opinion on a page or say a video is not for you |
| `DELETE` | `/recommendations/feedback/{id}` | Take an opinion back |
| `GET` | `/recommendations/home` | Home page |
| `GET` | `/recommendations/last-home` | How the person's last home page was built |
| `GET` | `/recommendations/profile` | What the chosen algorithm concluded about the person |
| `GET` | `/recommendations/settings` | The person's recommender settings |
| `PUT` | `/recommendations/settings` | Replace the person's recommender settings |
| `POST` | `/restore/typetype` | Restore categories from a TypeType backup |
| `GET` | `/saved-playlists` | List public playlists saved by the current user |
| `POST` | `/saved-playlists` | Save a public YouTube playlist to the current user's library |
| `DELETE` | `/saved-playlists/{id}` | Remove a saved public playlist from the current user's library |
| `GET` | `/settings` | Get current user settings |
| `PUT` | `/settings` | Replace current user settings |
| `DELETE` | `/subscriptions` | Unsubscribe from a channel |
| `GET` | `/subscriptions` | List the current user's subscriptions |
| `POST` | `/subscriptions` | Subscribe to a channel |
| `GET` | `/subscriptions/feed` | Read a stable page from the current user's subscription feed snapshot |
| `GET` | `/subscriptions/group-memberships` | List subscriptions with their group memberships |
| `POST` | `/subscriptions/group-memberships/lookup` | Refresh memberships for explicitly selected subscriptions |
| `GET` | `/subscriptions/group-memberships/page` | Read a bounded page of subscriptions with group memberships |
| `GET` | `/subscriptions/groups` | List the current user's subscription groups |
| `POST` | `/subscriptions/groups` | Create a subscription group |
| `DELETE` | `/subscriptions/groups/{groupId}` | Delete a subscription group |
| `PUT` | `/subscriptions/groups/{groupId}` | Rename a subscription group |
| `DELETE` | `/subscriptions/groups/{groupId}/channels` | Remove subscribed channels from a group |
| `PUT` | `/subscriptions/groups/{groupId}/channels` | Add subscribed channels to a group |

## Routen außerhalb des Vertrags {#outside}

Diese Routen funktionieren, und die offiziellen Apps nutzen sie; ihre Schemas stehen im Code (`internal/api`), bis
der Vertrag sie abdeckt.

| Bereich | Routen |
| --- | --- |
| `/account` | `DELETE /account` |
| `/admin` | `GET /admin/bug-reports`, `GET /admin/bug-reports/{id}`, `POST /admin/bug-reports/{id}/github-issue`, `PUT /admin/bug-reports/{id}/status`, `GET /admin/plugins`, `GET /admin/plugins/catalog`, `POST /admin/plugins/install`, `GET /admin/plugins/sources`, `PUT /admin/plugins/sources`, `GET /admin/plugins/system`, `PUT /admin/plugins/system`, `POST /admin/plugins/upload`, `DELETE /admin/plugins/{id}`, `POST /admin/plugins/{id}/disable`, `POST /admin/plugins/{id}/enable`, `POST /admin/plugins/{id}/rollback`, `PUT /admin/plugins/{id}/settings`, `POST /admin/plugins/{id}/update`, `GET /admin/sessions`, `DELETE /admin/users/{id}`, `PUT /admin/users/{id}/identity`, `POST /admin/users/{id}/reset-token`, `PUT /admin/users/{id}/role`, `DELETE /admin/users/{id}/suspend`, `POST /admin/users/{id}/suspend` |
| `/auth` | `POST /auth/guest`, `POST /auth/login`, `POST /auth/logout`, `GET /auth/me`, `POST /auth/oidc/callback`, `GET /auth/oidc/start`, `GET /auth/oidc/status`, `POST /auth/refresh`, `POST /auth/register`, `GET /auth/register/status`, `POST /auth/reset-password` |
| `/avatar` | `GET /avatar/custom/{userId}/{version}`, `GET /avatar/openmoji/{code}.svg` |
| `/bilibili-session` | `DELETE /bilibili-session`, `GET /bilibili-session/health`, `POST /bilibili-session/qr`, `POST /bilibili-session/qr/poll`, `GET /bilibili-session/status` |
| `/blocked` | `DELETE /blocked/`, `GET /blocked/`, `POST /blocked/` |
| `/bug-reports` | `POST /bug-reports` |
| `/bullet-comments` | `GET /bullet-comments` |
| `/comments` | `GET /comments/search` |
| `/dearrow` | `GET /dearrow`, `GET /dearrow/thumbnail` |
| `/favorites` | `GET /favorites`, `DELETE /favorites/{videoUrl...}`, `GET /favorites/{videoUrl...}`, `POST /favorites/{videoUrl...}` |
| `/history` | `DELETE /history`, `GET /history`, `POST /history`, `DELETE /history/{id}` |
| `/imports` | `POST /imports/youtube-takeout`, `GET /imports/youtube-takeout/{jobId}`, `POST /imports/youtube-takeout/{jobId}/commit`, `GET /imports/youtube-takeout/{jobId}/preview`, `GET /imports/youtube-takeout/{jobId}/report` |
| `/internal` | `GET /internal/health/deep`, `GET /internal/metrics`, `POST /internal/provider/youtube/reset` |
| `/metrics` | `POST /metrics/startup` |
| `/notifications` | `GET /notifications/twitch-live`, `PUT /notifications/twitch-live`, `PUT /notifications/twitch-live/channels/{login}` |
| `/playlists` | `GET /playlists`, `POST /playlists`, `DELETE /playlists/{id}`, `GET /playlists/{id}`, `PUT /playlists/{id}`, `PUT /playlists/{id}/reorder`, `POST /playlists/{id}/videos`, `DELETE /playlists/{id}/videos/{videoUrl...}` |
| `/plugins` | `GET /plugins/account`, `DELETE /plugins/account/{id}`, `PUT /plugins/account/{id}`, `GET /plugins/icons/{serviceId}`, `GET /plugins/media/{token}/{rest...}`, `HEAD /plugins/media/{token}/{rest...}` |
| `/profile` | `PUT /profile`, `GET /profile/account`, `PUT /profile/account`, `DELETE /profile/avatar`, `PUT /profile/avatar/custom`, `PUT /profile/avatar/emoji`, `GET /profile/public/{publicUsername}`, `DELETE /profile/seekbar-icon`, `PUT /profile/seekbar-icon` |
| `/progress` | `GET /progress`, `PUT /progress`, `GET /progress/{videoUrl...}`, `PUT /progress/{videoUrl...}` |
| `/proxy` | `GET /proxy/image`, `GET /proxy/nicovideo` |
| `/recommendations` | `GET /recommendations/shorts` |
| `/remote` | `GET /remote/devices`, `POST /remote/devices/{deviceId}/commands`, `GET /remote/devices/{deviceId}/events`, `GET /remote/tv/commands`, `POST /remote/tv/state` |
| `/restore` | `POST /restore/pipepipe` |
| `/rss` | `GET /rss/feeds/{file}` |
| `/sabr` | `GET /sabr/manifest/{videoId}`, `GET /sabr/playback/{sessionId}/manifest`, `POST /sabr/playback/{sessionId}/seek`, `GET /sabr/playback/{sessionId}/state`, `GET /sabr/playback/{sessionId}/{itag}/init`, `GET /sabr/playback/{sessionId}/{itag}/segment/{seq}`, `GET /sabr/session/{videoId}`, `GET /sabr/session/{videoId}/state`, `POST /sabr/session/{videoId}/state`, `GET /sabr/{videoId}/{itag}/init`, `GET /sabr/{videoId}/{itag}/segment/{seq}` |
| `/search-history` | `DELETE /search-history`, `GET /search-history`, `POST /search-history`, `DELETE /search-history/{id}` |
| `/seekbar-icon` | `GET /seekbar-icon/{userId}/{version}` |
| `/services` | `GET /services` |
| `/sessions` | `POST /sessions/activity`, `POST /sessions/playback/progress`, `POST /sessions/playback/start`, `POST /sessions/playback/stop` |
| `/streams` | `GET /streams/audio-only/hls`, `HEAD /streams/audio-only/source`, `GET /streams/hls-manifest`, `GET /streams/manifest`, `GET /streams/native-manifest`, `GET /streams/plugin` |
| `/subscriptions` | `GET /subscriptions/shorts`, `DELETE /subscriptions/{channelUrl...}` |
| `/suggestions` | `GET /suggestions` |
| `/trending` | `GET /trending` |
| `/twitch` | `GET /twitch/me/` |
| `/version` | `GET /version`, `GET /version/recommender` |
| `/watch-later` | `GET /watch-later`, `POST /watch-later`, `DELETE /watch-later/{videoUrl...}` |
| `/youtube-session` | `DELETE /youtube-session`, `POST /youtube-session/complete`, `POST /youtube-session/device/cancel`, `POST /youtube-session/device/start`, `GET /youtube-session/device/status`, `POST /youtube-session/import`, `POST /youtube-session/pairing`, `GET /youtube-session/status` |
