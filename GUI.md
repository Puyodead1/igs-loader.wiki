`igs-loader-gui` is a launcher for the loader, in the style of a MAME front end.

- Windows: `igs-loader-gui.exe`, next to `igs-loader.exe`.
- Linux: `build/igs-loader-gui` (needs `libsdl2-2.0-0`); it runs `run.sh`.

## Games

The list shows every game in the software lists: id, description, machine, year, parent and set (missing, folder, 7z, zip). Search, filter by machine, sort by any column, show or group clones. Arrow keys or a gamepad move the selection; Enter, gamepad A or a double-click launches.

A game's page shows its details, set and cache size, a link to its page, and a snapshot: `snap/<id>.png`, or the newest frame saved with the Snapshots option.

**Launch** (F5), **Verify** (F6), **Stop** (F8): one game at a time. The log is live in the bottom pane and saved to `logs/<id>.log`.

## Options

Each game's own options appear on its page, one field per option; empty means the game's default. They are saved in the game's section of `igs-loader.ini`, so command-line runs use them too:

```ini
[oceanparty_md105cn]
OCEAN_COIN=20
```

**Other variables** adds any variable to a game's section, e.g. `IGS_FPS_CAP=0` for that game only. The **Options** tab holds the global options (frame cap, fullscreen, FPS log, title, vsync, ...), passed to every game unless its section sets them.

## Online play

We Dance Online 2 and Percussion Master 3 have an **Online** option with a server address. With the igs-online folder set in Settings, the page can also start and stop a local igs-online server.

## Hero of Robots NFC

The NFC group holds the NFC options. The card-tool button opens `hero-nfc-gui` on Windows; on Linux it runs a `hero-nfc` command and shows its output.

## Controllers

Connected devices with live inputs and a feedback test, and the game's controls to bind by moving an input, calibrate and watch; saved as `IGS_PAD_<control>` in its section ([[Controllers]]).

## Settings

`rompath` (several folders), `cachepath`, `hashpath`, and the launcher's own: snapshots folder, igs-online folder, Python, font size. Comments in `igs-loader.ini` are kept.

## Build

Builds a rom set from a disk image (`.img`) or a CHD: game, image, output folder, format (7z, zip, folder), compression level, skip-verify. Shows progress and can be cancelled. The same builder is `igs-mkromset` on the command line.

## Cache

Shows how much each extracted set takes. **Reset** deletes the extracted copy, and with it the game's settings, bookkeeping and rankings; the next launch extracts the set again.