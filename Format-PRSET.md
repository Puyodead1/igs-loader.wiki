`gameset.bin`: Pirate Revenge's operator settings, bookkeeping and ranking, `/fec_data/gameset.bin` (p4).

Written by `SettingSaveData` (`sship` `0x8076F20`) on every change: `"SHIP_800"` + the 754-word `SaveData` block (`0x8796480`), 3024 bytes. The game never reads the file: `SettingLoadData` (`0x80771B0`) takes the block from the IGS036 (shared-RAM command 14, `ShareramOperator_ShareramToOSD`) and command 13 stores it back ([[E2000]]). No checksum.

Reversed from `SettingDataInit` (defaults), `SettingCoinSet`, `SettingSoundSet`, `SettingSoundTest`, `SettingVRSetting`, `SettingRudderTest`, `SettingTicketSetting`, `SettingDifficultySetting`, `SettingSetPassword`, `SettingBookkeeping`, `SettingGetMonthBookkeep`, `BookkeepAddRecord`, `BookkeepGameEnd`, `SettingSavePlayInfo2`, `RankingSaveData` / `RankingGetData`.

## Layout

Offsets are file offsets (word `w` at `8 + 4w`); all fields i32.

| Offset | Word | Field | Default |
| --- | --- | --- | --- |
| 0 | | `"SHIP_800"` | |
| 0x08 | 0 | language: 0 English, 1 and 2 Chinese (Big5 menus); > 2 resets to 1 | |
| 0x0C | 1 | free play | 0 |
| 0x10 | 2, 3 | coin rate: coins, credits (1..9) | 2, 1 |
| 0x18 | 4 | continue coins (1..9) | 2 |
| 0x1C | 5 | master volume (sound test, 0..8) | 8 |
| 0x20 | 6, 7 | play volume, demo volume (0..8) | 4, 4 |
| 0x28 | 8..10 | current day: year, month (0-based), day | |
| 0x34 | 11 | current day record (0..35) | 0 |
| 0x38 | 12 | 36 day records × 9 words | 0 |
| 0x548 | 336 | current month record (0..35) | 0 |
| 0x54C | 337 | 36 month records × 7 words | 0 |
| 0x93C | 589 | 20 ranking entries × 7 words | below |
| 0xB6C | 729 | 2 routes × 4 words | 0 |
| 0xB8C | 737 | time of the last save (`time_t`) | |
| 0xB90 | 738, 739 | today's power-on seconds, play seconds | |
| 0xB98 | 740, 741 | coins towards the next credit, credits (zeroed on load) | |
| 0xBA0 | 742..744 | rudder calibration: right (> 25), left (< −25), centre (`GameRudder_Init(left, right, centre)`) | |
| 0xBAC | 745 | motor test function: 0 Mechanism, 1 Motor | 0 |
| 0xBB0 | 746, 747 | motor test rest delay, test time (minutes) | 1, 1 |
| 0xBB8 | 748 | ticket dispenser on | language ≠ 3 |
| 0xBBC | 749, 750 | max tickets, min tickets (1..99, min ≤ max) | 10, 1 |
| 0xBC4 | 751 | not used | 0 |
| 0xBC8 | 752 | difficulty: 0 Super Easy, 1 Easy, 2 Normal, 3 Hard, 4 Super Hard | 2 |
| 0xBCC | 753 | operator password (4 digits; changing it also accepts 7548 as the old one) | 1234 |

Day record: year, month (0-based), day, coins, plays (a continue counts one), tickets, service, power-on minutes, idle minutes (power-on − play). A new day takes the next record; past 36 the records shift down; a new month first sums the days into the month record.

Month record: year, month, coins, plays, tickets, service, day count.

Ranking entry (best first): 3 words name (letter index, 0 = A; the defaults are 8, 6, 18 = `IGS`), score, max hit, ship (0..2), byte 24 title (`0xFF` none), bytes 25..27 left over. Defaults: scores 100000 down by 5000, max hit 100 down by 5, random ship.

Route record (`GameStage` 0, 1): game starts, continues, staff rolls, average play seconds (`BookkeepGameEnd`).

## igs-assets

Format `prset`. → JSON: settings with names, the current day, the 36 day and month records, the ranking with decoded names, the route counters.
