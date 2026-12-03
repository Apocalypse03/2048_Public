# 2048

A clean, minimal take on the popular sliding-tile puzzle 2048.

## Why this project

Many 2048 apps bury the game under ads, pop-ups, coins and in-app purchases.
I wanted the opposite: a version that keeps only what makes 2048 fun. You get
a board, smooth tiles and your score, with nothing in the way.

The guiding ideas:

- **Minimal**: no ads, no accounts, no network access, no clutter. Open the
  app and play.
- **Clean design**: a calm layout, readable tiles and a set of colour themes,
  each with a light and a dark variant.
- **Faithful rules**: the classic game, unchanged. Slide the tiles, merge equal
  numbers and reach 2048.

## How to play

Swipe up, down, left or right (or use the arrow keys on desktop). All tiles
slide in that direction. Two tiles with the same number merge into one, and
their sum is added to your score. After each move a new tile (2 or 4) appears.
Make a 2048 tile to win. The game ends when the board is full and no move is
left.

## What's in the repository

The project has two parts.

### Python prototype — `2048_vertical.py`

The original desktop version, written with Pygame. It has a 4×4 board,
score and best score, New Game and Undo buttons, and arrow-key controls.

```powershell
pip install pygame
python 2048_vertical.py
```

The best score is saved to `best_score.txt`.

### Android app — `android/`

A native Android port, built with Kotlin and Jetpack Compose.

- **Two modes**: Normal (4×4) and 2048⁺ (6×6), each with its own best score.
- **Undo**, a game timer and a Results screen with your top 20 games.
- **Resume**: an unfinished game is saved and restored on the next launch.
- **17 colour themes**, each with a light and a dark variant that follows the
  system dark mode.
- **Settings**: animation speed, vibration, and font size.
- Swipe anywhere on the screen, not only on the board.

The game rules live in a separate pure-Kotlin module (`android/game`). They
are tested against the Python game, which acts as the reference: the
generator in `tools/golden/` records thousands of moves from the Python
version, and the Kotlin tests check that the port gives the same results.

Requires Android 7.0 (API 24) or newer.

## Build and install

From the `android/` folder, in PowerShell:

```powershell
$env:JAVA_HOME="C:\Program Files\Android\Android Studio\jbr"; .\gradlew.bat --no-daemon :app:assembleRelease
```

The APK is written to `android/app/build/outputs/apk/release/app-release.apk`.
See [INSTALL_ANDROID.md](INSTALL_ANDROID.md) for how to install it on a phone.

To run the tests:

```powershell
$env:JAVA_HOME="C:\Program Files\Android\Android Studio\jbr"; .\gradlew.bat --no-daemon :game:check :app:testDebugUnitTest
```

## More documentation

- [CHANGELOG.md](CHANGELOG.md): release notes.
- [INSTALL_ANDROID.md](INSTALL_ANDROID.md): installing the APK.
- [STYLE_ARCHITECTURE.md](STYLE_ARCHITECTURE.md): how the theme system works.
- [tools/golden/README.md](tools/golden/README.md): the golden tests that tie
  the Android rules to the Python game.

## Credits

2048 was created by Gabriele Cirulli. This project is an independent
reimplementation for personal use and learning.

Author: Apocalypse03.
