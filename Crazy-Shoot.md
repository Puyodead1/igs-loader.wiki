E2100 three-station prize shooter (疯狂射击): rope-hung prizes, a balloon round, the lucky wheel and the bonus board, collection tasks and gold bullets.  A Unity 4.1.2 player (`/ShootBin/CrazyShoot`) on its own kernel (`CrazyShoot-OS`); the chip is reached through a Unity plugin, `libPcShareram.so`, with a Sentinel HASP key client linked in.  The IGS036 firmware isn't dumped; the loader runs the developers' own stand-in for it (below).

Status: M100CN playable on both front ends (plugin `games/crazyshoot`).

## Controls

| Station | Aim | Shoot 1 / 2 / 3 | Coin | Key-in | Service |
| --- | --- | --- | --- | --- | --- |
| 1 | arrows | Ctrl / Alt / Space | 5 | F5 | F9 |
| 2 | R F D G | A / S / Z | 6 | F6 | F10 |
| 3 | I K J L | B / V / N | 7 | F7 | F11 |

F2 the operator menu (its buttons are station 1's shoot 1 / 2 / 3: up, down, confirm; the settings' password is `00000000`; the records are its third page), F1 the key help.  The game never reads its records key (`KEY_RECORD`, 79).

Options: `CS_BULLETS` starting bullets per station ([Testing]).

## The disk

| Partition | LBA, sectors | Contents |
| --- | --- | --- |
| p1 | 63 + 24,129 | boot: the kernel `CrazyShoot-OS` |
| p2 | 24,192 + 352,800 | `igs_rofs` root (profile `crazyshoot`); `/usr/lib/libjdf<d>.so` the executable's pieces |
| p3 | 440,496 + 3,278,016 | IGS_SHFS on SquashFS 4 (LZO) at `/CrazyShoot`: `ShootRope_Data/` (the Unity data, Mono, `Plugins/libPcShareram.so`), `asic36.bin`; the executable's head and GECA in raw sectors |
| p4 | 376,992 + 63,504 | ext3, `/CrazyShoot/ScreenCutOff` |

Boot: the kernel mounts p3 and p4, runs stage 1 `/usr/sbin/pegan` (as `/usr/bin/urcod __KERNEL__ "-no-print -CrazyShoot"`), whose GECA assembles `/ShootBack/CrazyShoot`, and `/usr/bin/robn /ShootBack/CrazyShoot /ShootBin/CrazyShoot Ny35TtMaPq29AoLL` decrypts it with the FPGA.  `/etc/X11/IGS` starts the HASP daemons (`aksusbd`, `winehasp`, `hasplmd`), links `CrazyShoot_Data` and `asic36.bin` into `/ShootBin` and loops `./CrazyShoot`.  Formats: [[Disk Formats]]; keys and masks: [[Keys]].

## Protection and runtime channel

`libPcShareram.so` (not stripped) carries the chip library: `P2A_LoaderAdv` (`E2100_HS_ADV`, the image `A36ROM` in the plugin) and Fish Hunter 6 M607CN's channel: `[running sum, payload, headers]`, XOR per word, message 5 words 11 / 12 the game's next header register and key, message 6 word 12 the chip's register, 0x1C (once) the chip's next key.  The first keys (HASP bytes 16 and 20) and the sum's start (24) come from the HASP key.  The C# side calls it through `v36Lib_*` (`A36.cs`).

**Game → chip:**

| Type | Words | |
| --- | --- | --- |
| 3, 7, 0x0B, 0x24 | 1 | version, settings, records, buffers wanted |
| 5 | 13 | state; per station the shots of the frame as base-100 digits `bet + 10 * type` (0 main, 1 balloon, 2 / 3 their gold bullets; bet 1, 0 for gold); date; next register, key |
| 8 | 1 | default settings |
| 9 | 29 | settings |
| 0x11 | 1 | reset all (answer 0x12) |
| 0x16 | 1 | close the period |
| 0x1E | 4 | payout `[station, cause (6 rope, 7 gold rope, 8 collection, 9 balloon, 10 wheel, 11 bonus), tickets, score]` |
| 0x20 | 5 | the book's term times (answer 0x21) |
| 0x23 | 2 | bullets added by the PC |
| 0x26 | 4 | rope hit, normal bullet `[gift, hits, station, guid]` |
| 0x27 | 4 | rope hit, gold bullet `[gift, station, guid, 0]` |
| 0x28, 0x29 | 2 | balloon hit, normal / gold `[station, guid]` |
| 0x2D | 3 | gold-bullet award? `[999, gift, guid]` |
| 0x30 | 3 | HASP bytes 28..39 |
| 0x0E, 0x0F, 0x13, 0x1A, 0x1B, 0x22 | | lamps and counters, payout set-up, tests, debug, the hour |

