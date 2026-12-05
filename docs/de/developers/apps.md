# TV- und Android-Apps

Beide Apps sind in Kotlin und Jetpack Compose geschrieben, sprechen nur mit einem TypeType-Server und teilen keinen
Code miteinander.

## TV-App {#tv}

[TypeType-TV](https://github.com/TypeType-Video/TypeType-TV) ist der Android-TV-Client, unter GPL-3.0.

| Modul | Aufgabe |
| --- | --- |
| `app` | Activity, Start und der Routen-Stapel |
| `core:data` | Modelle, API, Sitzung und Netzwerk |
| `core:playback` | Formatwahl, SABR- und Standard-Player |
| `core:ui`, `core:resources` | Theme, Komponenten, Texte und Bilder |
| `feature:*` | Ein Modul pro Bildschirmfamilie: Start, Suche, Mediathek, Einstellungen, Sammlungen, Details, Player, Anmeldung |
| `player` | Die Media3-Quelle für die SABR-Wiedergabe |

```sh
./gradlew testDebugUnitTest :app:assembleDebug
```

Sie brauchen JDK 17 oder neuer und das Android-SDK mit gesetztem `ANDROID_HOME`.

Was den Code prägt:

- **Fernbedienung.** Jeder Bildschirm funktioniert mit den Pfeiltasten, OK und Zurück. Jede Liste scrollt zum
  fokussierten Element, und jedes fokussierbare Element sagt TalkBack, was es ist und was OK tut.
- **Speicher.** Boxen geben einer App etwa 128 MB Java-Heap. Listen laden Seite für Seite, einige Elemente vor dem Ende,
  und Medienpuffer sind in Bytes begrenzt.
- **Geschwindigkeit.** Beurteilen Sie sie mit einem Release-Build auf einer echten Box; ein Debug-Build ist um ein
  Vielfaches langsamer.

## Android-App {#android}

[TypeType-Android](https://github.com/TypeType-Video/TypeType-Android) ist der Client für Smartphone und Tablet. Er
nutzt Material 3, Media3, Retrofit und OkHttp, Room und DataStore, WorkManager und Hilt und läuft ab Android 6 (API 23).

```sh
./gradlew :app:assembleDebug
```

Seine `CONTRIBUTING.md` beschreibt die Module und die Prüfungen vor einem Pull Request, darunter die instrumentierten
Tests (`./gradlew :feature:home:connectedDebugAndroidTest`).

## Beide Apps {#both}

- Sie erkennen zur Laufzeit, was eine Instanz bietet (`/instance`); eine Funktion kann also von der Serverversion
  abhängen.
- Die Anmeldung per Code nutzt `/auth/device/start` und `/auth/device/token`; die Person bestätigt sie unter `/link`.
- Texte sind übersetzte Ressourcen; ein neuer Text kommt in jede Sprachdatei.
