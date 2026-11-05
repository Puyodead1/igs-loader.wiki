We Dance Online 2's player titles (稱號): `model/appellation.ini` (135 titles) and the debug values `model/test_appellation.ini`. Big5 text. Reversed from `cardinfo_iAppellationLoadFile` (`wedo` `0x814A8F0`) and `cardinfo_iTestAppellationLoadFile` (`0x814A060`).

## Reading

The game reads 127-byte pieces (`fgets(buf, 128)`) and splits each on space, comma, tab and newline. A token that is not a keyword is skipped, so `//` comments and anything left after a keyword's arguments are ignored; a CR ends a token. Numbers go through `strtol` (the shipped file's `NUUL` typo reads as 0), `NULL` is -1, an operator other than `AND` (0) or `OR` (1) leaves -1.

`Total <n>` sizes the table, then each title is `Appellation <i>` (`i` ≤ n), `{`, keyword lines, `}`. A token other than `{` after `Appellation <i>` drops the block.

## Keywords

| Keyword | Arguments | |
| --- | --- | --- |
| `boy_Title`, `girl_Title` | text | the title per sex (20 bytes) |
| `Level_Cond`, `Vs_Cond`, `VsRank_Cond`, `VsProbability`, `MaxCombo`, `KeepWin`, `keepLose` | op, 3 values | level, wins, versus rank, win rate, max combo, win and lose streaks |
| `FighterLevel` | op, 4 values | |
| `Particular`, `NpcNo`, `Challenge`, `SongLevel`, `Probability`, `Priority` | value | |
| `SongRestrict` | 4 values | |
| `FighterContinue` | 2 values | |
| `Essential_Title` | 3 values | titles needed first |
| `DateTime` | up to 6 values, `/` also separates | `NULL` = none |
| `repeatedly` | `TRUE` / other | |
| `boy_MessageBox`, `girl_MessageBox` | text | appended |
| `boy_equipment`, `girl_equipment` | item file, name | repeatable; the item the title gives |
| `boy_AttchEmi`, `girl_AttchEmi` | bone, file | repeatable; an effect on a bone |

The record is 884 bytes per title (`m_prAppellation`): titles at 0 and 20, the conditions from 40 (op, then values, -1 when unset), equipment at 284 / 476 (64-byte slots), effects at 668 / 776 (36-byte slots).

`test_appellation.ini`: `<Key> <int>` lines for `NowLevel`, `NowWon`, `NowLost`, `NowWorldRank`, `NowTitle`, `NowMaxCombo`, `NowWinFlag`, `NowWonCombo`, `NowContinueCounter`, `LastLevel`, `LastWorldRank`, `LastMaxCombo`, `LastWin`, `Challenge`, `SongLevel`, `FighterLevel`, `KeepWin`, `Probability`: a player's values for testing the conditions.

## igs-assets

`wedotitle`: `index.json` with every title, its keywords as named fields (a repeated keyword as `<name>_1`, `_2` …). `wedotitletest`: the test values.
