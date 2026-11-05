`<year>.bin`: Go Go Ball 2 DX's yearly bookkeeping copy, `/rf_data/2003.bin` … (one per year, named `2000 + year`).

The bookkeeping itself lives in the IGS027A NVRAM (command 48, 1044 bytes from `0x8540380`, `sub_8073F70`). `sub_8074400` (`pitch`) writes `gameinfo.txt` and then this 1033-byte binary copy; the game never reads it. No checksum.

Reversed from `sub_8074400` (writer and text report), `sub_8073DE0` / `sub_8073E50` (new day / month), `sub_8074F20` (day change), the counters `sub_8075100` (coins, service), `sub_8075380` (continues), `sub_80753C0` (players), `sub_8075310` (play time), `sub_8074340` (tickets), `sub_8085510` / `sub_80854E0` (test-data credits and time), the operator page `sub_80759B0`.

## Layout

| Offset | Size | |
| --- | --- | --- |
| 0 | 31 × 28 | day records, day of month 1..31 |
| 868 | 12 × 12 | month records, month 1..12 |
| 1012 | u8 | current day |
| 1013 | u8 | current month |
| 1014 | u8 | year − 2000 |
| 1015 | u32 | all coins |
| 1019 | u32 | all service |
| 1023 | u32 | all work seconds |
| 1027 | u16 | serial number |
| 1029 | u16 × 2 | zeroed (`sub_8074000`), not otherwise used |

Day record:

| Offset | Type | |
| --- | --- | --- |
| 0 | u32 | open seconds |
| 4 | u32 | idle seconds |
| 8 | u32 | bit 0 active, bit 1 motion open, bits 2..5 month, 6..10 day, 11..20 continues, 21..31 service |
| 12 | u16 | coins |
| 14 | u16 | players |
| 16 | u32 | play seconds (average = / players) |
| 20 | u32 | tickets |
| 24 | u8 | test-data credits |
| 26 | u16 | test-data play seconds |

The test-data fields count only while test-data recording is on (see [[Format GGBTEST]]). A new month clears bit 1 of every day.

Month record: u8 `(year − 2000) << 1 | active`, u8 month, u16 coins, u16 service, u16 players, u32 tickets.

## igs-assets

Format `ggbbook` (probe: size, the indices, every active day's day field = its slot, every active month's month = its slot). → JSON: totals, days with the flag fields split, months; `year_matches_name` checks the file name.
