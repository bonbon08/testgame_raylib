# Refactoring log (version 2.0)

[Deutsch](../REFACTOR.md) | **English**

This page describes the changes made during the refactoring of the Jumper Chicken project.

## Goals

- Separate platform-specific code (desktop / Android)
- Introduce header files and modular interfaces
- Improve maintainability and extensibility
- Document alongside the code (these files in `docs/`)
- Clearly separate game logic and entry point

## Changes

### 1. Folder structure

Before (V1):
```
src/
  main.c
  objects.c
  input.c
  services.c
  audio.c
  background.c
  effects.c
  menu.c
  shop.c
  Filerw.c
```

After (V2):
```
src/
  shared/                  # platform-independent code
    objects.c, game.c, input.c, effects.c, ...
  platform/
    desktop/
      main.c              # desktop entry point
    android/
      android_main.c      # native Android entry point
include/
  shared/                  # shared headers
    audio.h, objects.h, game.h, ...
  platform/                # platform-specific headers
    android.h, desktop.h
docs/
  README.md, BUILD.md, CONTROLS.md, ARCHITEKTUR.md, REFACTOR.md
```

### 2. Header files

Every `.c` module now has a matching `.h` header in `include/shared/` or `include/platform/`.

Examples:
- `objects.c` → `include/shared/objects.h`
- `audio.c` → `include/shared/audio.h`
- `services.c` → `include/shared/services.h`
- `game.c` (new, extracted from `main.c`) → `include/shared/game.h`

### 3. Platform-specific separation

- `src/platform/desktop/main.c`: contains only the `main()` function, window initialisation and main loop
- `src/platform/android/android_main.c`: contains `main()` for Android; raylib provides `android_main()` and the native glue
- Shared: `src/shared/game.c` contains the game logic and drawing (platform-independent)

### 4. Removal of `.c` includes

Before: `main.c` contained `#include "objects.c"` and so on. This caused compilation problems and possible duplicate definitions.

After: each module is compiled separately and joined by the linker. The CMake setup links all `.c` files.

### 5. Documentation

Newly created:
- `docs/README.md`: project overview and quick start
- `docs/BUILD.md`: detailed build instructions
- `docs/CONTROLS.md`: controls
- `docs/ARCHITEKTUR.md`: architecture and module overview
- `docs/REFACTOR.md`: this file (German version)

### 6. Documented requirements / dependencies

- CMake 3.11+
- C99 compiler
- raylib (automatically via FetchContent)
- Android SDK/NDK for the mobile build
- AdMob / Play Games IDs for Android features (optional)

### 7. Android build adapted

`android/app/src/main/cpp/CMakeLists.txt` was updated:
- The path to the source files points to `src/shared/` and `src/platform/android/`
- `main.c` was replaced by `android_main.c` (as the entry point of the shared library)
- The Java bridge (`MainActivity.java`) is unchanged

### 8. Desktop build adapted

The root `CMakeLists.txt` was updated:
- `add_executable(spiel ...)` points to `src/platform/desktop/main.c`
- Additional `.c` files from `src/shared/` are included automatically

## Known limitations / open points

- The old V1 files (`src/main.c`, `src/objects.c`, etc.) were accidentally not deleted during the refactoring and lay unused next to the V2 structure until 18 October 2026 (not included in any build). They have been removed.
- `include/shared/game_logic.h`, `include/shared/platform.h` and `include/platform/*.h` come from the restructuring but are not included anywhere.

## Next steps (for developers)

1. Test the desktop build (`cmake .; make`)
2. Test the Android build (`./gradlew assembleDebug`)
3. Update `docs/` with further changes

---
*Version 2.0: refactoring completed.*
