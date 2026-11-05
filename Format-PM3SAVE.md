Percussion Master 3 `rewrite/` records (`igs-assets` formats `pm3book`, `pm3set`, `pm3sel`, `pm3total`, `pm3rank`, `pm3top`, `pm3hot`, `pm3vol`, `pm3ccd`, `pm3list`). All little-endian, no checksums. `media/ime/phonetic.tab` is [[Format KEYIN]]'s table. Network fields of `SettingInfo.dat`: [[Percussion Master 3 Online]].

## Book.dat (1354 bytes, `SettingData::vLoadIncome` `0x85AF300`)

| Offset | Size | |
| --- | --- | --- |
| 0 | 1 | current day record (0..29) |
| 1 | 1 | current month record (0..11) |
| 2 | 30 × 32 | day records |
| 962 | 12 × 32 | month records |
| 1346 | 4 | 960 (check) |
| 1350 | 4 | 384 (check) |

Record (`vAddRound`, `vOpenTimeProcess`, `vPalyTimeEnd`, `vCheckNewRecord`, `vNetSendDayIncome`):

| Offset | Type | |
| --- | --- | --- |
| 0 | u16 | age (incremented for every used record at a new day) |
| 2, 4, 6 | u16 | year, month, day (month records: no day) |
| 8 | u16 | coins (`vAddCoin` is empty in this build) |
| 10 | u16 | rounds |
| 12 | u16 | service |
| 14 | u16 | real coins |
| 16 | u16 | real service |
| 18 | u16 | account rounds |
| 20 | u32 | power-on seconds |
| 24 | u32 | play seconds |
| 30 | u8 | not yet sent to the server (0x132 / 0x133) |

## SettingInfo.dat (84 bytes, `vLoadInfo` `0x85B00D0`, defaults `vResetInfo` `0x85B0000`)

| Offset | Type | |
| --- | --- | --- |
| 0, 4, 8 | u8[4] | IP, mask, gateway |
| 12 | u8[6] | MAC |
| 18, 19 | s8 | country, province (−1) |
| 20 | u16 | region (0x7FFF) |
| 24 | u32 | store (100000000) |
| 28 | char[24] | store name (Big5, "PM3") |
| 49 | u8[4] | operator password digits (0 0 0 0) |
| 53 | u8[4] | master password digits (3 2 9 3), accepted as well (`Setting::PasswordSetting`) |
| 57 | u8 | coins per credit (1..9) |
| 58 | u8 | free play |
| 60 | u32 | day starts, minutes (480) |
| 64, 65 | u8 | day volume: game, attract (12, 12) |
| 68 | u32 | night starts, minutes (1320) |
| 72, 73 | u8 | night volume: game, attract (8, 8) |
| 74 | u8 | game level 0..3 (also set by server command 0x138) |
| 75 | u8 | store changed |
| 76 | u8 | IP mode |
| 77 | u8 | voice language |
| 80 | u32 | 84 (check) |

## SelTime.dat, Total.dat

- `SelTime.dat` (84): u32[4][5] selections of the solo, couple, versus and skill modes (`vAddSoloModeSelTime` ...), u32 80.
- `Total.dat` (16): u32 coins (unused), rounds, service; u32 12.

## RankList_{Normal,Nostop}_<0..4>.dat (99 × 36, `RankList::iFileRead` `0x85FC190`)

| Offset | Type | |
| --- | --- | --- |
| 0 | u32 | player (member) id |
| 4 | s32 | photo id (−1 none) |
| 8 | u32 | photo flag |
| 12 | u32 | total score (reset: 300000 − 2000 × place) |
| 16 | u32 | player value (`Player` +28) |
| 20 | char[13] | name (Big5) |

## SongTopScore.dat (32-byte records, `SongTopScore::iRead`)

u32 song, u32 class (0..4), s32 photo, u32 score, char[12] name (Big5) + NUL, pad (stale bytes after the NUL).

## hotlist.dat, songvolume.dat, ccdctrl.dat

- `hotlist.dat` (`HotList::Load`): 24-byte records, u32 song (1..255), u32 plays per class [5]; all counts halve when one passes 0x4000.
- `songvolume.dat` (`SongVolMgr::Read`, not on the disk): 8-byte records, u16 song (1..255), u16 volumes [3] (≤ 128).
- `ccdctrl.dat` (120, `CCDDataCtrl::blLoadControl`): six camera controls (V4L ids 0, 2, .. 10), each u32 enabled, min, max, value, default; no check word: a control whose min / max differ from the camera's resets the file (the dump's holds stale words).

## Downloaded lists: filter_text.dat, store.csv, store_list.csv

A 32-hex MD5 line of the rest (checked by `PowerOn` `0x804A31F`, which only logs), then the data, Big5: `filter_text.dat` one banned nickname word per line up to the first empty line (`IME::LoadFilterTable` `0x862E410`); the `.csv` files comma-separated rows (province / region / store ids and names). The same files under `rewrite/update/`. The parser checks the MD5.

## Outputs

JSON of every field. All 19 `.dat` files and the 4 store lists of the dump parse (`filter_text.ini` is not read by the game).
