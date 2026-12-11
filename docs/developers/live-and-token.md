# Live and Token

Two services sit behind the server. Clients never call them.

## Token {#token}

[TypeType-Token](https://github.com/TypeType-Video/TypeType-Token) is a Bun service that does the YouTube work a
browser would do:

- fetches visitor data and BotGuard challenges, and generates PO tokens;
- decodes player signatures and throttling parameters locally, without a third-party service;
- returns the WEB and MWEB SABR session metadata the server needs;
- resolves subtitle tracks, and runs the disposable YouTube sign-in sessions.

The server reaches it at `SUBTITLE_SERVICE_URL` (by default `http://typetype-token:8081`). Its routes, such as
`/potoken?videoId=` and `/youtube/sabr/session?videoId=`, are internal: never put it behind a public proxy.

```sh
bun install --frozen-lockfile
bun run start
bun run lint
bun test
```

## Live {#live}

[TypeType-Live](https://github.com/TypeType-Video/TypeType-Live) is a Go service for Twitch:

- reads streams the way Twitch's own apps do, and rewrites every HLS playlist so segments go through signed links
  on the instance; the viewer's browser never contacts Twitch;
- skips ads by switching to an ad-free backup stream when Twitch offers one, or cuts the ad segments;
- keeps one anonymous chat connection per channel and shares it with every viewer; sending needs a linked account,
  linked with a code on twitch.tv/activate.

<div class="tt-diagram" tabindex="0">
<!--@include: @/diagrams/en/10-twitch-live.svg-->
</div>

It shares a secret with the server (`LIVE_SECRET`) and is never published on a port. Its `check.sh` runs the tests
and linters. [Twitch](/self-hosting/twitch) explains how to turn it on.
