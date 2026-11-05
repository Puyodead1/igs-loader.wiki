`pf_stg*.csv`: Panda Family's stage layouts, `PF/main/pf_stg01_1.csv`, `_1p` … `_3p` (stage 1 only in the set).

Loaded by `Script_blPFStageLoadFile` (`PF.bin` `sub_8074530`) from `./main/<name>`; `sub_80748A0` picks the name from a table of 255-byte names (`0x81C69C0`, 1530 bytes per first argument, 765 per second, 255 per `sub_80A0F90()`). `Script_bPFStageSampleOffer` (`sub_80743F0`) writes an empty sample `pf_data/pf_stg_sample.csv`.

Text. The first line is the Big5 header, skipped: 分段點, 高度, then 障礙物, 道具, 敵人 four times. Every other line is 14 decimal ints:

| Column | |
| --- | --- |
| 1 | split point: > 0 records the row's height as a section start (≤ 1024) |
| 2 | height (rows run 600 down to 1) |
| 3 + 3k | lane k (0..3) obstacle |
| 4 + 3k | lane k item; items 13 and 14 go to a separate list |
| 5 + 3k | lane k enemy |

Each non-zero cell becomes an entry {height, value, lane} in its list.

## igs-assets

Format `pfstg` (probe: the 分段點 header with 14 columns, every row 14 ints). → JSON: the header, the rows that carry anything, row, split-point and object counts.
