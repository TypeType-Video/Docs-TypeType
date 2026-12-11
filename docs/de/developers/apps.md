# TV- und Android-Apps

Beide Apps sind in Kotlin und Jetpack Compose geschrieben, sprechen nur mit einem TypeType-Server und teilen keinen
Code. Beide laufen ab Android 6 (API 23) und bauen mit JDK 17 oder neuer und dem Android SDK, mit gesetztem
`ANDROID_HOME`.

## TV-App {#tv}

[TypeType-TV](https://github.com/TypeType-Video/TypeType-TV) ist der Android-TV-Client unter GPL-3.0. Sie nutzt nur
Compose Foundation mit eigener Fokusverwaltung, keine Material-Komponenten und einen kleinen Routen-Stapel statt einer
Navigationsbibliothek.

| Modul | Aufgabe |
| --- | --- |
| `app` | Activity, Start und der Routen-Stapel |
| `core:data` | Modelle, API, Sitzung und Netzwerk |
| `core:playback` | Formatwahl, SABR- und Standard-Player |
| `core:ui`, `core:resources` | Theme, Komponenten, Fokus-Helfer, Texte und Bilder |
| `core:testing` | Ersatzobjekte für Unit- und instrumentierte Tests |
| `feature:*` | Ein Modul pro Bildschirmfamilie: Anmeldung, Start, Suche, Bibliothek, Abos, Einstellungen, Sammlungen, Detail, Player, Update |
| `player` | Die Media3-Quelle für die SABR-Wiedergabe |

Features hängen nur von `core:*` ab, außer dem Player, der auch den Detailbildschirm nutzt. Die gemeinsame
Gradle-Konfiguration liegt in den Convention-Plugins in `build-logic`.

```sh
./gradlew testDebugUnitTest :app:compileDebugAndroidTestKotlin lintDebug
./gradlew :app:assembleDebug
```

Die Compose-UI-Tests (`connectedDebugAndroidTest`) brauchen einen Android-TV-Emulator; führen Sie sie auf einem dafür
angelegten Emulator in 1080p aus.

Was den Code prägt:

- **Fernbedienung.** Jeder Bildschirm funktioniert mit den Pfeilen, OK und Zurück. Jede Reihe, Spalte und Liste
  scrollt zum fokussierten Element, auch wenn sie heute passt, und jedes fokussierbare Element sagt TalkBack, was es
  ist und was OK tut. Vor einem Release wird jeder Bildschirm mit Runter bis zum letzten Element und Hoch zurück zum
  ersten durchlaufen.
- **Speicher.** Boxen geben einer App etwa 128 MB Java-Heap. Listen laden Seite für Seite, einige Elemente vor dem
  Ende, mit Platzhaltern während des Ladens. Medienpuffer sind in Bytes begrenzt, und SABR fordert denselben Vorlauf
  von 10 Sekunden an wie der Web-Player.
- **Tempo.** Beurteilen Sie es an einem Release-Build auf einer echten Box; ein Debug-Build ist um ein Mehrfaches
  langsamer.

## Android-App {#android}

[TypeType-Android](https://github.com/TypeType-Video/TypeType-Android) ist der Client für Telefone und Tablets. Sie
nutzt Material 3, Media3, Retrofit und OkHttp, Room und DataStore, WorkManager und Hilt.

| Modul | Aufgabe |
| --- | --- |
| `app` | Activity, Navigation, Push und die Einstiege aus Links |
| `core:model`, `core:data` | Modelle, API-Clients, Repositorys, lokale Datenbank |
| `core:playback` | Player, Formatwahl, Wiedergabe im Hintergrund |
| `core:notifications` | Hinweise auf neue Videos und Lives, Push und die lokale Abfrage |
| `core:ui`, `core:resources`, `core:testing` | Komponenten, Texte, gemeinsame Ersatzobjekte |
| `feature:*` | Ein Modul pro Bildschirm: Start, Suche, Kanal, Player, Live, Shorts, Bibliothek, Einstellungen und weitere |
| `player` | Die Media3-Quelle für die SABR-Wiedergabe |
| `baseline-profile` | Das Startprofil, das mit Release-Builds ausgeliefert wird |

```sh
./gradlew testDebugUnitTest lintDebug :app:assembleDebug
```

Ihre `CONTRIBUTING.md` listet die Prüfungen vor einem Pull Request, einschließlich der instrumentierten Tests
(`./gradlew :feature:home:connectedDebugAndroidTest`). Benachrichtigungen kommen per UnifiedPush, wenn die Instanz
Push eingeschaltet hat; ein WorkManager-Job fragt den Server zusätzlich alle 15 Minuten, und jeder Hinweis erscheint
nur einmal.

## Veröffentlichung {#publication}

Beide Apps bauen auf GitHub Actions. Ein Push auf `beta` baut eine signierte Beta, ein Release von `main` die stabile
Version; der Signaturschlüssel steht nur diesen beiden Branches zur Verfügung. Die Android-App erreicht Nutzer über
GitHub-Releases und die F-Droid-Repositorys von TypeType, eines pro Kanal. Die TV-App veröffentlicht ihr APK mit einer
Update-Datei, die sie selbst liest, damit eine Box ohne Store aktualisieren kann.

## Beide Apps {#both}

- Sie erkennen zur Laufzeit, was eine Instanz anbietet (`/instance`), daher kann eine Funktion von der Serverversion
  abhängen.
- Die Anmeldung mit Code nutzt `/auth/device/start` und `/auth/device/token`; die Person bestätigt sie auf `/link`.
- Sie melden, was läuft, an `/sessions/playback/*`, Lives eingeschlossen, damit kontogebundene Plugins und die
  Präsenzansicht es sehen.
- Texte sind übersetzte Ressourcen; ein neuer Text kommt in jede Sprachdatei.
