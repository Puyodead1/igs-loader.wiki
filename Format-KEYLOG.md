`.keylog`: Panda Family's demo-play key logs, `PF/demoplay/`. The game records a stage's button presses and replays them as a demo.

Reversed from `KeyLogger_Add` (`PF.bin` `0x806F4B0`), the key logger frame hook `0x8064180`, `_WriteLogFile` `0x80F0E30`, `_LoadStageKeyLog` `0x80F0C20`, `DemoPlayKeyLogger_StartRePlay` `0x80F0D60`.

Names: `sSStTdD.keylog` (the log a stage replays: stage SS, table T 0..2, difficulty D 0..1) and `MMDD_HHMMSS.sSStTdD.keylog` (every recording, the same content). Many are empty (nothing pressed).

The file is the logger's linked list written node by node, 16 bytes each:

| Offset | Type | |
| --- | --- | --- |
| 0 | u32 | game key 0..7 (`Setting_IsGameKeyPressed` index); only the low byte is written |
| 4 | u32 | 1 (pressed) |
| 8 | u32 | frame (the logger's counter, from 0) |
| 12 | u32 | the next node's heap address at record time; meaningless on disk |

Replay walks the list: each frame, the keys of the nodes whose frame equals the counter make the frame's key mask (`1 << key`). `_LoadStageKeyLog` reads until `feof`, so it appends one extra node of unread bytes after the last record.

## igs-assets

Format `keylog`. → JSON: stage, table, difficulty (and date) from the name, and the records.
