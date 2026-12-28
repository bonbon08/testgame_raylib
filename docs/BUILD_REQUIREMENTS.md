# Build Requirements

This document lists the software and packages needed to build Jumper Chicken from source.

## Desktop (Linux, macOS, Windows)

### Core Requirements

| Requirement | Minimum Version | Notes |
|-------------|-----------------|-------|
| CMake | 3.11 | Used to generate build files |
| C99 Compiler | GCC 5+, Clang 3.5+, MSVC 2015+ | Must support C99 standard |
| Internet Connection | - | Required for downloading raylib via FetchContent (first build only) |

### Linux (Debian/Ubuntu)

```bash
# Install build dependencies
sudo apt-get update
sudo apt-get install -y build-essential cmake git libasound2-dev libx11-dev libxrandr-dev libxi-dev libgl1-mesa-dev libglu1-mesa-dev libxcursor-dev libxinerama-dev libwayland-dev libxkbcommon-dev
```

### macOS (using Homebrew)

```bash
# Install build dependencies
brew install cmake pkg-config
# Optional: Install raylib via Homebrew (but FetchContent will download it)
brew install raylib
```

### Windows

1. Install [Visual Studio 2022](https://visualstudio.microsoft.com/vs/) (with Desktop development with C++ workload)
2. Install [CMake](https://cmake.org/download/)
3. Ensure Git is in PATH (for FetchContent)

## Android

### Core Requirements

| Requirement | Minimum Version | Notes |
|-------------|-----------------|-------|
| Android SDK command-line tools | latest | Android Studio works too, but is not required |
| JDK | 17 | CI uses 21 |
| Android SDK | API 36 (Android 16), Build-Tools 36.0.0 | Set via SDK Manager |
| Android NDK | 29.0.14206865 (exactly) | Set in `android/app/build.gradle.kts` |
| CMake | 3.31.6 (exactly) | Set in `android/app/build.gradle.kts` |
| Internet Connection | - | Required for Gradle dependency downloads |

### SDK Manager Components

```bash
sdkmanager "platforms;android-36" "build-tools;36.0.0" "platform-tools" \
    "ndk;29.0.14206865" "cmake;3.31.6"
```

Or install the same versions in Android Studio's SDK Manager.

### Environment Variables

Ensure the following are set (Android Studio usually does this automatically):

- `ANDROID_SDK_ROOT` (or `ANDROID_HOME`): Path to Android SDK
- `JAVA_HOME`: Path to the JDK (17 or newer)

## Optional Features

### Google AdMob (Android only)

To enable rewarded ads in release builds, you need:

1. An [AdMob](https://admob.google.com/) account
2. An app and rewarded ad unit created in AdMob
3. Your app ID and ad unit ID added to `~/.gradle/gradle.properties` (never commit them):

```properties
jumperchicken.admobAppId=ca-app-pub-XXXXXXXXXXXXXXXX~YYYYYYYYYY
jumperchicken.admobRewardedId=ca-app-pub-XXXXXXXXXXXXXXXX/ZZZZZZZZZZ
```

### Google Play Games (Android only)

To enable leaderboards in release builds, you need:

1. A [Google Play Console](https://play.google.com/console) developer account
2. A game created with Play Games Services enabled
3. A leaderboard created (format: Integer, higher is better)
4. Your Play Games app ID and leaderboard ID added to `android/gradle.properties`:

```properties
jumperchicken.playGamesAppId=123456789012
jumperchicken.leaderboardId=CgkIxxxxxxxxxxxxEAIQAQ
```

## Continuous Integration

The project includes a GitHub Actions workflow (`.github/workflows/cmake-single-platform.yml`) with two jobs that run on every push and pull request:

- **build**: the Linux desktop version, uploaded as `JumperChicken-Linux.zip`
- **android**: the debug APK

A `v*` tag also attaches both files to a GitHub release.

## Troubleshooting

### "raylib not found" during CMake configuration

- Ensure you have an internet connection (FetchContent downloads raylib on first build)
- Try deleting the `CMakeCache.txt` and `CMakeFiles/` directory and re-running CMake
- Check that FetchContent is able to reach `https://github.com/raysan5/raylib.git`

### "No CMAKE_C_COMPILER could be found"

- Install a C99-compatible compiler (GCC, Clang, or MSVC)
- Ensure the compiler is in your PATH
- On Windows, install the "Desktop development with C++" workload in Visual Studio

### Android build fails with "Namespace not found" or "Unable to locate tools"

- Verify that `sdk.dir` in `android/local.properties` (or `ANDROID_HOME`) points to the SDK
- Ensure you have installed the correct SDK/NDK versions (see above)
- Invalidate caches and restart Android Studio (`File > Invalidate Caches > Invalidate and Restart`)

---
*This document is part of the documentation suite for Jumper Chicken v2.0 (refactored).*