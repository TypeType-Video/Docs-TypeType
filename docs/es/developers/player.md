# Reproductor

[TypeType-Player](https://github.com/TypeType-Video/TypeType-Player) es `@typetype/mse`, el motor con el que la
aplicación web reproduce YouTube a través de las sesiones SABR del servidor. No tiene interfaz ni dependencias en
tiempo de ejecución.

## Qué hace {#role}

- Carga el manifiesto SABR y los segmentos de inicialización de los formatos elegidos.
- Coloca los segmentos en Media Source Extensions, con búferes hacia delante y hacia atrás acotados.
- Gestiona el arranque, los saltos, los cambios de calidad, el modo solo audio y la recuperación de sesiones caducadas.
- Informa de su estado mediante eventos y `snapshot()`.

## Usarlo {#usage}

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

Llame a `destroy()` cuando ya no use el reproductor.

## Desarrollar {#develop}

```sh
bun install --frozen-lockfile
bun run check
bun run test:coverage
bun run build
```

## Publicación {#publication}

`release.yml` publica el paquete en npm y JSR a partir de una etiqueta `npm-v<version>`, y solo si el commit etiquetado
está en `main`. El repositorio solo tiene `dev` y `main`: cada publicación es definitiva. Una versión de la web fija la
versión exacta con la que se probó.
