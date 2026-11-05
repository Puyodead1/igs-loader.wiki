We Dance Online 2's settings and bookkeeping in `/WeDo/linux/info`. Little-endian.

## bookEnc.bin, book.bin (1040 bytes)

Read and written by `book_iIgs036Read` / `book_iIgs036Write` (`wedo` `0x809D760` / `0x809D4E0`) as `m_rBookkeeping`; byte i of `bookEnc.bin` is XORed with `(i − 20) & 0xFF` ([[Keys]]). `book.bin` is a plain copy in the same layout that the current build no longer reads.

| Offset | | |
| --- | --- | --- |
| 0 | 31 × 28 | days (record i = day i + 1) |
| 868 | 12 × 12 | months (record i = month i + 1) |
| 1012 | u32 | day index (`dwBookDayIndex`) |
| 1016 | u32 | month index |
| 1020 | u32 | year index (years since 2000) |
| 1024 | u32 | internal coin counter (wraps at 1 000 000) |
| 1028 | u32 | internal service counter |
| 1032 | u32 | all work time, s |
| 1036 | u32 | internal serial counter |

Day (`BOOK`; `book_vNewDay` `0x809CEE0`, the adders `0x809D940`..`0x809E580`, `book_vDayShowOne` `0x809E5F0`):

| Offset | Type | |
| --- | --- | --- |
| 0 | u32 | power-on time, s |
| 4 | u32 | idle time, s (`dwIdleTime`) |
| 8 | u32 | bit 0 valid, bit 1 this month, bits 2–5 month, 6–10 day, 11–20 continues, 21–31 service credits |
| 12 | u16 | coins |
| 14 | u16 | players |
| 16 | u32 | play time, s (`dwWorkTime`) |
| 20 | u16 | card uses |
| 22 | u16 | bit 0 flag (cleared each day), bits 1–8 fights |
| 24 | u16 | market coins |
| 26 | u16 | simple-mode players |

Month (`BOOKMONTH`; `book_vNewMonth` `0x809CF50`, `book_iMonthShow` `0x809F420`): u8 bit 0 valid, bits 1–7 year − 2000; u8 month; u16 coins, service, players, market, simple-mode players.

## soundset.bin (8 × u32)

`sdlmixer_iIgs036Read` `0x8060D20`, `sdlmixer_vVolumeCheck` `0x8060C50`; also backed up in `gamesetbackup.db3` (SQLite, table `gameset`).

| Index | |
| --- | --- |
| 0 | (not read by the volume code) |
| 1 | day start, half hours |
| 2 | day game volume |
| 3 | day attract volume |
| 4 | night start, half hours |
| 5 | night game volume |
| 6 | night attract volume |
| 7 | (not read by the volume code) |

## storename.dat (32 bytes)

`ime_iStoreNameInit` `0x8089FC0`, `ime_iRestoreDefaultStoreName` `0x808BF70`.

| Offset | Type | |
| --- | --- | --- |
| 0 | char[11] | place (Big5; default `IGS`) |
| 11 | u8 | province |
| 12 | char[18] | store name (Big5) |
| 30 | u16 | index into `store_list.ini` (29-byte entries) |

## netsetting.dat (111 bytes)

Read by `system/net/net` (`OpenSetFile` `0x8048564`, `Select_Connect` `0x8048B44`).

| Offset | Type | |
| --- | --- | --- |
| 0 | u8 | mode: 0 DHCP (`dhclient`), 1 static (`ifconfig`, `route`), 2 PPPoE (`option.s`) |
| 1 | char[16] | IP |
| 17 | char[16] | netmask |
| 33 | char[16] | gateway |
| 49 | char[31] | PPPoE account |
| 80 | char[31] | PPPoE password |

## keyerror.dat

`Igs036_iKeyTestInit` `0x807DC20` / `Igs036_iKeyTestSave` `0x807DF30`: text lines `KeyButtonActMode`, `KeyButton` (5 values: OK and the four arrows) and `KeyNumberActMode`, `KeyNumber` (12: the keypad), comma-separated. `KeyButton` and `KeyNumber` count credits without a press (4 cross a button out, [[We Dance Online 2]]). With three or fewer of the four lines the loader clears everything.

## gameset.bin (24 bytes)

Six u32; nothing in `wedo`, `poweron` or `system/net/net` reads it (the coin and volume settings live in the IGS027A and `gamesetbackup.db3`).

## igs-assets

`wedobook` (EXTRACT also writes the decrypted `book.bin`), `wedosound`, `wedostore`, `wedonet`, `wedokeyerr`, `wedogameset`: `index.json` with every field named as above.
