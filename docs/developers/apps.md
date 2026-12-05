# TV and Android apps

Both apps are Kotlin and Jetpack Compose, talk only to a TypeType server, and share no code with each other.

## TV app {#tv}

[TypeType-TV](https://github.com/TypeType-Video/TypeType-TV) is the Android TV client, licensed under GPL-3.0.

| Module | Role |
| --- | --- |
| `app` | Activity, startup and the route stack |
| `core:data` | Models, API, session and network |
| `core:playback` | Format choice, SABR and standard players |
| `core:ui`, `core:resources` | Theme, components, strings and images |
| `feature:*` | One module per screen family: home, search, library, settings, collections, detail, player, sign-in |
| `player` | The Media3 source for SABR playback |

```sh
./gradlew testDebugUnitTest :app:assembleDebug
```

It needs JDK 17 or later and the Android SDK, with `ANDROID_HOME` set.

What shapes the code:

- **Remote control.** Every screen works with the arrows, OK and Back. Every list scrolls to the focused item,
  and every focusable element tells TalkBack what it is and what OK does.
- **Memory.** Boxes give an app about 128 MB of Java heap. Lists load page by page, a few items before the end,
  and media buffers are capped in bytes.
- **Speed.** Judge it on a release build on a real box; a debug build is several times slower.

## Android app {#android}

[TypeType-Android](https://github.com/TypeType-Video/TypeType-Android) is the phone and tablet client. It uses
Material 3, Media3, Retrofit and OkHttp, Room and DataStore, WorkManager and Hilt, and runs from Android 6 (API 23).

```sh
./gradlew :app:assembleDebug
```

Its `CONTRIBUTING.md` describes the modules and the checks to run before a pull request, including the instrumented
tests (`./gradlew :feature:home:connectedDebugAndroidTest`).

## Both apps {#both}

- They discover what an instance offers at runtime (`/instance`), so a feature can depend on the server version.
- Sign-in with a code uses `/auth/device/start` and `/auth/device/token`; the person approves it on `/link`.
- Strings are translated resources; a new text goes in every language file.
