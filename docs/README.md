# Jumper Chicken – Dokumentation

Jumper Chicken ist ein Arcade-Spiel im Stil des alten Handyspiels Jumpstun, geschrieben in C mit raylib, für
Desktop und Android. Überblick, Spielregeln und die Einrichtung von Werbung und Bestenliste stehen in der
[README](../README.md) (Englisch).

| Seite | Inhalt |
|---|---|
| [ARCHITEKTUR.md](ARCHITEKTUR.md) | Module, Plattformen, Datenfluss, Erweitern |
| [BUILD.md](BUILD.md) | Bauen für Desktop und Android, Signieren, CI und Releases |
| [BUILD_REQUIREMENTS.md](BUILD_REQUIREMENTS.md) | Benötigte Programme und Pakete (Englisch) |
| [CONTROLS.md](CONTROLS.md) | Steuerung auf Desktop und Android |
| [REFACTOR.md](REFACTOR.md) | Was sich beim Umbau auf Version 2.0 geändert hat |

## Aufbau des Projekts

| Verzeichnis / Datei | Zweck |
|---|---|
| `src/shared/` | Gemeinsamer Spielcode für beide Plattformen |
| `src/platform/desktop/main.c` | Einstieg für den Desktop |
| `src/platform/android/android_main.c` | Einstieg für Android |
| `include/shared/`, `include/platform/` | Header |
| `data/` | Bilder und Sounds, auf dem Desktop auch der Spielstand |
| `android/` | Gradle-Projekt mit der Java-Seite (Werbung, Play Games, Bluetooth) |
| `CMakeLists.txt` | Desktop-Build |
| `android/app/src/main/cpp/CMakeLists.txt` | Nativer Android-Build |
| `.github/workflows/cmake-single-platform.yml` | CI für Linux und Android, Releases |
| `run.sh` | Aufräumen, neu bauen, starten |
