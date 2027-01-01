# Plugins

Plugins fügen Ihrer Instanz Dienste wie PeerTube hinzu, ohne TypeType zu verändern. Sobald ein Plugin läuft, erscheint
sein Dienst in der Quellenauswahl von Web-, TV-, Android- und Kodi-App, für alle Nutzer. Plugins brauchen den
[Go-Server](/de/self-hosting/go-server).

Alles befindet sich in der Admin-Konsole unter **Plugins**.

## Plugins einschalten {#turn-on}

Auf einer neuen Instanz sind Plugins aus, ebenso auf einer Instanz, die von einer Version ohne Plugins aktualisiert
wurde. Solange sie aus sind, läuft kein Plugin, der Server lädt keinen Katalog, und die Dienste der Plugins
verschwinden aus allen Apps. Schalten Sie **Plugins auf diesem Server** ein, um sie zu nutzen. Das Einschalten
installiert von selbst nichts.

Das Ausschalten stoppt alle Plugins auf einmal und lässt sie mit ihren Einstellungen installiert. Tun Sie das, sobald
Sie einem Plugin oder einer Quelle nicht mehr vertrauen: Nichts läuft wieder, bis Sie Plugins erneut einschalten, und
Sie können ein Plugin auch im ausgeschalteten Zustand entfernen.

## Quellen {#sources}

Eine Quelle ist ein Index von Plugins. Auf einer neuen Instanz sind zwei eingerichtet:

| Quelle | Standard | Inhalt |
| --- | --- | --- |
| Offiziell | an | Von TypeType gepflegte Plugins |
| Community | aus | Von anderen Personen geschriebene Plugins |

Solange Plugins an sind, listet der Katalog die Plugins der eingeschalteten Quellen. Um andere Indizes zu verwenden,
setzen Sie `PLUGINS_OFFICIAL_INDEX_URL` oder `PLUGINS_COMMUNITY_INDEX_URL` auf dem Server.

## Community-Plugins einschalten {#community}

Wer die Community-Quelle einschaltet, muss diese Warnung bestätigen:

> Community-Plugins werden von anderen Personen geschrieben. Jeder Build ist an seinen öffentlichen Code gebunden und
> jedes Plugin erreicht nur die Seiten, die du freigibst, aber TypeType prüft nicht, was sie tun.

Was das in der Praxis bedeutet:

- Jeder gelistete Build stammt aus einem öffentlichen Repository unter einer freien Lizenz, und eine Build-Attestierung
  belegt, aus welchem Commit er gebaut wurde. Diesen Code können Sie über den Link **Quellcode** lesen.
