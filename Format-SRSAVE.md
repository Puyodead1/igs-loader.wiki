Speed Rider records in `/rewrite` and the vehicle physics files (`igs-assets` formats `srchamp`, `srrank`, `srghost`, `srvehicle`). Addresses in the assembled `SR` ([[Speed Rider]]). Little-endian. Field names are by offset where the stripped binary gives none.

## Ch{Daily,Weekly,Eternal}<n>.dat (champion boards)

`sub_82ABB00` (paths from the static init `sub_82AF140`): ten daily and ten weekly files in rotation (the highest serial is current) and one eternal file. The game's `Archive` class: `int` = s32, `std::string` = u32 length + bytes (`sub_83127F0`), lists = u32 count + s32s.

| | |
| --- | --- |
| s32 | serial (rotation counter) |
| record | the champion |
| u32 | count |
| count × record | the challengers |

Record (`sub_82AA960`, 112-byte object, defaults `sub_82A9480`): string +0 (name), string +4, string +52 (GBK), s32 +56, +12, +60, +64, +8, +68, +72, +76, string +80, list +84, list, s32 +16..+44 (8), s32 +48.

## Ranklvl<n>.dat, Ghostlvl<n>.dat

`RankController::loadData` (`sub_80FFF30`), `GhostController::load` (`sub_81234A0`), saved through a `.tmp` and `rename`:

| Offset | Size | |
| --- | --- | --- |
| 0 | 4 | checksum of bytes 4.. ([[Keys]], Speed Rider) |
| 4 | 10 | `RevisionL:` |
| 14 | 4 | version: rank 6, ghost 3 |

**Rank** (records to the end of the file, `sub_82A4300`): s32 +0, u32 date (Unix time), s32 time (1/100 s), s32 +12, +16, +20, four strings (u32 length including the NUL, bytes: name, two empty, team), s32 [6], list, list. Eight files of ten places.

**Ghost**: u32 frames, frames × 96 bytes recorded every 0.12 s (`sub_8124300`):

| Offset | Type | |
| --- | --- | --- |
| 0 | u8 | state (vehicle +981) |
| 4, 8 | f32 | vehicle +140, +900 |
| 12 | s32 | `sub_82C6F60` |
| 16 | s32 | −1, or a value when the mode is 2 |
| 20 | f32 | time |
| 24 | f32 | vehicle +1048 |
| 28 | f32 | angle (degrees) |
| 32 | f32 | drift ratio |
| 36, 40 | f32 | vehicle +1244, +924 |
| 44 | f32 | lean (degrees) |
| 48 | f32 | vehicle +1152 |
| 52, 56 | f32 | suspension position, angle |
| 60 | f32[3] | look vector |
| 72, 84 | f32[3] | vehicle +284, +260 |

## data/vehicle/<name>.dat (vehicle physics)

Named by `script/vehicle/Vehicle.cfg`; read by `sub_82BA580` as a flat sequence:

| Part | |
| --- | --- |
| 53 × f32 | body sizes and masses, wheel radius (inches), gears (speeds in km/h, the game divides by 3.6), steering (degrees), ... |
| 3 × u8 | flags |
| 70 × f32 | engine, suspension, drift (percent, km/h, degrees), ... |
| 8 × s32 | counts, then that many f32 each (the last value of each is used) |
| 13 × s32 | lookup table arguments |
| 8 tables, 12 × f32, 8 tables, 2 × f32, 10 tables | |

Lookup table (`sub_82B4600`): u32 points (1..999), f32 x min, f32 x max, f32 scale, points × f32. Every file has 841 bytes after the last table that the game does not read.

## Outputs

JSON. 21 champion, 8 rank, 8 ghost and 9 vehicle files parse.