**Chip → game:**

| Type | Words | |
| --- | --- | --- |
| 2 | 3 | 80 key bits (`A36.IO_KEY`) |
| 4 | 5 | version: fuses, 8 chars, 8 chars |
| 6 | 13 | coins toward a credit ×6, bullets ×6, the chip's register |
| 0x0A | 29 | settings |
| 0x0C | 338 | records |
| 0x0D | 12 | errors |
| 0x10 | 12 | tickets still to pay ×6 |
| 0x12 | 1 | reset done |
| 0x1C | 1 | the chip's next key |
| 0x1D | 16 | the FPGA file cipher's key |
| 0x1F | 1 | a credit was added (station) |
| 0x21 | 5 | term times |
| 0x25 | 174 | the buffers (`BUFFER_STC`, word per field) |
| 0x2A | 6 | a hit's answer: rope `[3 / 4, guid, breaks, chance, wheel odds (9 = bonus), bonus index]`, balloon `[5, guid, tickets]` |
| 0x2B | 32 | `[0, wheel ×10, bonus ×21]` prize tables |
| 0x2C | 25 | collection: per-station "new" digits, toys 3 × 6, gates ×3, odds ×3 |
| 0x2E | 2 | gold-bullet award `[0..3, guid]` |

Settings (29 words): 0 free play, 1 prize (0 score, 1 tickets), 2 coin rate (1..3 coins a credit), 3 ticket rate (1:3 .. 1:50), 4 bullets a credit (3..20), 5 bonus top, 6 console rate, 7 shoot time limit, 8 / 9 volumes; 13..20 and 21..28 two passwords.  Records: 18-word rows (total, period, last period) for coins in, tickets out, service, mercy; a 40-day and a 12-month book.

## The HASP key

Feature 18.  The plugin's `THaspKeyPro` reads read-only memory (`0xFFF5`): bytes 0..39 through `hasp_decrypt` (16 the game → chip key, 20 the chip → game key, 24 the running sum's start, 28..39 sent in 0x30), and the C# side bytes from 40 (`b36Lib_AskData`): byte 0 sets the balloon round, `b × 10 − 10` seconds, which must be 30 (`BalloonManager.MaxTime`).  The loader hooks `hasp_login`/`logout`/`read`/`write`/`encrypt`/`decrypt` in the plugin when Mono loads it (`igs_core.hook_lib`), with memory of its own: decrypt and encrypt are the identity on what it stores.

## What the plugin rebuilds

`Assembly-CSharp.dll` carries the developers' PC-only stand-in for the chip (`FakeServer`: `Buffer`, `FakeChanceGenerator`, `SystemSetting`), unused on the cabinet.  The plugin ports it:

- **Buffers.**  Each normal shot adds its ticket value (coin rate × ticket rate / bullets a credit) to six per-station buffers in the ratio 700 main, 50 gold bullets (shared), 160 collection, 60 wheel, 30 bonus; misses move main buffer into a recovery buffer that refills wheel, main or bonus.
- **Rope breaks.**  A gift's hits to break come from its ticket value; a hit breaks it at `1024 / hits`, adjusted by the main buffer's state, or always past twice the count.  A break may open the bonus (its cycle run out and the buffer able to pay its odds) or the lucky wheel, and pays the gift's tickets out of the buffer.
- **Balloons** pay 5, 7, 11, 15 or 30 × the bullet's value.  **Gold bullets** (5, 10, 15) are awarded while the shared buffer can pay them; their hits pay out of it.
- **Collection**: six toys per station, a gate and odds (×1..3) from the collection buffer, renewed after each collection payout; the wheel and bonus odds are drawn again after they pay.
- Coins (coin rate) buy bullets; the attendant's key-in and the PC's credit add a credit's bullets (books: service); tickets pay out one per 100 ms.

## Useful addresses

| Address | What |
| --- | --- |
| plugin `0x32C62` | `iPcShareRam_MainInit`: chip image, HASP keys |
| plugin `0x328E7` / `0x326F7` | send / receive (XOR, running sum) |
| plugin `0x316B4` | chip → game messages (`_vCmdProc`) |
| plugin `0x330B6` | game → chip messages (`vPcShareRam_CmdTo36`) |
| plugin `0x30490` | `THaspKeyPro::ThreadMain` |
| `A36.cs`, `FakeChanceGenerator.cs`, `Buffer.cs`, `SystemSetting.cs` | the C# side and the developers' chip |
