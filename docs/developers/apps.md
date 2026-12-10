# TV and Android apps

Both apps are Kotlin and Jetpack Compose, talk only to a TypeType server, and share no code with each other. Both run
from Android 6 (API 23) and build with JDK 17 or later and the Android SDK, with `ANDROID_HOME` set.

## TV app {#tv}

[TypeType-TV](https://github.com/TypeType-Video/TypeType-TV) is the Android TV client, licensed under GPL-3.0. It
uses plain Compose foundation with its own focus handling, no Material components, and a small route stack instead
of a navigation library.

| Module | Role |
| --- | --- |
| `app` | Activity, startup and the route stack |
| `core:data` | Models, API, session and network |
| `core:playback` | Format choice, SABR and standard players |
| `core:ui`, `core:resources` | Theme, components, focus helpers, strings and images |
| `core:testing` | Fakes shared by unit and instrumented tests |
| `feature:*` | One module per screen family: auth, home, search, library, subscriptions, settings, collections, detail, player, update |
| `player` | The Media3 source for SABR playback |

Features depend only on `core:*`, except the player, which also uses the detail screen. Shared Gradle setup lives in
the `build-logic` convention plugins.

```sh
./gradlew testDebugUnitTest :app:compileDebugAndroidTestKotlin lintDebug
./gradlew :app:assembleDebug
```

The Compose UI tests (`connectedDebugAndroidTest`) need an Android TV emulator; run them on one created for the
purpose, at 1080p.

What shapes the code:

- **Remote control.** Every screen works with the arrows, OK and Back. Every row, column and list scrolls to the
  focused item, even when it fits today, and every focusable element tells TalkBack what it is and what OK does.
  Before a release, each screen is walked with Down to the last item and Up back to the first.
- **Memory.** Boxes give an app about 128 MB of Java heap. Lists load page by page, a few items before the end, with
  skeletons while a page loads. Media buffers are capped in bytes, and SABR asks for the same 10 second lead as the
  web player.
- **Speed.** Judge it on a release build on a real box; a debug build is several times slower.

## Android app {#android}

[TypeType-Android](https://github.com/TypeType-Video/TypeType-Android) is the phone and tablet client. It uses
Material 3, Media3, Retrofit and OkHttp, Room and DataStore, WorkManager and Hilt.

| Module | Role |
| --- | --- |
| `app` | Activity, navigation, push and the entry points from links |
| `core:model`, `core:data` | Models, API clients, repositories, local database |
| `core:playback` | Players, format choice, background playback |
| `core:notifications` | New video and live alerts, push and the local poller |
| `core:ui`, `core:resources`, `core:testing` | Components, strings, shared fakes |
| `feature:*` | One module per screen: home, search, channel, player, live, shorts, library, settings and others |
| `player` | The Media3 source for SABR playback |
| `baseline-profile` | The startup profile shipped with release builds |

```sh
./gradlew testDebugUnitTest lintDebug :app:assembleDebug
```

Its `CONTRIBUTING.md` lists the checks to run before a pull request, including the instrumented tests
(`./gradlew :feature:home:connectedDebugAndroidTest`). Notifications arrive by UnifiedPush when the instance has
push turned on; a WorkManager job also asks the server every 15 minutes, and each alert is shown once.

## Publication {#publication}

Both apps build on GitHub Actions. A push to `beta` builds a signed beta, and a release from `main` builds the
stable version; the signing key is only available to those two branches. The Android app reaches users through
GitHub releases and the TypeType F-Droid repositories, one for each channel. The TV app publishes its APK with an
update file it reads itself, so a box can update without a store.

## Both apps {#both}

- They discover what an instance offers at runtime (`/instance`), so a feature can depend on the server version.
- Sign-in with a code uses `/auth/device/start` and `/auth/device/token`; the person approves it on `/link`.
- They report what plays to `/sessions/playback/*`, lives included, so account plugins and the presence view see it.
- Strings are translated resources; a new text goes in every language file.
