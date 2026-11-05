`gameinfo.dat`: Go Go Ball 2 DX's play statistics per level, `/rf_data/gameinfo.dat`.

Loaded by `sub_8074230` (`pitch`; a short read zeroes it), saved by `sub_8074160`, cleared by `sub_80741F0`; `sub_8074400` prints it into `gameinfo.txt`. 1860 bytes, no checksum.

| Offset | Type | |
| --- | --- | --- |
| 0 | u32 | style selections (`gameinfo.txt` prints it as COOP and EX, twice as TOTAL) |
| 4 | 232 × 8 | entry `((level × 4 + stage) × 2 + players)`: u32 times played, u32 times passed |

Level 1..29, stage 1..4, players 1..2. Passes never exceed plays.

## igs-assets

Format `ggbinfo` (probe: size and passes ≤ plays; the name breaks ties). → JSON: the select count and, per level and stage, both player counts.
