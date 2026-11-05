`testdata.bin`: Go Go Ball 2 DX's test-data statistics (`c/testdata.c`), `/rf_data/testdata.bin`.

Recorded only while the test-data switch (`0x857F488`) is 1. Loaded by `sub_8083730` (`pitch`), saved by `sub_8085410`, which also writes the Big5 report `testdata.txt` (`sub_8083800`); the adders are `sub_8085530`..`sub_80858F0` (one field each) and `sub_8085980` (rank). 19504 bytes, no checksum.

| Offset | Type | |
| --- | --- | --- |
| 0 | u32 | mode count, 1 player |
| 4 | u32 | mode count, 2 players |
| 8 | u32 | play milliseconds |
| 12 | u32 | credits |
| 16 | 2 × 4 × 29 × 84 | records, index `(players × 4 + stage) × 29 + level` |

Record (21 × u32; names from the report's Big5 headings):

| Offset | | Report |
| --- | --- | --- |
| 0 | times the level was chosen | 關卡選擇 |
| 4 | passed | 過關次數 |
| 8 | failed | 失敗次數 |
| 12 | continued | 接關次數 |
| 16 | play milliseconds | 遊玩時間 |
| 20 | score total (average = / chosen) | 分數 |
| 24 | rank total | |
| 28 | 6 × rank count S, A, B, C, D, E | Rank |
| 52 | 4 × preset values: speed, stability, accuracy, reaction | 預設值 |
| 68 | 4 × ability values, same order | 能力值 |

`sub_8085980` adds the rank (0 = S .. 5 = E) to the rank total and counts it, so rank total = Σ rank × count; the report's average grade is rank total / chosen.

## igs-assets

Format `ggbtest` (probe: size and the rank-total check on every record). → JSON: header counters and every record with named fields.
