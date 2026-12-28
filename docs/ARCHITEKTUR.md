# Architektur

Dieses Dokument beschreibt die Modulstruktur des Jumper Chicken Spiels nach dem Refactoring (Version 2.0).

## Überblick

Das Spiel folgt einer geschichteten Architektur:
1. Plattform-Eintrittspunkt (Desktop: `main.c`, Android: `android_main.c`)
2. Spiel-Logik und -Zustand (gemeinsam: `game.c`)
3. Kernmodule (gemeinsam, plattformunabhängig)
4. Plattform-abstrahierende Schnittstellen (Header)

## Modulübersicht

| Modul | Dateien | Verantwortlichkeiten |
|---|---|---|
| **Eintrittspunkt** | `src/platform/desktop/main.c`, `src/platform/android/android_main.c` | Fenster öffnen, Module starten und beenden, Hauptschleife |
| **Spiel-Zustand** | `src/shared/game.c` | Ablauf pro Frame, Zustandsübergänge (Menü, Spiel, Tod, Shop), Zeichnen |
| **Eingabe** | `src/shared/input.c` | Zeiger (Maus/Touch), Zurück-Taste, schnelles Fallen, virtuelle Skalierung |
| **Objekte** | `src/shared/objects.c` | Huhn, Spikes, Münze, Schwierigkeitsberechnung |
| **Menü** | `src/shared/menu.c` | Hauptmenü, Todesbildschirm, UI-Zeichnung |
| **Shop** | `src/shared/shop.c` | Shop (Charaktere, Hintergründe, Musik, Nest, Hüte, Fähigkeiten), Ausrüstung, Laden und Speichern des Spielstands |
| **Fähigkeiten** | `src/shared/abilities.c` | Schild, Magnet und Dash als einsammelbare Pickups; nur im Shop freigeschaltete erscheinen |
| **Audio** | `src/shared/audio.c` | Chiptune-Synthese, Jump-Sound, Musikwiedergabe |
| **Hintergrund** | `src/shared/background.c` | Themen (Day, Sunset, Night, Candy), Wolken, Berge, Sterne |
| **Effekte** | `src/shared/effects.c` | Partikel, Popups, Bildschirmschüttelung |
| **Services** | `src/shared/services.c` | Werbung (AdMob) und Leaderboard (Play Games) über JNI, auf dem Desktop leere Stellvertreter |
| **Co-op** | `src/shared/coop.c` | Lokales Zwei-Spieler-Koop über Bluetooth (nur Android) |
| **Twitch Plays** | `src/shared/twitchplays.c` | Chat-Abstimmung steuert das Huhn über eine reine TCP-Verbindung zu Twitch (beide Plattformen) |
| **Dateisystem** | `src/shared/Filerw.c` | Spielstand speichern/laden (key=value Format) |
| **Ressourcen** | `data/*` | Bilder (PNG), Sounds (WAV) |

## Plattformabstraktion

### Gemeinsame Schnittstellen (`include/shared/`)
- `input.h`: `PointerPosition()`, `PointerPressedIn()`, `BackPressed()`, `InitVirtualScreen()`
- `audio.h`: `InitGameAudio()`, `UpdateGameAudio()`, `PlayJumpSound()`
- `background.h`: `InitBackground()`, `UpdateBackground()`, `DrawBackground()`, `DrawThemePreview()`
- `menu.h`: `DrawMainMenu()`, `DrawDeathScreen()`
- `shop.h`: `LoadGame()`, `SaveGame()`, `UpdateShop()`, `DrawShop()`, `CurrentCharacterTexture()`
- `services.h`: `InitAds()`, `ShowRewardedAd()`, `ConsumeAdReward()`, `ShowLeaderboard()`
- `filerw.h`: `LoadSave()`, `WriteSave()`
- `objects.h`: Zugriff auf Spielzustand (`GetChicken()`, `GetGamevars()`, etc.)
- `abilities.h`: `ResetAbilities()`, `UpdateAbilities()`, `ApplyCoinMagnet()`, `DashSpeedBonus()`
- `coop.h`: `CoopStartHost()`, `CoopStartJoin()`, `UpdateCoop()`, `PeerPosition()`
- `twitchplays.h`: `TwitchPlaysConnect()`, `UpdateTwitchPlays()`, `TwitchJumpTriggered()`, `TwitchFastFallHeld()`
- `effects.h`: `SpawnParticles()`, `SpawnPopup()`, `StartShake()`, `UpdateEffects()`, `UpdateShake()`, `DrawEffects()`

### Plattformspezifische Implementierungen
Die C-Dateien in `src/shared/` enthalten `#if defined(PLATFORM_ANDROID)` Blöcke, die je nach Build-Konfiguration (`PLATFORM_ANDROID` definiert durch CMake) die richtige Implementierung wählen.

#### Android
- raylib nutzt `android_native_app_glue` für Input, Fenster und Lebenszyklus und ruft danach das normale `main()` in `android_main.c` auf
- Werbung und Leaderboard über JNI-Brücke zu `MainActivity.java`, Bluetooth-Koop über `CoopManager.java`
- Interner Speicher für Dateizugriff (`chdir()` zum App-internen Speicher)

#### Desktop
- Normales Fenster über raylib `InitWindow()`
- Virtueller Bildschirm für skalierbare Auflösung
- Spielstand in `data/save.txt` relativ zum Startordner

## Datenfluss

1. **Start**: `main()` initialisiert Fenster, Audio, Input
2. **Spielzustand**: Lädt Savegame, setzt Anfangszustand (Menü aktiv)
3. **Hauptloop** (60 FPS):
   - Eingabe verarbeiten
   - Spielzustand updaten (je nach Modus: Spiel, Menü, Tod, Shop)
   - Hintergrund, Objekte, Effekte zeichnen
   - UI über Zeichnen (Menü, Shop, Punkteanzeige)
4. **Beenden**: Ressourcen freigeben, Fenster schließen, Audio beenden

## Abhängigkeiten

- **raylib** (Desktop: Branch `master`, Android: fester Commit): Fenster, OpenGL-Kontext, Input, Audio, Zeichnung, Zeitmanagement
- **Sockets** (Winsock unter Windows): Verbindung zum Twitch-Chat
- **Android-only**: `android_native_app_glue`, `jni` (für Werbung, Leaderboard und Koop)

## Thread-Safety

- Der Spiel- und Renderloop läuft auf dem Hauptthread (einzelthreadig)
- Audio-Callback läuft auf einem separaten Audio-Thread (raylib intern)
- Werbung/Leaderboard-Callbacks laufen auf dem Android UI-Thread (über JNI)

Die gemeinsamen Module sind nicht threadsicher, da sie nur vom Hauptthread aufgerufen werden.

## Erweiterungspunkte

- Neues Hintergrund-Thema: `themes[]` in `background.c` ergänzen, `NUM_THEMES` erhöhen
- Neue Musik: `tracks[]` in `audio.c` ergänzen, `NUM_TRACKS` erhöhen
- Neuer Charakter: `characters[]` in `shop.c` ergänzen, `NUM_CHARACTERS` erhöhen
- Neue Sprite/Grafik: Unter `data/` platzieren, Pfad in Quellcode anpassen
- Neue Fähigkeit: Konstante und `NUM_ABILITIES` in `abilities.h`, Verhalten in `abilities.c`, Eintrag in `abilityItems[]` in `shop.c`
- Neue Spielmechanik: In `game.c` oder neuen Modulen hinzufügen. CMake nimmt neue `.c`-Dateien in `src/shared/` automatisch auf, danach neu konfigurieren
