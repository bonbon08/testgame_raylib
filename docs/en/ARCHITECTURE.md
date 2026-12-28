# Architecture

[Deutsch](../ARCHITEKTUR.md) | **English**

This document describes the module structure of the Jumper Chicken game after the refactoring (version 2.0).

## Overview

The game follows a layered architecture:
1. Platform entry point (desktop: `main.c`, Android: `android_main.c`)
2. Game logic and state (shared: `game.c`)
3. Core modules (shared, platform-independent)
4. Interfaces that abstract the platform (headers)

## Modules

| Module | Files | Responsibilities |
|---|---|---|
| **Entry point** | `src/platform/desktop/main.c`, `src/platform/android/android_main.c` | open the window, start and stop modules, main loop |
| **Game state** | `src/shared/game.c` | per-frame flow, state transitions (menu, game, death, shop), drawing |
| **Input** | `src/shared/input.c` | pointer (mouse/touch), back key, fast fall, virtual scaling |
| **Objects** | `src/shared/objects.c` | chicken, spikes, coin, difficulty calculation |
| **Menu** | `src/shared/menu.c` | main menu, death screen, UI drawing |
| **Shop** | `src/shared/shop.c` | shop (characters, backgrounds, music, nest, hats, abilities), equipment, loading and saving the game |
| **Abilities** | `src/shared/abilities.c` | shield, magnet and dash as collectable pickups; only those unlocked in the shop appear |
| **Audio** | `src/shared/audio.c` | chiptune synthesis, jump sound, music playback |
| **Background** | `src/shared/background.c` | themes (Day, Sunset, Night, Candy), clouds, mountains, stars |
| **Effects** | `src/shared/effects.c` | particles, popups, screen shake |
| **Services** | `src/shared/services.c` | ads (AdMob) and leaderboard (Play Games) via JNI, empty stand-ins on the desktop |
| **Co-op** | `src/shared/coop.c` | local two-player co-op over Bluetooth (Android only) |
| **Twitch Plays** | `src/shared/twitchplays.c` | chat voting controls the chicken over a plain TCP connection to Twitch (both platforms) |
| **File system** | `src/shared/Filerw.c` | save/load the game (key=value format) |
| **Resources** | `data/*` | images (PNG), sounds (WAV) |

## Platform abstraction

### Shared interfaces (`include/shared/`)
- `input.h`: `PointerPosition()`, `PointerPressedIn()`, `BackPressed()`, `InitVirtualScreen()`
- `audio.h`: `InitGameAudio()`, `UpdateGameAudio()`, `PlayJumpSound()`
- `background.h`: `InitBackground()`, `UpdateBackground()`, `DrawBackground()`, `DrawThemePreview()`
- `menu.h`: `DrawMainMenu()`, `DrawDeathScreen()`
- `shop.h`: `LoadGame()`, `SaveGame()`, `UpdateShop()`, `DrawShop()`, `CurrentCharacterTexture()`
- `services.h`: `InitAds()`, `ShowRewardedAd()`, `ConsumeAdReward()`, `ShowLeaderboard()`
- `filerw.h`: `LoadSave()`, `WriteSave()`
- `objects.h`: access to the game state (`GetChicken()`, `GetGamevars()`, etc.)
- `abilities.h`: `ResetAbilities()`, `UpdateAbilities()`, `ApplyCoinMagnet()`, `DashSpeedBonus()`
- `coop.h`: `CoopStartHost()`, `CoopStartJoin()`, `UpdateCoop()`, `PeerPosition()`
- `twitchplays.h`: `TwitchPlaysConnect()`, `UpdateTwitchPlays()`, `TwitchJumpTriggered()`, `TwitchFastFallHeld()`
- `effects.h`: `SpawnParticles()`, `SpawnPopup()`, `StartShake()`, `UpdateEffects()`, `UpdateShake()`, `DrawEffects()`

### Platform-specific implementations
The C files in `src/shared/` contain `#if defined(PLATFORM_ANDROID)` blocks that select the right implementation depending on the build
configuration (`PLATFORM_ANDROID` is defined by CMake).

#### Android
- raylib uses `android_native_app_glue` for input, window and life cycle and then calls the normal `main()` in `android_main.c`
- Ads and leaderboard through a JNI bridge to `MainActivity.java`, Bluetooth co-op through `CoopManager.java`
- Internal storage for file access (`chdir()` to the app's internal storage)

#### Desktop
- Normal window through raylib `InitWindow()`
- Virtual screen for scalable resolution
- Save file in `data/save.txt` relative to the start folder

## Data flow

1. **Start**: `main()` initialises window, audio, input
2. **Game state**: loads the save file, sets the initial state (menu active)
3. **Main loop** (60 FPS):
   - process input
   - update the game state (depending on mode: game, menu, death, shop)
   - draw background, objects, effects
   - draw the UI on top (menu, shop, score)
4. **Exit**: free resources, close the window, shut down audio

## Dependencies

- **raylib** (desktop: branch `master`, Android: fixed commit): window, OpenGL context, input, audio, drawing, timing
- **Sockets** (Winsock on Windows): connection to the Twitch chat
- **Android only**: `android_native_app_glue`, `jni` (for ads, leaderboard and co-op)

## Thread safety

- The game and render loop runs on the main thread (single-threaded)
- The audio callback runs on a separate audio thread (inside raylib)
- Ad/leaderboard callbacks run on the Android UI thread (via JNI)

The shared modules are not thread-safe, as they are only called from the main thread.

## Extension points

- New background theme: add to `themes[]` in `background.c`, increase `NUM_THEMES`
- New music: add to `tracks[]` in `audio.c`, increase `NUM_TRACKS`
- New character: add to `characters[]` in `shop.c`, increase `NUM_CHARACTERS`
- New sprite/graphic: place it in `data/`, adjust the path in the source code
- New ability: constant and `NUM_ABILITIES` in `abilities.h`, behaviour in `abilities.c`, entry in `abilityItems[]` in `shop.c`
- New game mechanic: add it to `game.c` or new modules. CMake picks up new `.c` files in `src/shared/` automatically; configure again afterwards
