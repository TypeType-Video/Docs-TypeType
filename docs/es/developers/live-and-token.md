# Live y Token

Hay dos servicios detrás del servidor. Los clientes nunca los llaman.

## Token {#token}

[TypeType-Token](https://github.com/TypeType-Video/TypeType-Token) es un servicio de Bun que hace el trabajo de YouTube
que haría un navegador:

- obtiene los datos de visitante y los desafíos de BotGuard, y genera los tokens PO;
- descifra localmente las firmas del reproductor y los parámetros de limitación, sin servicio de terceros;
- devuelve los metadatos de las sesiones SABR WEB y MWEB que necesita el servidor;
- resuelve las pistas de subtítulos y mantiene las sesiones desechables de inicio de sesión en YouTube.

El servidor lo alcanza en `SUBTITLE_SERVICE_URL` (por defecto `http://typetype-token:8081`). Sus rutas, como
`/potoken?videoId=` y `/youtube/sabr/session?videoId=`, son internas: no lo ponga nunca detrás de un proxy público.

```sh
bun install --frozen-lockfile
bun run start
bun run lint
bun test
```

## Live {#live}

[TypeType-Live](https://github.com/TypeType-Video/TypeType-Live) es un servicio de Go para Twitch:

- lee los directos como lo hacen las propias apps de Twitch, y reescribe cada lista HLS para que los segmentos pasen por
  enlaces firmados de la instancia; el navegador del espectador nunca contacta con Twitch;
- se salta los anuncios cambiando a un flujo de respaldo sin anuncios cuando Twitch lo ofrece, o recorta los segmentos
  publicitarios;
- mantiene una sola conexión anónima al chat por canal y la comparte con todos los espectadores; escribir requiere una
  cuenta vinculada, vinculada con un código en twitch.tv/activate.

<div class="tt-diagram" tabindex="0">
<!--@include: @/diagrams/es/10-twitch-live.svg-->
</div>

Comparte un secreto con el servidor (`LIVE_SECRET`) y nunca se publica en un puerto. Su `check.sh` ejecuta las pruebas
y los linters. [Twitch](/es/self-hosting/twitch) explica cómo activarlo.
