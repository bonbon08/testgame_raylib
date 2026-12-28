# Building and installing

[Deutsch](../BUILD.md) | **English**

Required programs and packages are listed in [BUILD_REQUIREMENTS.md](../BUILD_REQUIREMENTS.md).

## Desktop (CMake)

```bash
cmake . -DCMAKE_POLICY_VERSION_MINIMUM=3.5
make
./spiel
```

- CMake downloads and includes raylib itself on first configuration. The desktop build uses the current state of the raylib branch `master`.
- Start the game from the project folder, because it loads images and sounds from `data/`.
- `./run.sh` deletes the build files in the project folder, rebuilds and starts the game.

With a separate build folder, as in CI:

```bash
cmake -B build -DCMAKE_BUILD_TYPE=Release -DCMAKE_POLICY_VERSION_MINIMUM=3.5
cmake --build build
./build/spiel
```

Your own raylib copy instead of the download:

```bash
cmake . -DCMAKE_POLICY_VERSION_MINIMUM=3.5 -DFETCHCONTENT_SOURCE_DIR_RAYLIB=/path/to/raylib
```

The window size (1080×720) is set in `src/platform/desktop/main.c`.

## Android (Gradle)

Gradle builds the APK, and within it CMake builds the native library `libjumperchicken.so` from the same game code. raylib is pinned to a
fixed commit here.

```bash
cd android
echo "sdk.dir=$HOME/Android/Sdk" > local.properties
./gradlew assembleDebug
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

Versions and SDK levels (`versionCode`, `versionName`, `minSdk` 24, `targetSdk` 36) are in `android/app/build.gradle.kts`. With the Gradle
property `jumperchicken.raylibDir`, the build uses an existing raylib copy instead of downloading it for every architecture.

### Signing a release

Keys and AdMob IDs belong in `~/.gradle/gradle.properties`, never in the repository:

```properties
jumperchicken.keystore=/path/to/release.jks
jumperchicken.keystorePassword=...
jumperchicken.keyAlias=...
jumperchicken.keyPassword=...
jumperchicken.admobAppId=ca-app-pub-XXXXXXXXXXXXXXXX~YYYYYYYYYY
jumperchicken.admobRewardedId=ca-app-pub-XXXXXXXXXXXXXXXX/ZZZZZZZZZZ
```

`./gradlew bundleRelease` then creates the app bundle (`.aab`) for the Play Console.

- Debug builds always show Google's test ads. A release without its own AdMob IDs uses them too.
- The IDs for the leaderboard (`jumperchicken.playGamesAppId`, `jumperchicken.leaderboardId`) are not secret and may be in
  `android/gradle.properties`. Without them, the button in the menu stays hidden.

The [README](../../README.md#ads-google-admob) describes the setup with AdMob and Google Play Games.

## CI and releases

`.github/workflows/cmake-single-platform.yml` builds the Linux version and the debug APK on every push and pull request and stores both as
artifacts. A `v*` tag (or a manual start with a tag) publishes them as a GitHub release.

## Tests

There are no automated tests. Try changes to `src/shared/` on both platforms.

## License

The code is under the [MIT license](../../LICENSE). raylib is under the zlib license; the Google SDKs for Android have their own terms.
