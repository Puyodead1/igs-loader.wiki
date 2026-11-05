Hero of Robots `exe/rw_data/` records and UI font tables (`igs-assets` formats `herobook`, `herocards`, `herotime`, `herofont`). Little-endian. `debit_time.txt` and `IRRank.txt` there are text logs.

## book_combine.bin (0x684 bytes, `Bookkeeping::readData` `0x886CC80`)

The `Bookkeeping` object; its first 1612 bytes are what the IGS036 keeps (message 11, [[Hero of Robots]]).

| Offset | Size | |
| --- | --- | --- |
| 0 | 60 × 20 | day records |
| 1200 | 15 × 20 | month records |
| 1500 | 6 × u32 | totals: coins, plays, service, free plays, payouts, operator entries |
| 1524 | 8 × u32 | plays per mode (`addModePlayCnt`) |
| 1556 | 4 × u32 | wins per level (`addModeWinCnt`) |
| 1572 | 4 × u32 | death-match wins (`addDeathWinCnt`) |
| 1588 | u32 | year − 2000 |
| 1592, 1593 | u8 | month, day of the current record |
| 1594, 1595 | u8 | current day record (0..59), month record (0..14) |
| 1612 | 8 × u32 | second totals: coins, plays, cards bought, operator, payouts, service, free plays, cards bought (all) |

Day record (`updateIndex` `0x886C6A0`, `addCoinCnt`, `addPowerOnTime`, `addGamePlayTime`): u32 power-on s, u32 play s, u8 month × 2 + 1, u8 day, u16 coins, service, plays, payouts, u16. Month record: u32 power-on s, play s, coins, u8 (year − 2000) × 2 + 1, u8 month, u16 service, plays, payouts.

## card_use.bin

u32 use count per card: the robot, power and skill cards in `CardInfo`'s order (`Buf2CardArray` `0x886C2C0`, sizes `CardInfo::GetCardSize`); 1034 on the image. A file of the wrong size is rewritten.

## timereset.bin (24 bytes, `Game::SaveResetTime` `0x8824560`)

u32 year, month, day, hour, minute, second of the last operator reset.

## media/localization/ui/<name>.font (`CIgsFontType::InitFontData` `0x87C6ED0`)

| Offset | Size | |
| --- | --- | --- |
| 0 | 64 | TrueType file (`arial.ttf`) |
| 64 | 64 | texture name prefix (+ index, `GetTextureName`) |
| 128 | u32 | size (32) |
| 136, 140 | u32 | texture width, height |
| 144 | u32 | textures (`GetTextureCount`) |
| 148 | u32 | glyphs |
| 156, 157 | u8 | |
| 158 | f32 | 1.0 |
| 166 | 64 | `IGS_FONT_TYPE_VER_2` (absent in version 1: a 166-byte header) |
| 230 | u32 | |
| 234 | 72 × glyphs | `KSCodeData`, keyed by the u32 at +40 (the character code) |

## Outputs

JSON. One file each of `book_combine.bin`, `card_use.bin`, `timereset.bin` and 3 `.font` files parse.
