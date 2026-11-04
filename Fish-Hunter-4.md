E2100 four-station fish shooter: the Chinese original of Harpoon Lagoon. The IGS036 decides every catch and holds the credits, and its firmware isn't dumped, so catches, chance games and payouts are rebuilt by the loader; the odds are not the cabinet's.

| Station | Turn | Up / Down | Fire | Bet | Coin | Key-in | Payout |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | ← → | ↑ ↓ | Ctrl | Alt | `5` | F5 | F9 |
| 2 | `D` `G` | `R` `F` | `A` | `S` | `6` | F6 | F10 |
| 3 | `J` `L` | `I` `K` | `B` | `V` | `7` | F7 | F11 |
| 4 | KP4 KP6 | KP8 KP2 | KP0 | KP. | `8` | F8 | F12 |

F2 opens the operator menu (station 1's keys move and select; Bet leaves). F1 shows / hides the key help.

| Variable | Default | |
| --- | --- | --- |
| `FISH_RTP` | 0.95 | return of a shot at odds level 5 |
| `FISH_CHANCE` | 300 | one shot in n starts a chance game; 0 = never |
| `FISH_CREDITS` | 0 | starting credits per station |

The game's settings and bookkeeping live in the chip and reset on every start; weapon type and score times persist in the set's `/Fish/ScreenCutOff`.