- Ein Plugin läuft in einer Sandbox und kann nur die Hosts erreichen, die Sie freigeben, nie Ihr lokales Netzwerk, außer
  einer Adresse, die Sie in seinen Einstellungen eintragen und freigeben. Es sieht nie Konten, Verlauf oder Tokens Ihrer
  Nutzer, außer dem, was ein Nutzer einem an Konten gebundenen Plugin zu geben bereit ist (siehe
  [An Konten gebundene Plugins](#accounts)).
- Niemand prüft, was es mit den Seiten macht, die es erreicht, oder ob diese Seiten das erlauben. Installieren Sie nur,
  was Sie auf Ihrer Instanz mit gutem Gewissen laufen lassen würden.

## Installieren {#install}

Wählen Sie ein Plugin im Katalog und dann **Installieren**. Bevor es läuft, geben Sie die Seiten frei, die es erreicht:

- **Daten, die es liest**: die Hosts, die es für Suche, Videos und Seiten aufruft.
- **Videos und Bilder, die es streamt**: die Hosts, von denen seine Medien kommen. Die Geräte Ihrer Nutzer kontaktieren
  sie nie; die Instanz leitet die Medien weiter.
- **Links, die es öffnet**: Links zu diesen Hosts, in die Suche eingefügt, öffnen sich in diesem Plugin.

Danach führt das Plugin seine eigenen Tests gegen die echte Seite aus. Scheitern sie, wird es nicht eingeschaltet und
der Fehler sagt warum. Zwei Plugins können nicht die Links desselben Hosts besitzen: Das zweite wird abgelehnt, und die
Meldung nennt das erste.

## Einstellungen {#settings}

Manche Plugins haben Einstellungen, etwa die zu verwendenden PeerTube-Instanzen. Öffnen Sie **Einstellungen** beim
installierten Plugin. Wenn eine Änderung Hosts hinzufügt, geben Sie diese vor dem Speichern erneut frei.

## An Konten gebundene Plugins {#accounts}

Manche Plugins handeln für jede Person, die sie einschaltet, etwa um anderswo zu zeigen, was sie ansieht. Wenn Sie ein
solches Plugin installieren, zeigt die Freigabe eine Zeile pro verlangter Berechtigung, jede mit eigenem Schalter, und
die Hosts, zu denen es Verbindungen offen hält:

| Berechtigung | Was sie dem Plugin gibt |
| --- | --- |
| Was Nutzer abspielen | Titel, Kanal und Position, in Echtzeit |
| Wiedergabeverlauf | Was sie früher angesehen haben. Bei einem Nutzer ohne Verlauf liest es nichts |
| Der Ton dessen, was Nutzer abspielen | Der Ton von YouTube-Videos, einige Sekunden im Voraus, den es stellenweise stummschalten kann. TypeType speichert ihn nie und schickt ihn nur an eine Adresse, die Sie freigeben |
| Adressen in deinem Netzwerk | Ein Dienst, den Sie betreiben, etwa `http://192.168.1.20:8000`, vollständig ausgeschrieben |

Lehnen Sie eine ab, arbeitet das Plugin ohne sie. Um es sich später anders zu überlegen, öffnen Sie **Berechtigungen**
beim installierten Plugin: Ein ausgeschalteter Schalter wirkt sofort. Dort steht auch, wie viele Nutzer das Plugin
eingeschaltet haben und wie oft es jede Berechtigung genutzt hat, nie wer oder was.

Eine Adresse in Ihrem Netzwerk kommt aus einer Einstellung, die Sie ausfüllen. Der Server selbst, die Dienste, auf denen
TypeType läuft, und öffentliche Adressen werden abgelehnt, auch wenn Sie sie freigeben.

<div class="tt-diagram" tabindex="0">
<!--@include: @/diagrams/de/06-account-plugins.svg-->
</div>

Die Installation schaltet es für niemanden ein. Jeder Nutzer schaltet es unter **Einstellungen > Plugins** ein, nach
einem Hinweis, der nennt, was es bekommt und welche Seiten es erreichen kann. Ab dann bekommt es, was dieser Nutzer
erlaubt hat, auf jedem Gerät. Verlangt ein Update mehr, werden zuerst Sie gefragt, dann jeder Nutzer; bis er zustimmt,
erfährt das Plugin nichts Neues über ihn. Ausschalten, Entfernen des Plugins oder Löschen des Kontos löscht alles, was
der Nutzer ihm gegeben hat.

Geheime Felder, etwa ein Token, werden mit `PLUGIN_SECRET_ENCRYPTION_KEY` verschlüsselt gespeichert. Die Stack-Skripte
erstellen diesen Schlüssel beim Einrichten der Instanz. Wenn Sie den Server anders betreiben, setzen Sie ihn auf
mindestens 32 zufällige Zeichen oder verweisen Sie mit `PLUGIN_SECRET_ENCRYPTION_KEY_FILE` auf eine Datei, die ihn
enthält. Ohne ihn können Nutzer Plugins einschalten, aber keine Geheimnisse speichern. Bewahren Sie den Schlüssel auf:
Ändert er sich, lassen sich die gespeicherten Geheimnisse nicht mehr lesen und die Nutzer müssen sie neu eingeben.

## Updates und Zurückrollen {#updates}

Wenn eine Quelle eine neuere Version listet, zeigt das Plugin **Auf … aktualisieren**. Updates installieren sich nie von
selbst, und ein Update, das neue Hosts oder Berechtigungen braucht, fragt Sie vorher.

Die vorherige Version wird aufbewahrt. **Zurück zu** setzt sie wieder in Betrieb. Der Server tut das auch von selbst,
wenn in den 30 Minuten nach einem Update mindestens die Hälfte von 10 oder mehr Aufrufen durch eigenes Verschulden des
Plugins scheitert.

## Zustand und Quarantäne {#health}

Jedes Plugin zeigt seine Aufrufe, Fehler, Antwortzeit und seinen letzten Fehler mit einer Anfrage-ID, die Sie im
Serverprotokoll finden.

| Zustand | Bedeutung |
| --- | --- |
| Läuft | Normal |
| Nach Fehlern pausiert | Fünf Fehler in Folge durch eigenes Verschulden; es wird nach einer Minute erneut versucht, dann nach längeren Pausen bis zu fünfzehn Minuten |
| In Quarantäne | Fünfmal innerhalb einer Stunde pausiert. Es bleibt aus, bis Sie es wieder einschalten |
| Deaktiviert | Sie haben es ausgeschaltet |

Ein fehlendes Video oder eine ausgefallene Seite zählt nicht gegen ein Plugin, nur seine eigenen Abstürze,
Zeitüberschreitungen und ungültigen Antworten. Nutzer sehen eine Meldung, die das Plugin oder seine Seite nennt, nie
TypeType.

## Entfernen {#remove}

**Entfernen** löscht das Plugin. Sein Dienst verschwindet aus allen Apps. Eine spätere Neuinstallation gibt ihm dieselbe
Dienstnummer, sodass gespeicherter Verlauf und Links weiter funktionieren.

## Netzwerk {#network}

Plugins erreichen die Seiten von der Adresse des Servers aus. Um sie über einen Proxy oder ein VPN zu schicken, setzen
Sie `PLUGINS_OUTBOUND_PROXY_URL`. `PLUGINS_CACHE_DIR` behält kompilierte Plugins zwischen Neustarts, damit der Server
schneller startet; standardmäßig liegt es im temporären Verzeichnis des Systems.

Wie Sie ein eigenes Plugin schreiben, steht unter [Plugins für Entwickler](/de/developers/plugins/).
