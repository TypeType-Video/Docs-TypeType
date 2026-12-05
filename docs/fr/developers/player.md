# Lecteur

[TypeType-Player](https://github.com/TypeType-Video/TypeType-Player) est `@typetype/mse`, le moteur qu'utilise
l'application web pour lire YouTube à travers les sessions SABR du serveur. Il n'a ni interface ni dépendance
d'exécution.

## Ce qu'il fait {#role}

- Charge le manifeste SABR et les segments d'initialisation des formats choisis.
- Place les segments dans Media Source Extensions, avec des tampons avant et arrière bornés.
- Gère le démarrage, les sauts, les changements de qualité, le mode audio seul et la reprise après une session expirée.
- Signale son état par des événements et `snapshot()`.

## L'utiliser {#usage}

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

Appelez `destroy()` quand le lecteur ne sert plus.

## Développer {#develop}

```sh
bun install --frozen-lockfile
bun run check
bun run test:coverage
bun run build
```

## Publication {#publication}

Le paquet est publié sur npm et JSR par `release.yml`, à partir d'un tag `npm-v<version>`, et seulement si le commit
tagué est sur `main`. Le dépôt n'a que `dev` et `main` : chaque publication est définitive. Une version du web épingle la
version exacte avec laquelle elle a été testée.
