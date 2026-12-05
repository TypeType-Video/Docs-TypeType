# Player

[TypeType-Player](https://github.com/TypeType-Video/TypeType-Player) ist `@typetype/mse`, die Engine, mit der die
Web-App YouTube über die SABR-Sitzungen des Servers abspielt. Sie hat keine Oberfläche und keine
Laufzeitabhängigkeiten.

## Was sie tut {#role}

- Lädt das SABR-Manifest und die Initialisierungssegmente der gewählten Formate.
- Plant Segmente in Media Source Extensions ein, mit begrenzten Vorwärts- und Rückwärtspuffern.
- Übernimmt Start, Spulen, Qualitätswechsel, reinen Audiomodus und die Erholung nach abgelaufenen Sitzungen.
- Meldet ihren Zustand über Ereignisse und `snapshot()`.

## Verwenden {#usage}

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

Rufen Sie `destroy()` auf, wenn der Player nicht mehr gebraucht wird.

## Entwickeln {#develop}

```sh
bun install --frozen-lockfile
bun run check
bun run test:coverage
bun run build
```

## Veröffentlichung {#publication}

Das Paket wird von `release.yml` auf npm und JSR veröffentlicht, ausgehend von einem Tag `npm-v<version>`, und nur,
wenn der getaggte Commit auf `main` liegt. Das Repository hat nur `dev` und `main`: Jede Veröffentlichung ist endgültig.
Ein Web-Release legt die exakte Version fest, mit der es getestet wurde.
