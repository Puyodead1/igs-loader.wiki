Speed Driver 2 AI data in `race/linux/data/3d/scene/boundary/info/` (and `info/storymode/`): `.aip` AI paths (158), `.aii` AI info (134), `.ail` lackey lines (41). `data/inf/aidatafiles_<mode>.inf` lists which a stage uses (`#StartAIPathData#`, `#StartAIInfoData#`, `#StartAILackeyData#`; [[Format SD2TXT]]).

Reversed from `sub_813877C` (the list), `sub_8138DDC` (per mode), `sub_82FB9BA` / `sub_82FE114` (`.aip`), `sub_82FBADC` / `sub_82FD0B4` (`.aii`), `sub_82FBBFE` / `sub_8301012` (`.ail`); version compare `sub_83032A8` (0.001 margin).

## Layout

| Offset | Type | |
| --- | --- | --- |
| 0 | f32 | version (`.aip` 0.54, `.aii` 0.43/0.44, `.ail` 0.45; a newer file is refused) |
| 4 | u32 | head size, counted from offset 12 (32) |
| 8 | u32 | record size (`.aip`/`.aii` 128, `.ail` 64) |
| 12 | u32 | records |
| 16 | u8 | `.aip` only: flag |
| 12 + head | records | the loader reads the fields below and skips the rest of each record |

Fields newer than the file's version are read but not kept. The binary has no field names; offsets in the record:

| File | Fields |
| --- | --- |
| `.aip` | f32[3] position; f32 at 12, 16, 20, 24, 28; u8 at 32 (≥ 0.4207); f32 at 33, 37 (≥ 0.43); f32 at 41 (≥ 0.44); f32[3] at 45 and 57 (≥ 0.54, 69 bytes used, else 45) |
| `.aii` | f32[3] position; u8 at 12; f32 at 13..33 (6); i32 at 37, 41, 45; i32[5] at 49; i32 at 69 (≥ 0.44); 73 bytes |
| `.ail` | f32[3] position; f32 at 12, 16; f32 at 20 (≥ 0.44), 24 (≥ 0.45); 28 bytes |

## igs-assets

`sd2ai` (by the extension, the head checked against the size): `index.json` with every record, and the skipped bytes of a record when they are not zero.
