# Live et Token

Deux services se trouvent derrière le serveur. Les clients ne les appellent jamais.

## Token {#token}

[TypeType-Token](https://github.com/TypeType-Video/TypeType-Token) est un service Bun qui fait le travail YouTube
qu'un navigateur ferait :

- récupère les données visiteur et les défis BotGuard, et génère les jetons PO ;
- décode localement les signatures du lecteur et les paramètres de bridage, sans service tiers ;
- renvoie les métadonnées des sessions SABR WEB et MWEB dont le serveur a besoin ;
- résout les pistes de sous-titres et fait tourner les sessions de connexion YouTube jetables.

Le serveur le joint à `SUBTITLE_SERVICE_URL` (par défaut `http://typetype-token:8081`). Ses routes, comme
`/potoken?videoId=` et `/youtube/sabr/session?videoId=`, sont internes : ne le mettez jamais derrière un proxy public.

```sh
bun install --frozen-lockfile
bun run start
bun run lint
bun test
```

## Live {#live}

[TypeType-Live](https://github.com/TypeType-Video/TypeType-Live) est un service Go pour Twitch :

- lit les streams comme le font les applications de Twitch, et réécrit chaque playlist HLS pour que les segments passent
  par des liens signés de l'instance ; le navigateur du spectateur ne contacte jamais Twitch ;
- saute les publicités en basculant sur un flux de secours sans publicité quand Twitch en propose un, ou coupe les
  segments publicitaires ;
- garde une seule connexion anonyme au chat par chaîne et la partage avec chaque spectateur ; écrire demande un compte
  lié, lié avec un code sur twitch.tv/activate.

<div class="tt-diagram" tabindex="0">
<!--@include: @/diagrams/fr/10-twitch-live.svg-->
</div>

Il partage un secret avec le serveur (`LIVE_SECRET`) et n'est jamais publié sur un port. Son `check.sh` lance les tests
et les linters. [Twitch](/fr/self-hosting/twitch) explique comment l'activer.
