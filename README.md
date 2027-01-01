# LS Engine Builder for Windows

Build an LS V8 from the bare block, run it on the dyno and look after your own workshop.

**[Download LS-Engine-Builder.exe](https://tyleredwards888.github.io/LS-Engine-Builder/)** (about 10 MB)

1. Put it anywhere you like and double-click it.
2. If Windows says it protected your PC, choose **More info**, then **Run anyway**. The program isn't signed.
3. The first start fetches the game, about 58 MB. The menu tunes come in while you play, and after them the window it runs in (about 100 MB, once).

It needs Windows 10 or 11. From the second start on it runs in a window of its own; until that has arrived, or if it won't run on your PC, the game opens in Microsoft Edge or Google Chrome. It opens on a launcher that looks for a newer version, fetches only what has changed and lists what's new. Then press **Play**. A version that comes out while you play shows as **Update** on the main menu. After the first start it also runs without a connection.

To remove it, delete the program and the folder `LS Engine Builder` in `%LocalAppData%`. Your saves are in that folder too.

## Graphics

Resolution, refresh rate and quality are set for your screen and card. Change them under Settings, Graphics (G).

Ray tracing runs on RTX cards, AMD RX 6000 and newer, and Intel Arc. The first time it takes up to a minute to prepare. T turns it on and off. If it doesn't come on, `ray tracing log.txt` in the folder above says why.

The window asks Windows for the faster card by itself. If the game still runs on built-in graphics: Windows Settings, System, Display, Graphics, add `LSEngineBuilder.exe` (in the folder `engine` of the folder above), choose High performance, start again.

## Keys

| Key | | Key | |
|---|---|---|---|
| Q E | category | Tab | slot |
| Arrows | choose | Enter | fit |
| D | dyno | S | start, stop |
| Space | throttle | R | pull |
| V | drive | U | tuning |
| K | hold at steady revs | A X | nitrous, purge |
| C | cutaway | L | cell lights |
| F | free look | 1 to 6 | views |
| H | hide the panels | / | find a part |
| J | workshop | Y | dyno day |
| P | photo | Ctrl+S Ctrl+O | save, load |
| G | graphics | T | ray tracing |
| F11 | full screen | Esc | back |

Mouse: left drag turns the engine, right drag moves the view, the wheel zooms, a click on a part changes it, a double click looks closer.

Controller: right trigger throttle, A select, start and stop, B back, X dyno and pull, Y cutaway and drive, bumpers category, right stick turns the engine, Menu pauses. Pedals and wheels are set under Settings, Controls.

## What is in here

`game.json` lists every file of the current version with its checksum, `packs/` holds them. `engine.json` and `engine/` are the same for the window: [Electron](https://www.electronjs.org) 45.8.3 with Chromium, trimmed, their licences inside. The program checks each file before it uses it.
