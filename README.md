# Jumper Chicken

A small arcade game in C with [raylib](https://www.raylib.com/), for desktop and Android. It is a recreation
of an old mobile game called Jumpstun: the chicken flies back and forth between two walls, and you keep it off
the spikes.

- Characters, backgrounds, music, hats and abilities to unlock with collected coins
- **Twitch Plays:** a whole chat steers the chicken together
- **Co-op** for two phones over Bluetooth (Android)
- Leaderboard and optional rewarded ads (Android)

The Linux build and a debug APK are on the [releases page](https://github.com/bonbon08/testgame_raylib/releases).
Detailed documentation is in [docs/en/](docs/en/README.md) ([German version](docs/README.md)).

![Title screen](docs/img/screenshot.png)

## Building

Requires CMake (3.11+), Git and a C compiler. raylib is downloaded automatically during configuration.
The packages needed on each system are in [docs/BUILD_REQUIREMENTS.md](docs/BUILD_REQUIREMENTS.md).

```sh
cmake . -DCMAKE_POLICY_VERSION_MINIMUM=3.5
make
./spiel
```

Run the game from the project root, it loads its files from `data/`. Alternatively, `run.sh` removes previous
build files, rebuilds and starts the game.

## Controls

- Desktop: X / Space / click to jump, hold DOWN / S / right mouse button (or a side mouse button) to fall
  faster, arrow keys + X in menus, TAB to switch shop pages, BACKSPACE to go back, M toggles music in the main menu
- Android: tap to jump and to use the menus, the back button goes back

## Difficulty

Every wall touch makes the chicken a bit faster (up to a cap), and every 3 wall touches is a new level with one
more spike (4 at the start, at most 7). The values are at the top of `src/shared/objects.c`.

## Shop and abilities

Coins buy characters, backgrounds, music tracks and hats. The **Nest** earns a coin every two minutes, also
while the game is closed (for up to 24 hours).

Unlocked abilities show up as rare pickups during a run and start right away:

| Ability | Effect |
|---|---|
| Shield | 10 seconds of invulnerability |
| Magnet | pulls nearby coins in for 20 seconds |
| Dash | short burst of speed, then 3 seconds of invulnerability |

## Music and sound

The background music is chiptune synthesized at runtime in `src/shared/audio.c` (no music files). Each track is
a few lines of note data: chords, a melody, a bass and a drum pattern. Four tracks are included; "Sunny Hop" is
free, the others can be bought in the shop. The jump sound is generated the same way. Music can be switched off
in the main menu.

## Twitch Plays

Press the TWITCH PLAY button in the main menu (both desktop and Android) and type a Twitch channel name to
connect. The game joins that channel's chat anonymously (read-only, no login needed) and lets everyone currently
chatting fly the chicken together: every half second it tallies how many people typed "jump" vs. "fall"/"down"
and acts on whichever is ahead. No game server of our own is needed.

## Co-op (Android)

The CO-OP button connects two phones over Bluetooth: one hosts, the other joins. Each phone runs its own level;
the other player appears as a translucent chicken, together with their score.

## Android

The Android app lives in `android/` and shares the game code in `src/`. Requires JDK 17+ and the Android SDK with
`platforms;android-36`, `build-tools;36.0.0`, `ndk;29.0.14206865` and `cmake;3.31.6`. Runs on Android 7
(API 24) or newer.

```sh
cd android
echo "sdk.dir=$HOME/Android/Sdk" > local.properties
./gradlew assembleDebug
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

The APK ends up in `android/app/build/outputs/apk/debug/`. GitHub Actions also builds it on every push.

### Ads (Google AdMob)

The game offers optional rewarded videos: +10 coins in the shop and one revive per run. A GDPR consent dialog
(Google UMP) is shown where required, and a PRIVACY button in the menu lets players change their choice.

Debug builds always use Google's test ads. For a release with real ads:

1. Create an app and a rewarded ad unit in AdMob and set up the GDPR message under "Privacy & messaging".
2. Put the IDs and your signing key into `~/.gradle/gradle.properties` (never commit them):

   ```properties
   jumperchicken.admobAppId=ca-app-pub-XXXXXXXXXXXXXXXX~YYYYYYYYYY
   jumperchicken.admobRewardedId=ca-app-pub-XXXXXXXXXXXXXXXX/ZZZZZZZZZZ
   jumperchicken.keystore=/path/to/release.jks
   jumperchicken.keystorePassword=...
   jumperchicken.keyAlias=...
   jumperchicken.keyPassword=...
   ```

3. Build with `./gradlew bundleRelease` and upload the `.aab` to the Google Play Console.

Never tap your own real ads; AdMob bans accounts for that. Use the debug build for testing.

### Leaderboard (Google Play Games)

Scores are uploaded to a Google Play Games leaderboard, where players show up with their Play Games name. The
LEADERBOARD button in the menu only appears once it is configured:

1. In the Google Play Console, create the app, then under "Play Games Services > Setup and management" create the
   Play Games project and add an Android credential with the package name `io.github.bonbon08.jumperchicken` and
   the SHA-1 of your signing key (debug and release key, plus the Play App Signing key once the app is on Play).
2. Under "Leaderboards" create one leaderboard (score format: numeric, higher is better).
3. Add yourself as a tester, then put both IDs into `android/gradle.properties` (they are not secret):

   ```properties
   jumperchicken.playGamesAppId=123456789012
   jumperchicken.leaderboardId=CgkIxxxxxxxxxxxxEAIQAQ
   ```

The highscore is submitted after every run; scores from before sign-in are uploaded later.

## License

[MIT](LICENSE). raylib uses the zlib license; the Google SDKs in the Android app have their own terms.
