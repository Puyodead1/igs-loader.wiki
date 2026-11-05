`rank.bin`: Panda Family's best result per stage, `PF/pf_data/rank/rank.bin` (p4).

Loaded by `sub_80E0280` (`PF.bin`; a missing or short file is rewritten from the defaults), saved by `sub_80E0120`, defaults `sub_80E0470` (table `0x81A60C0`), updated by `Rank_vUpdate` `sub_80E05D0`; the photos are `pf_data/rank/S<n>_1.bmp` (`sub_80DDE50`, `sub_80DDC50`). 32 × 16 bytes, no checksum.

Record `16 × plus + stage` (stage 0..15, plus 0/1):

| Offset | Type | |
| --- | --- | --- |
| 0 | u8 | photo saved (`S<16 × plus + stage + 1>_1.bmp`); cleared when the file is missing |
| 1 | u8 | stage, + 16 for plus |
| 2 | u8 | title 0..5 (6 = none), + 20 for a two-player game |
| 3 | u8 | face 0..7 (8 = none) |
| 4 | u8 | player 0/1 |
| 5 | 3 | pad |
| 8 | u32 | score 0..999 |
| 12 | u32 | −1, never written |

Defaults: photo 0, stage 0, title 6, face 8, score 200; player alternates per table row.

## igs-assets

Format `pfrank` (probe: size and the field ranges `Rank_vUpdate` writes). → JSON: the 32 records.
