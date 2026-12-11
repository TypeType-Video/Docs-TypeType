# Live und Token

Zwei Dienste stehen hinter dem Server. Clients rufen sie nie auf.

## Token {#token}

[TypeType-Token](https://github.com/TypeType-Video/TypeType-Token) ist ein Bun-Dienst, der die YouTube-Arbeit
erledigt, die ein Browser machen würde:

- holt Besucherdaten und BotGuard-Challenges und erzeugt PO-Tokens;
- entschlüsselt Player-Signaturen und Drosselungsparameter lokal, ohne Drittdienst;
- liefert die Metadaten der WEB- und MWEB-SABR-Sitzungen, die der Server braucht;
- löst Untertitelspuren auf und betreibt die wegwerfbaren YouTube-Anmeldesitzungen.

Der Server erreicht ihn unter `SUBTITLE_SERVICE_URL` (standardmäßig `http://typetype-token:8081`). Seine Routen, etwa
`/potoken?videoId=` und `/youtube/sabr/session?videoId=`, sind intern: Stellen Sie ihn nie hinter einen öffentlichen
Proxy.

```sh
bun install --frozen-lockfile
bun run start
bun run lint
bun test
```

## Live {#live}

[TypeType-Live](https://github.com/TypeType-Video/TypeType-Live) ist ein Go-Dienst für Twitch:

- liest Streams so, wie es die eigenen Apps von Twitch tun, und schreibt jede HLS-Playlist um, sodass die Segmente über
  signierte Links der Instanz laufen; der Browser des Zuschauers kontaktiert Twitch nie;
- überspringt Werbung, indem er auf einen werbefreien Ersatzstream wechselt, wenn Twitch einen anbietet, oder die
  Werbesegmente herausschneidet;
- hält pro Kanal eine einzige anonyme Chat-Verbindung und teilt sie mit allen Zuschauern; Schreiben braucht ein
  verknüpftes Konto, verknüpft mit einem Code auf twitch.tv/activate.

<div class="tt-diagram" tabindex="0">
<!--@include: @/diagrams/de/10-twitch-live.svg-->
</div>

Er teilt ein Geheimnis mit dem Server (`LIVE_SECRET`) und wird nie auf einem Port veröffentlicht. Sein `check.sh` führt
die Tests und Linter aus. [Twitch](/de/self-hosting/twitch) erklärt, wie man ihn einschaltet.
