<h1 align="center">
  <img src="docs/media/title.png" width="800" alt="Frost Breaker">
</h1>

<p align="center">
  A snowy brick breaker where hitting lava lets your ball burn straight through the ice.<br>
  Made with C++ and SFML for Windows, and JavaScript for the browser.
</p>

<p align="center">
  <a href="https://z41n0.itch.io/frost-breaker"><b>Play on itch.io</b></a>
</p>

<p align="center">
  <img src="docs/media/gameplay.gif" width="640" alt="Frost Breaker gameplay">
</p>

## How to play

Use the paddle to keep the ball up and break the ice bricks. Rock bricks can't be broken. Each level
has one to three lava bricks. Hitting one sets the ball on fire for 10 seconds, and a burning ball
goes straight through ice. Hitting another lava brick adds 10 seconds.

There are ten levels and you get five lives for the whole game. Losing a life or starting a new
level puts the fire out.

| | Mouse | Keyboard |
|---|---|---|
| Move | Move the mouse | `Left` / `Right` |
| Launch the ball | Click | `Space` |
| Pause | | `Esc` |
| Mute (browser) | Music button | `M` |

Your high score is saved on your own computer. The browser and Windows versions keep separate scores.

<p align="center">
  <img src="docs/media/menu.png" width="390" alt="Title screen">
  <img src="docs/media/levels/level-03.png" width="390" alt="Level 3, Twin Peaks">
</p>

## Building from source

**Windows.** Install Visual Studio with *Desktop development with C++*, then run:

```bat
build.cmd
tests\run-tests.cmd
Play.cmd
```

SFML 2.6.1 (32-bit) is included.

**Browser.** You need Python 3 and Node.js 20 or newer.

```sh
npm test
python scripts/package_release.py --web-only
python -m http.server 8000 --directory dist/web
```

Then open <http://localhost:8000>.

## Project layout

| Folder | What's in it |
|---|---|
| `src/` | The Windows game. `src/Levels.cpp` holds all ten levels for both versions |
| `web/` | The browser version |
| `assets/` | Art and sound, with the Aseprite, Piskel and BeepBox source files |
| `scripts/` | Scripts for building, packaging and exporting art |
| `tests/` | Tests for the game, art, sound and packages |
| `third_party/` | SFML and its licences |

## Licence

The code, art and sound are under the [MIT licence](LICENSE). Fonts, SFML and the Microsoft runtime
files keep their own licences, listed in [THIRD_PARTY.md](THIRD_PARTY.md).
