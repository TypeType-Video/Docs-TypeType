# Fehler

Wenn ein Plugin scheitert, brauchen drei Personen Unterschiedliches. Der **Zuschauer** muss wissen, dass TypeType nicht
schuld ist und ob sich ein neuer Versuch lohnt. Der **Admin** braucht das Detail. Der **Autor** muss wissen, welchen
Code er melden soll.

## Was ein Plugin meldet {#report}

Eine Funktion gibt entweder ihr Ergebnis zurück oder einen Fehler mit einem von fünf Codes und einem Detail für den
Admin:

| Code | Wann |
| --- | --- |
| `not_found` | Das Video, der Kanal oder die Seite existiert auf der Seite nicht. |
| `blocked` | Die Seite hat abgelehnt: Anmeldepflicht, Region, Ratenlimit. |
| `unavailable` | Die Seite ist ausgefallen, langsam oder hat etwas geantwortet, das das Plugin nicht lesen kann. |
| `bad_input` | Die Anfrage ergibt für dieses Plugin keinen Sinn, etwa ein Link, der ihm nicht gehört. |
| `unsupported` | Das Plugin bietet diese Funktion nicht an. |

Jeder andere Code gilt als Fehler im Plugin (`plugin_invalid_output`).

## Was die Apps erhalten {#api}

Der Server macht daraus einen API-Fehler mit einem stabilen `code`, dem Plugin, das geantwortet hat, und der Angabe,
ob ein neuer Versuch hilft:

```json
{
  "error": "upstream_unavailable",
  "code": "upstream_unavailable",
  "source": "upstream",
  "plugin": {"id": "video.typetype.peertube", "name": "PeerTube", "version": "1.0.0"},
  "retryable": true,
  "requestId": "..."
}
```

| API-Code | HTTP | Aus | Wiederholbar | Was der Zuschauer liest |
| --- | --- | --- | --- | --- |
| `upstream_not_found` | 404 | `not_found` | nein | Das gibt es auf der Seite, die PeerTube liest, nicht mehr. |
| `upstream_blocked` | 502 | `blocked` | nein | Die Seite, die PeerTube liest, hat die Anfrage abgelehnt. |
| `upstream_unavailable` | 503 | `unavailable` | ja | Die Seite, die PeerTube liest, antwortet gerade nicht. |
| `plugin_bad_input` | 400 | `bad_input` | nein | PeerTube versteht diesen Link oder diese Anfrage nicht. |
| `plugin_unsupported` | 400 | `unsupported` | nein | PeerTube bietet das nicht an. |
| `plugin_timeout` | 504 | Zeitlimit erreicht | ja | PeerTube hat zu lange für eine Antwort gebraucht. Versuche es gleich noch einmal. |
| `plugin_error` | 502 | Absturz, Speicherlimit | nein | PeerTube ist bei dieser Anfrage gescheitert. Das Problem liegt im Plugin, nicht in TypeType. |
| `plugin_invalid_output` | 502 | für den Server unlesbare Ausgabe | nein | Wie bei `plugin_error`. |
| `plugin_disabled` | 503 | pausiert oder in Quarantäne | ja | PeerTube ist auf diesem Server nach wiederholten Fehlern pausiert. Versuche es später erneut. |

Web-, TV- und Kodi-App zeigen diese Meldungen mit dem Namen des Plugins. Ein wiederholbarer Fehler trägt zusätzlich
`Retry-After: 5`.

## Was gegen das Plugin zählt {#breaker}

Nur Fehler, die das Plugin selbst verschuldet, bewegen seinen Schutzschalter: `plugin_timeout`, `plugin_error` und
`plugin_invalid_output`. Ein fehlendes Video, eine ausgefallene Seite oder eine falsche Anfrage zählen nicht. Nach fünf
solchen Fehlern in Folge wird das Plugin eine Minute pausiert, eine Pause, die sich bis auf fünfzehn Minuten verdoppelt;
fünfmal innerhalb einer Stunde pausiert, kommt es in Quarantäne, bis ein Admin es wieder einschaltet.

## Was der Admin sieht {#admin}

Die Admin-Konsole zeigt für jedes Plugin seinen Zustand, seine Aufrufe, Fehler und Antwortzeit sowie den letzten Fehler
mit Code, Quelle, Detail und Anfrage-ID. Dieselbe Anfrage-ID steht im Serverprotokoll, sodass sich die Meldung eines
Zuschauers zurückverfolgen lässt.

Admin-Aktionen haben eigene Codes:

| Code | HTTP | Bedeutung |
| --- | --- | --- |
| `plugin_approval_required` | 409 | Dieselbe Anfrage erneut senden, mit `"approve"` gleich der Richtlinie aus der Antwort. Abgelehnte Berechtigungen stehen in ihrem `denied`. |
| `plugin_host_taken` | 409 | Ein anderes aktives Plugin besitzt bereits die Links von `host`. |
| `community_warning_not_acknowledged` | 400 | Eine Community-Quelle einzuschalten verlangt, die Warnung zu bestätigen. |
| `plugin_not_installed` | 404 | Kein Plugin mit dieser ID. |
| `plugin_no_previous_version` | 409 | Keine Version, zu der zurückgerollt werden kann. |
| `plugin_change_failed` | 422 | Das Plugin ließ sich nicht laden, bestand seine Manifest-Tests nicht oder verletzte eine Regel; `error` sagt welche. |
