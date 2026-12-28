# Controls

[Deutsch](../CONTROLS.md) | **English**

## Desktop

| Action | Input |
|---|---|
| Jump | `X`, `Space` or left click |
| Fall faster | hold `Down arrow`, `S`, the right mouse button or a side button of the mouse |
| Select in menus | arrow keys |
| Confirm / buy / equip | `X` |
| Back | `Backspace` |
| Switch shop page | `Tab` |
| Music on/off | `M` (main menu only) |
| Quit the game | `Esc` or close the window |

Everything in the menus also works with the mouse. In the shop, the first click selects a card and the second buys or equips it.

## Android

| Action | Input |
|---|---|
| Jump | tap |
| Menus | tap a button; in the shop, select first, then tap again |
| Back | back key; in the main menu it quits the game |

Falling faster is not available on the phone, except through Twitch Plays.

## Menus

- **Main menu:** START, SHOP and EXIT, plus MUSIC and TWITCH PLAY. On Android there are also CO-OP (with Bluetooth), LEADERBOARD (if set up)
  and PRIVACY (if required).
- **Shop:** six rows on two pages: characters, backgrounds, music, nest, hats and abilities.
- **After death:** RETRY (`X`), MENU (`Backspace`) and, on Android, REVIVE once per round in exchange for watching an ad.

## Twitch Plays

TWITCH PLAY in the main menu opens the input for a Twitch channel; `Enter` connects. The game reads the chat anonymously. Every half second it
counts how many viewers wrote "jump" or "fall"/"down", and the majority controls the chicken. The normal controls keep working.

## In the code

`src/shared/input.c` encapsulates pointer, back key and fast fall and converts clicks to the virtual resolution. The keys themselves are queried
in `game.c`, `shop.c`, `coop.c` and `twitchplays.c`. They cannot be configured, and gamepads are not supported.
