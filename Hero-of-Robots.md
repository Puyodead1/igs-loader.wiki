Robot card-battle game. Linux/WSL only for now. A game needs a credit and points on the (emulated) smart card. Card scanning isn't emulated.

| Key | Action |
| --- | --- |
| `5` | coin |
| `X`, Space, Enter, Ctrl | button 1 (confirm, start) |
| `Z`, `C` | buttons 2 and 3 |
| ↑ ↓ | lever |
| `M` `N` `B` | player 2's buttons |
| `9` | service credit |
| F1 | show / hide the key help |

| Variable | Default | |
| --- | --- | --- |
| `HERO_CARD_CREDIT` | 100 | points on the smart card |
| `HERO_REGION` | `0x24` (USA, English) | region byte |

Start-up takes about 90 s when the set is on a Windows drive under WSL; WSL's own disk is faster.
