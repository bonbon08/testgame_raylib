# Bauen und Installieren

Benötigte Programme und Pakete stehen in [BUILD_REQUIREMENTS.md](BUILD_REQUIREMENTS.md).

## Desktop (CMake)

```bash
cmake . -DCMAKE_POLICY_VERSION_MINIMUM=3.5
make
./spiel
```

- raylib lädt CMake beim ersten Konfigurieren selbst herunter und bindet es ein. Der Desktop-Build nimmt den
  aktuellen Stand des raylib-Branches `master`.
- Das Spiel aus dem Projektordner starten, denn es lädt Bilder und Sounds aus `data/`.
- `./run.sh` löscht die Build-Dateien im Projektordner, baut neu und startet das Spiel.

Mit getrenntem Build-Ordner, so wie in der CI:

```bash
cmake -B build -DCMAKE_BUILD_TYPE=Release -DCMAKE_POLICY_VERSION_MINIMUM=3.5
cmake --build build
./build/spiel
```

Eine eigene raylib-Kopie statt des Downloads:

```bash
cmake . -DCMAKE_POLICY_VERSION_MINIMUM=3.5 -DFETCHCONTENT_SOURCE_DIR_RAYLIB=/pfad/zu/raylib
```

Die Fenstergröße (1080×720) steht in `src/platform/desktop/main.c`.

## Android (Gradle)

Gradle baut die APK, CMake darin die native Bibliothek `libjumperchicken.so` aus demselben Spielcode. raylib ist
hier auf einen festen Commit gesetzt.

```bash
cd android
echo "sdk.dir=$HOME/Android/Sdk" > local.properties
./gradlew assembleDebug
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

Versionen und SDK-Stufen (`versionCode`, `versionName`, `minSdk` 24, `targetSdk` 36) stehen in
`android/app/build.gradle.kts`. Mit der Gradle-Property `jumperchicken.raylibDir` nutzt der Build eine vorhandene
raylib-Kopie, statt sie für jede Architektur neu zu laden.

### Release signieren

Schlüssel und AdMob-IDs gehören in `~/.gradle/gradle.properties`, nie ins Repository:

```properties
jumperchicken.keystore=/pfad/zum/release.jks
jumperchicken.keystorePassword=...
jumperchicken.keyAlias=...
jumperchicken.keyPassword=...
jumperchicken.admobAppId=ca-app-pub-XXXXXXXXXXXXXXXX~YYYYYYYYYY
jumperchicken.admobRewardedId=ca-app-pub-XXXXXXXXXXXXXXXX/ZZZZZZZZZZ
```

`./gradlew bundleRelease` erzeugt danach das App-Bundle (`.aab`) für die Play Console.

- Debug-Builds zeigen immer Googles Testanzeigen. Auch ein Release ohne eigene AdMob-IDs nutzt sie.
- Die IDs für die Bestenliste (`jumperchicken.playGamesAppId`, `jumperchicken.leaderboardId`) sind nicht geheim
  und dürfen in `android/gradle.properties` stehen. Ohne sie bleibt der Knopf im Menü ausgeblendet.

Die Einrichtung bei AdMob und Google Play Games beschreibt die [README](../README.md#ads-google-admob).

## CI und Releases

`.github/workflows/cmake-single-platform.yml` baut bei jedem Push und Pull Request die Linux-Version und die
Debug-APK und legt beide als Artefakte ab. Ein Tag `v*` (oder ein manueller Start mit Tag-Angabe) veröffentlicht
sie als GitHub-Release.

## Tests

Es gibt keine automatischen Tests. Änderungen an `src/shared/` auf beiden Plattformen ausprobieren.

## Lizenz

Das Repository enthält bisher keine `LICENSE`-Datei. raylib steht unter der zlib-Lizenz, die Google-SDKs für
Android haben eigene Bedingungen.
