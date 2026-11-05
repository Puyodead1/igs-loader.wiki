Speed Driver 2's settings, bookkeeping and ranking in the set's `/data` (p4): fixed-size records written with `fwrite` from the game's globals. Picked by name and size (nothing in the bytes to check).

| File | Bytes | Written / read by | Content |
| --- | --- | --- | --- |
| `book.bin` | 876 | `sub_807DE2C` (read), `book_vBookDataWriteToFile` | 31 + 12 records of 5 u32 (bookkeeping), u8, u8, u32, u32, u32, u16 |
| `gamedata.bin` | 2140 | `book_vGameDataWriteToFile` `sub_807E19E` | 535 u32 |
| `gamesetup.bin` | 32 | `sub_8079AB6` | 7 u32, u32 wide screen (sent as IGS036 message 0x3A) |
| `control.bin` | 28 | `sub_80838C6` | 7 u32 drive values, sent as message 0xF1 (`vPci_SetDriveValueTo27`) |
| `linksetup.bin` | 116 | `sub_807B302` | u8, char[16] IP, char[16] netmask, char[16] gateway, char[16], 51 bytes |
| `rank.bin` | 16200 | `m_vRankDataInit` `sub_8076144`, uirank.cpp | 15 courses × 30 records of 36 bytes |
| `storesetup.bin` | 40 | `sub_808A22C`; message 0x39 `sub_8114B88` | below |

## rank.bin record

| Offset | Type | |
| --- | --- | --- |
| 0 | char[3] | `IGS` |
| 8 | i32 | time (`m_raRankingData[][].slScore`; the initial table's from `word_8342F34`) |
| 12 | u8 | car |
| 13 | u8 | 0/1 (random in the initial table; read as the gearbox) |
| 14 | u8 | store (`storesetup` word 0) |
| 15 | char[7] | name |
| 23 | char[10] | store name |

## storesetup.bin

| Offset | Type | |
| --- | --- | --- |
| 0 | u32 | store |
| 16 | u32 | store name index (8: the name at 20, else a built-in name `off_83FB020`) |
| 20 | char[10] | store name |
| 32 | u8 | `bFreePlay` |
| 33 | u8[2] | `iStartCoin[2]` |
| 35 | u8[2] | `iContinueCoin[2]` |

## igs-assets

`sd2bin`: `index.json` with every field.
