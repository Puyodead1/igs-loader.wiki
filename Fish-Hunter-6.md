E2100 six-station fish shooter: Fish Hunter 4's game for six players. The IGS036 decides every catch and holds the credits, and its firmware isn't dumped, so catches, chance games and payouts are rebuilt by the loader; the odds are not the cabinet's. M607CN has its own channel and an encrypted executable; the loader handles both.

| Station | Turn | Up / Down | Fire | Bet | Coin | Key-in | Key-out | Payout |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | ← → | ↑ ↓ | Ctrl | Alt | `5` | F5 | `Q` | F9 |
| 2 | `D` `G` | `R` `F` | `A` | `S` | `6` | F6 | `W` | F10 |
| 3 | `J` `L` | `I` `K` | `B` | `V` | `7` | F7 | `E` | F11 |
| 4 | KP4 KP6 | KP8 KP2 | KP0 | KP. | `8` | F8 | `T` | F12 |
| 5 | Del PgDn | Home End | Ins | PgUp | `9` | `-` | `U` | `[` |
| 6 | `H` `M` | `Y` `N` | `X` | `Z` | `0` | `=` | `O` | `]` |

F2 opens the operator menu between games (station 1's keys move and select; Bet leaves). The system pages ask for the password: Fire eight times (00000000). F1 shows / hides the key help.

The payout follows the business mode in the system settings: tickets on the payout key by default; coins, or wins paid straight out, in the other modes.

| Variable | Default | |
| --- | --- | --- |
| `FISH_RTP` | 0.95 | return of a shot at difficulty 5 |
| `FISH_CHANCE` | 300 | one shot in n starts a chance game; 0 = never |
| `FISH_CREDITS` | 0 | starting credits per station |

The game's settings and books live in the chip and reset on every start; the game keeps its own copy of the settings in the set's `ScreenCutOff`.