IGS's online arrow-button rhythm game (唯舞独尊2), played offline: guest play through songs, judgements, results and game over. Accounts, member cards, QR login, the market and contests need the server and aren't available.

| Key | Action |
| --- | --- |
| `5` | coin |
| Enter, Space | OK |
| Arrows | arrow buttons |
| `1 2 3` / `Q W E` / `A S D` / `Z X C` | keypad 1 2 3 / 4 5 6 / 7 8 9 / * 0 # |
| Numeric keypad | the same (7 8 9 → 1 2 3, 1 2 3 → 7 8 9, / 0 * → * 0 #) |
| `9` | service |
| F2 | operator menu |
| F1 | show / hide the key help |

| Variable | Default | |
| --- | --- | --- |
| `WEDO_REGION` | 1 (China) | 2 Hong Kong, 3 other, 4 USA, 5 Korea, 6 Thailand (4–6 English), other Taiwan |

Settings live in the set's `/WeDo/linux/info/` (`igs027a.nv` holds the coin settings and password).

Start-up takes about 30 s on Windows, 60–80 s under WSL with the set on a Windows drive.
## Online play (experimental)

The [igs-online](https://github.com/Puyodead1/igs-online) server stands in for IGS's servers: member accounts, saved progress, rankings, the market and lucky bags, groups, missions, world events, QR login and versus between two loader instances.

1. Start the server (Python 3; `python -m pip install -r requirements.txt` once): `python -m igs_online wedance` (port 10000, keeps `wedance.db`).
2. Start the game with `IGS_NET=127.0.0.1:10000`:
   - Windows: `$env:IGS_NET = "127.0.0.1:10000"; .\play-win.ps1 wedanceonline2`
   - WSL: `IGS_NET=127.0.0.1:10000 ./run.sh wedanceonline2`

Without `IGS_NET` the game stays offline. With it, only the game's server connection is allowed; nothing reaches IGS.

On the login screen ("ONLINE" top left), after a coin and OK:
- 游客 plays as a guest.
- 创造角色 creates a member: an account number of 6–11 digits, a password of 6–11 digits typed twice, then sex, skin, face and name (arrows pick letters, OK adds one, then 输入完成).
- 角色登录 logs in with account and password (4–11 digits). `python -m igs_online wedance qr <account>` logs a member in while the QR code shows.

Digits come from the numeric keypad or the digit keys (5 and 9 stay coin and service). Up cancels an entry, Left deletes a digit. `python -m igs_online wedance add <account> <password>` creates a member on the server.

For versus, run two instances. One opens a stage on the opponent screen (OK on 开新舞台, then pick a mode); the other picks it from the list.