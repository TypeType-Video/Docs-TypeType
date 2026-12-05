# Player

[TypeType-Player](https://github.com/TypeType-Video/TypeType-Player) is `@typetype/mse`, the engine the web app uses
to play YouTube through the server's SABR sessions. It has no interface and no runtime dependencies.

## What it does {#role}

- Loads the SABR manifest and the initialization segments of the chosen formats.
- Schedules segments into Media Source Extensions, with bounded forward and back buffers.
- Handles startup, seeking, quality changes, audio-only mode and recovery from expired sessions.
- Reports its state through events and `snapshot()`.

## Use it {#usage}

```sh
npm install @typetype/mse
```

```ts
import { TypeTypeMsePlayer } from "@typetype/mse";

const engine = new TypeTypeMsePlayer(videoElement, {
  endpoint: "/api",
  videoId: "VIDEO_ID",
  videoItag: 137,
  audioItag: 140,
  audioTrackId: null,
  startTimeMs: 0,
  headers: { Authorization: `Bearer ${token}` },
});

engine.on("state", (event) => console.log(event.state));
await engine.load();
await engine.play();
```

Call `destroy()` when the player is no longer used.

## Develop {#develop}

```sh
bun install --frozen-lockfile
bun run check
bun run test:coverage
bun run build
```

## Publication {#publication}

The package is published to npm and JSR by `release.yml`, from an `npm-v<version>` tag, and only when the tagged
commit is on `main`. The repository has only `dev` and `main`: every publication is final. A web release pins the
exact version it was tested with.
