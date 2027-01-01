# Errors

When a plugin fails, three people need different things. The **viewer** needs to know it is not TypeType's fault
and whether to try again. The **admin** needs the detail. The **author** needs to know which code to report.

## What a plugin reports {#report}

A function returns either its result or an error with one of five codes, and a detail for the admin:

| Code | When |
| --- | --- |
| `not_found` | The video, channel or page does not exist on the site. |
| `blocked` | The site refused: login wall, region, rate limit. |
| `unavailable` | The site is down, slow, or answered something the plugin cannot read. |
| `bad_input` | The request makes no sense for this plugin, such as a link it does not own. |
| `unsupported` | The plugin does not offer this function. |

Any other code is treated as a plugin bug (`plugin_invalid_output`).

## What the apps receive {#api}

The server turns it into an API error with a stable `code`, the plugin that answered, and whether retrying helps:

```json
{
  "error": "upstream_unavailable",
  "code": "upstream_unavailable",
  "source": "upstream",
  "plugin": {"id": "video.typetype.peertube", "name": "PeerTube", "version": "1.0.0"},
  "retryable": true,
  "requestId": "..."
}
```

| API code | HTTP | From | Retryable | What the viewer reads |
| --- | --- | --- | --- | --- |
| `upstream_not_found` | 404 | `not_found` | no | This no longer exists on the site PeerTube reads from. |
| `upstream_blocked` | 502 | `blocked` | no | The site PeerTube reads from refused the request. |
| `upstream_unavailable` | 503 | `unavailable` | yes | The site PeerTube reads from is not answering right now. |
| `plugin_bad_input` | 400 | `bad_input` | no | PeerTube does not understand this link or request. |
| `plugin_unsupported` | 400 | `unsupported` | no | PeerTube does not offer this. |
| `plugin_timeout` | 504 | time limit reached | yes | PeerTube took too long to answer. Try again in a moment. |
| `plugin_error` | 502 | crash, memory limit | no | PeerTube failed on this request. The problem is in the plugin, not in TypeType. |
| `plugin_invalid_output` | 502 | output the server cannot read | no | The same as `plugin_error`. |
| `plugin_disabled` | 503 | paused or quarantined | yes | PeerTube is paused on this server after repeated failures. Try again later. |

The web, TV and Kodi apps show these messages with the plugin's name. A retryable error also carries
`Retry-After: 5`.

## What counts against the plugin {#breaker}

Only failures that are the plugin's own fault move its circuit breaker: `plugin_timeout`, `plugin_error` and
`plugin_invalid_output`. A missing video, a site that is down or a bad request do not. After five such failures in
a row the plugin is paused for a minute, a pause that doubles up to fifteen minutes; paused five times within an
hour, it is quarantined until an admin turns it back on.

## What the admin sees {#admin}

The admin console shows, for each plugin, its state, its calls, errors and response time, and the last error with its
code, source, detail and request id. The same request id is in the server log, so a report from a viewer can be
traced.

Admin actions have their own codes:

| Code | HTTP | Meaning |
| --- | --- | --- |
| `plugin_approval_required` | 409 | Send the same request again with `"approve"` set to the policy in the answer. List in its `denied` the permissions you refuse. |
| `plugin_host_taken` | 409 | Another active plugin already owns links of `host`. |
| `community_warning_not_acknowledged` | 400 | Turning on a community source needs the warning accepted. |
| `plugin_not_installed` | 404 | No plugin with this id. |
| `plugin_no_previous_version` | 409 | Nothing to roll back to. |
| `plugin_change_failed` | 422 | The plugin did not load, failed its manifest tests, or broke a rule; `error` says which. |
