# Jumper Chicken: documentation

[Deutsch](../README.md) | **English**

Jumper Chicken is an arcade game in the style of the old mobile game Jumpstun, written in C with raylib, for desktop and Android. The overview,
game rules and the setup of ads and leaderboard are in the [README](../../README.md).

| Page | Contents |
|---|---|
| [ARCHITECTURE.md](ARCHITECTURE.md) | modules, platforms, data flow, extending |
| [BUILD.md](BUILD.md) | building for desktop and Android, signing, CI and releases |
| [BUILD_REQUIREMENTS.md](../BUILD_REQUIREMENTS.md) | required programs and packages |
| [CONTROLS.md](CONTROLS.md) | controls on desktop and Android |
| [REFACTOR.md](REFACTOR.md) | what changed in the restructuring for version 2.0 |

## Project structure

| Directory / file | Purpose |
|---|---|
| `src/shared/` | shared game code for both platforms |
| `src/platform/desktop/main.c` | entry point for the desktop |
| `src/platform/android/android_main.c` | entry point for Android |
| `include/shared/`, `include/platform/` | headers |
| `data/` | images and sounds, on the desktop also the save file |
| `android/` | Gradle project with the Java side (ads, Play Games, Bluetooth) |
| `CMakeLists.txt` | desktop build |
| `android/app/src/main/cpp/CMakeLists.txt` | native Android build |
| `.github/workflows/cmake-single-platform.yml` | CI for Linux and Android, releases |
| `run.sh` | clean up, rebuild, start |
