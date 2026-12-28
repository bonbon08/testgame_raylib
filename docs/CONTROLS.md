# Steuerung

## Desktop

| Aktion | Eingabe |
|---|---|
| Springen | `X`, `Leertaste` oder Linksklick |
| Schneller fallen | `Pfeil runter`, `S`, rechte Maustaste oder Seitentaste der Maus halten |
| Auswahl in Menüs | Pfeiltasten |
| Bestätigen / Kaufen / Ausrüsten | `X` |
| Zurück | `Rücktaste` |
| Shop-Seite wechseln | `Tab` |
| Musik an/aus | `M` (nur im Hauptmenü) |
| Spiel beenden | `Esc` oder das Fenster schließen |

Alles in den Menüs geht auch mit der Maus. Im Shop wählt der erste Klick eine Karte aus, der zweite kauft sie
oder rüstet sie aus.

## Android

| Aktion | Eingabe |
|---|---|
| Springen | tippen |
| Menüs | Knopf antippen; im Shop erst auswählen, dann noch einmal tippen |
| Zurück | Zurück-Taste, im Hauptmenü beendet sie das Spiel |

Schneller fallen gibt es auf dem Handy nicht, außer über Twitch Plays.

## Menüs

- **Hauptmenü:** START, SHOP und EXIT, dazu MUSIC und TWITCH PLAY. Auf Android kommen CO-OP (mit Bluetooth),
  LEADERBOARD (wenn eingerichtet) und PRIVACY (wenn vorgeschrieben) dazu.
- **Shop:** sechs Reihen auf zwei Seiten: Charaktere, Hintergründe, Musik, Nest, Hüte und Fähigkeiten.
- **Nach dem Tod:** RETRY (`X`), MENU (`Rücktaste`) und auf Android einmal pro Runde REVIVE gegen ein Werbevideo.

## Twitch Plays

TWITCH PLAY im Hauptmenü öffnet die Eingabe für einen Twitch-Kanal, `Enter` verbindet. Das Spiel liest den Chat
anonym mit. Jede halbe Sekunde zählt es, wie viele Zuschauer „jump“ oder „fall“/„down“ geschrieben haben, und die
Mehrheit steuert das Huhn. Die normale Steuerung funktioniert weiter.

## Im Code

`src/shared/input.c` kapselt Zeiger, Zurück-Taste und schnelles Fallen und rechnet Klicks auf die virtuelle
Auflösung um. Die Tasten selbst werden in `game.c`, `shop.c`, `coop.c` und `twitchplays.c` abgefragt. Sie sind
nicht einstellbar, Gamepads werden nicht unterstützt.
