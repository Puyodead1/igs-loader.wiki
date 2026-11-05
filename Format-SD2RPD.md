Speed Driver 2 replays (`*.rpd`): one car's race, played back in the attract, the how-to-play and after a race.

| Game | Files |
| --- | --- |
| Speed Driver 2 | `race/linux/data/replay/default/<course>_<f\|r>.rpd`, `how_to_play.rpd`; the course records in the set's `/data/*.rpd` |

Reversed from `sub_81267E8` (load: 277224 bytes into the replay struct at +88), `sub_81254D6` (clear), `sub_8125892` (record), `sub_8125ECE` (play), the interpolators `sub_8127020`..`sub_81276B0`, the node movers `sub_8124D56`, `sub_8124E30`, `sub_8124FDC`, `sub_812504E`, `sub_81252AC`; caller `sub_80FBACC` (live show).

277224 bytes, 3300 frames (0.1 s each, 330 s). File offsets:

| Offset | Type | |
| --- | --- | --- |
| 0 | char[3] | `IGS` in the stock replays: the car fields below are then not applied |
| 8 | i32 | car |
| 12 | u8[6] | refit: type, tyre, bigbag, tail, texture, light |
| 20 | f32[3][3300] | car position |
| 39620 | f32[3][3300] | heading vector |
| 79220 | f32[3][3300] | up vector |
| 118820 | f32[3300] | body pitch (node 0, X) |
| 132020 | f32[3300] | body shake range, X (node 1, random) |
| 145220 | f32[3300] | body shake, Z (× factor) |
| 158420 | f32[3300] | body roll (node 1, Z, × factor) |
| 171620 | f32[3300] | body pitch 2 (node 1, X) |
| 184820 | u8[3300] | 1 while the frame is used (the frame count) |
| 188120 | f32[3300] | race time of the frame |
| 201320 | u8[3300] | flag (replay +84) |
| 204624 | u8[3300] | flag (replay +87, `byte_8BE3D19`) |
| 207924 | u8[3300] | flag (replay +86, `byte_8BE3D1C`) |
| 211224 | f32[3300] | front wheel yaw (node 2) |
| 224424 | f32[3300] | front wheel yaw (node 3) |
| 237624 | f32[3300] | speed, m/s (× 3.6 on the meter; wheel nodes 14..17 spin) |
| 250824 | f32[3300] | body factor |
| 264024 | f32[3300] | not read by the player |

## igs-assets

`sd2rpd`: `index.json` with the head and every used frame.
