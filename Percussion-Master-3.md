E2200 two-player drum game (2012). Each player has a drum (a surface in two halves with a rim on each side), two little drums (blue 1, red 2) and a number pad. Offline: guest play. The game's screen order is rebuilt by the loader; member login, the special and battle modes and the camera aren't available.

| Key | Action |
| --- | --- |
| `A`, `F` | P1 little drums 1 (blue), 2 (red) |
| `S`, `D` | P1 drum surface, left / right half |
| `W`, `E` | P1 drum rim, left / right |
| Space | P1 surface, both halves |
| `J` `;` / `K` `L` / `I` `O` | P2 little drums / surface halves / rims |
| Enter | P2 surface, both halves |
| Numeric keypad 0–9, `*`, `/` | P1 number keys 0–9, *, # |
| Shift + numeric keypad | P2 number keys |
| `5` | coin |
| `9` | service |
| F2 | operator menu |
| F1 | show / hide the key help |

| Variable | Default | |
| --- | --- | --- |
| `PM3_VELOCITY` | 160 | drum level a key press reports (1–255) |
| `IGS_FULLSCREEN` | off | Windows: scale the 1280×720 picture to the monitor |

Settings, bookkeeping, rankings and top scores live in the set's `/PM3/rewrite`.

The camera error screen shows for about 20 s at start-up.
## Online play (experimental)

The [igs-online](https://github.com/Puyodead1/igs-online) server stands in for IGS's servers: member accounts, saved progress for both players, rankings, event boards, contests, dragons and rewards.

1. Start the server (Python 3; `python -m pip install -r requirements.txt` once): `python -m igs_online pm3` (port 9999, keeps `pm3.db`).
2. Start the game with `IGS_NET=127.0.0.1:9999` (`play-win.ps1` or `run.sh`).

Only the game's own connection goes to the server; nothing else reaches the network, and the game's commands that would set the host's clock or network never run. On first connection the cabinet registers; its store id is kept in the set's `/PM3/rewrite/igs036.nv`.

On the login screen the little drums move between Guest, Login and Register; the drum surface or `#` confirms.
- **Login:** ID (6–11 digits), password (4–8).
- **Register:** Yes, a new ID, the password twice, then a name (keypad 2/4/6/8 move, the drum types a letter, `*` deletes; Finish, `#`, Yes).

Both players can log in on one cabinet and both are saved. Online, the game adds the event boards after login and in the attract, the net ranking after the local one, and contest and dragon boards after a song. Boards, notice, rankings and rewards come from the server (`boards --set`, `notice`, `ranks`).