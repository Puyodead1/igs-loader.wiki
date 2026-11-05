E2100 fish shooter for four or six stations, Fish Hunter 6's successor (U102CN, three builds: `fish6`, `fish6p`, `fish44` with four stations). The IGS036 decides every catch and holds the credits, and its firmware isn't dumped, so catches, the fish king, the bomb crab and payouts are rebuilt by the loader; the odds are not the cabinet's. The cabinet's Sentinel USB dongle, which holds the channel keys, is emulated too.

| Station | Turn | Up / Down | Fire | Bet | Coin | Key-in | Key-out | Payout |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | ← → | ↑ ↓ | Ctrl | Alt | `5` | F5 | `Q` | F9 |
| 2 | `D` `G` | `R` `F` | `A` | `S` | `6` | F6 | `W` | F10 |
| 3 | `J` `L` | `I` `K` | `B` | `V` | `7` | F7 | `E` | F11 |
| 4 | KP4 KP6 | KP8 KP2 | KP0 | KP. | `8` | F8 | `T` | F12 |
| 5 | Del PgDn | Home End | Ins | PgUp | `9` | `-` | `U` | `[` |
| 6 | `H` `M` | `Y` `N` | `X` | `Z` | `0` | `=` | `O` | `]` |

F2 opens the operator menu when no station has credits (station 1's keys move and select; Bet leaves). The system pages ask for a 12-digit password: Fire twelve times (zeros). F1 shows / hides the key help.

The payout follows the business mode in the system settings: tickets on the payout key by default; coins, or wins paid straight out, in the other modes.

| Variable | Default | |
| --- | --- | --- |
| `FISH_RTP` | 0.95 | return of a shot at difficulty 2 |
| `FISH_CHAIN` | 0.85 | chance the extra-fish chain goes on each round |
| `FISH_STATIONS` | 6 (`fish44`: 4) | stations the cabinet has |
| `FISH_CREDITS` | 0 | starting credits per station |

The game's settings and books live in the chip and reset on every start.
