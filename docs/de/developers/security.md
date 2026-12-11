# Sicherheit und Datenschutz

Was jede Komponente speichert und was sie nach außen sendet. Eine Änderung, die eine neue Art gespeicherter Daten oder
eine neue ausgehende Anfrage hinzufügt, sollte diese Seite aktualisieren. [Sicherheitsgrenzen](/de/self-hosting/security)
behandelt dasselbe für Admins: welche Ports offen sein dürfen und welche Geheimnisse zu schützen sind.

## Server {#server}

Der Server ist die einzige Komponente mit personenbezogenen Daten. Er hält sie in PostgreSQL:

| Daten | Hinweise |
| --- | --- |
| Konten | Name, E-Mail falls angegeben, Argon2id-Hash des Passworts, Avatar, Einstellungen |
| Anmeldesitzungen | Der SHA-256 jedes Refresh-Tokens, nie das Token selbst; Access-Tokens werden mit `JWT_SECRET` signiert |
| Bibliothek | Abos und Gruppen, Verlauf, Fortschritt, Playlists, Favoriten, Später ansehen, Suchverlauf |
| Filter | Gesperrte Kanäle, Videos und Schlüsselwörter, Freigabelisten, Familien- und Fokus-Einstellungen |
| Benachrichtigungen | Gelesen-Status, Push-Geräte (Endpunkt und Schlüssel), was schon gesendet wurde |
| Empfehlungen | Rückmeldungen und Einstellungen, wenn die Person sie nutzt |
| Verbundene Dienste | YouTube-, Bilibili- und Twitch-Sitzungen, mit AES-GCM verschlüsselt |
| Plugins | Installierte Plugins und bei kontogebundenen Plugins die Einstellungen und Geheimnisse jeder Person, mit `PLUGIN_SECRET_ENCRYPTION_KEY` verschlüsselt |
| Fehlerberichte | Was die Person geschrieben hat, und der Kontext, den die App angehängt hat |

Manche Zustände erreichen die Datenbank nie: SABR-Sitzungen und Caches liegen in Dragonfly und laufen ab, und die
Wiedergabesitzungen hinter der Präsenz (`/sessions/playback/*`) bleiben im Speicher.

Der Server schreibt kein Zugriffsprotokoll. Ein Fehler protokolliert seine Anfrage-Kennung und den Pfad, nicht die
Person oder ihre Adresse.

### Was er sendet {#server-outgoing}

- An YouTube, Bilibili und NicoNico: die Anfragen, die nötig sind, um abzurufen und abzuspielen, was eine Person
  angefragt hat, von der Adresse des Servers, nie der des Zuschauers. Medien laufen über die Routen `/media/` und SABR
  des Servers.
- An Token, Live, Downloader und Recommender: was jeder für eine Aufgabe braucht, im internen Netz. Der Recommender
  bekommt den Verlauf, den er für eine Startseite braucht, und behält ihn einige Minuten.
- An Push-Dienste: eine verschlüsselte Benachrichtigung (RFC 8291) für jedes Gerät, das eine Person registriert hat.
- Von Plugins: nur die Anfragen, die das Manifest eines Plugins deklariert, an vom Admin freigegebene Hosts, nie an
  private Adressen. Ein kontogebundenes Plugin erfährt, was eine Person abspielt, erst wenn sie es einschaltet, und
  seine Daten werden gelöscht, wenn sie es ausschaltet. Siehe
  [Kontogebundene Plugins](/de/developers/plugins/account-plugins).

## Token, Live und Downloader {#services}

- **Token** erzeugt PO-Tokens, dekodiert den YouTube-Player und bereitet SABR-Sitzungen vor. Es bekommt vom Server
  Video-Kennungen, nicht wer sie angefragt hat.
- **Live** spricht für den Server mit Twitch. Das Twitch-Konto, das eine Person verbindet, speichert der Server
  verschlüsselt und reicht sein Token nur mit den Anfragen für dieses Konto an Live weiter.
- **Downloader** behält seine Jobs und die fertigen Dateien, bis sie gelöscht werden oder seine Bereinigung sie
  entfernt. Er lädt nur die Streams, die der Server ihm gibt.

## Clients {#clients}

Die Web-App, die Android-, TV-, iOS- und tvOS-Apps und das Kodi-Add-on sprechen nur mit dem Server. Sie speichern die
Serveradresse, die Anmelde-Tokens, die lokalen Einstellungen der Person und Caches dessen, was sie angezeigt haben.
Keine davon enthält Analyse oder einen Absturzmelder. Ein Fehlerbericht geht nur raus, wenn die Person ihn sendet, und
landet auf ihrer eigenen Instanz.

## Regeln für Code {#rules}

- Nie Tokens, Cookies, Passwörter, Geheimnisse, E-Mail- oder IP-Adressen protokollieren.
- Ein Geheimnis wird aus `NAME` oder einer Datei unter `NAME_FILE` gelesen, nie aus einem Kommandozeilenparameter.
- Eine neue ausgehende Anfrage läuft über den Server, von seiner Adresse. Clients rufen nie eine fremde Seite auf.
- Ein neues gespeichertes Feld wird mit dem Konto gelöscht und erscheint im Kontoexport, wenn es der Person gehört.
