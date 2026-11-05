We Dance Online 2 song stages: `sound/music/csv/<nnn>.eff` (274), next to each chart ([[Format WEDO CHART]]). Reversed from `effect_iCsvLoad` (`wedo` `0x8177570`).

Text, CRLF, 128-byte lines, words split on space, comma, tab. A keyword sets a state; the words after it (on any line) fill that state until its count is reached. Names keep the line's CR, which the loader cuts (`strncpy(len − 1)`).

| Keyword | Argument | Then |
| --- | --- | --- |
| `StageMap` | file | the scene `.map` |
| `StageDanceNum` | n | n dance motions (`dance/*/<name>.Z`) |
| `StageCameraNum` | n | n camera paths (`.cam`) |
| `StageEffectNum` | n | n effect models (`.zxp`) |
| `StageCameraTimer` | n (unused) | one ms value per camera |
| `StageEffectInitLoop` | n | n effect indices started looping |
| `StageEffectInitStop` | n | |
| `StageEffectCtlmClassNum` | n | n pairs `index, class` (class kept) |
| `StageEffectCtlsClassNum` | n | n rows `k, k effect indices` |
| `StageEffectCtlbClassNum` | n | n rows `id, k, k effect indices` |
| `StageSongText` | n | n rows `ms, text` (Big5 lyric lines) |
| `StageActionStart` | n | the timeline: `StagePack` blocks |

A `StagePack <n>` block, to `StagePackEnd`:

| Word | Arguments | |
| --- | --- | --- |
| `Time` | ms | start |
| `Dance` | index, rate | motion, its speed (`m_fEffectRate`) |
| `Camera` | index | camera path |
| `Ctlm` | a, b | main effect control |
| `Ctls` | a, b | sub effect control |
| `Ctlb` | a, b, c, d | background effect control |

## igs-assets

`wedoeff`: `index.json` with every list and pack, named as above.
