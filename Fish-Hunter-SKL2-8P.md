E2200 eight-station fish shooter: [[Fish Hunter SKL2]]'s game (16 fish, bets to 30, the searchlight) for an eight-player cabinet, with a Sentinel HASP key in place of the Sentinel Keys dongle. The IGS036 firmware isn't dumped; the loader rebuilds catches, chance games and payouts as for [[Fish Hunter 6]], and the odds are not the cabinet's.

Coin / key-in / payout rules, the operator menu and the options are [[Fish Hunter SKL2]]'s.

Status: playable through the loader on both front ends (plugin `games/fishhunter6`, variant `skl2_8p`).

## Versions

| Version | Id (`hash/e2200.xml`) | ROFS profile | Executable |
| --- | --- | --- | --- |
| M801CN | `fishhunterskl2_m801cn` | `fishskl2_8p` | 3,403,004 bytes, assembled at boot, FPGA-encrypted |

## Keys

Stations are numbered as the cabinet labels them (the I/O test page): 1–3 along the bottom, 4 right, 5–6 top, 7 top left, 8 left.

| Station | Turn | Up / down | Fire | Bet | Coin | Key-in | Key-out | Payout |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1–6 | as [[Fish Hunter 6]] | | | | | | | |
| 7 | `,` `.` | `;` `/` | `P` | `C` | `1` | F3 | `` ` `` | `\` |
| 8 | KP7 KP9 | KP/ KP* | KP+ | KP− | `2` | F4 | Backspace | `'` |

F2 the operator menu (Test), F1 the key help.  The menu's password is the settings' eight digits (all zeros with the plugin's defaults).

## The disk

The E2200 layout "63" of [[Disk Formats]] ("Variant: E2200 fish and shooter disks").

**Boot:** stage 1 `/usr/bin/x86ld __KERNEL__ "-no-print -FHSKLv2"` writes `/mnt/head` (p3 sector 1,921,665) and `/mnt/GECA` (p3 sector 1,910,562 + `/sbin/smbclient`); GECA cats the head and the pieces `/usr/lib/libshadow<d>.so`, `d` in `851462739` (`cut`, `s` 5 +3, `t` 32 −2), into `/FishSKLv2-8p/fish`; the kernel FPGA-decrypts it into `/FishSKLv2-8pBin/FHSKLv2-8p`; p3 is mounted on `/FishSKLv2-8p`.  `/etc/X11/IGS` starts the HASP daemons and loops `./FHSKLv2-8p`.  The set does the same with `assemble` (`head_cipher fpga`) and `decrypt`.  Sounds and animations are FPGA-encrypted (`asset_mask`).  Keys: [[Keys]].

## Protection and runtime channel

- **HASP key** (feature 2), [[Crazy Shoot]]'s layout: read-only file `0xFFF5`, 40 bytes, `hasp_decrypt`ed: 0..15 the asset key, 16 / 20 the game's and the chip's first keys, 24 the running sum's start, 28 / 32 / 36 three words.  The client is linked in; the plugin replaces its six entries (`igs_core.hook`) with a key holding invented values.
- **Loader:** `P2A_LoaderAdv` with the image embedded (`E2100_HS_ADV`).
- **Runtime:** SKL2's channel and messages, widened to eight stations:

| | SKL2 (6 stations) | SKL2 8P |
| --- | --- | --- |
| Inputs (2) | 10 bytes, Test bit 78 | 16 bytes, Test bit 104; station p bits 8p+0..5 |
| Credits (6) | 13 words, register 12 | 17 words: coin flags 0..7, credits 8..15, register 16 |
| Version (4) | 5 words | 7 words (5, 6 unused) |
| Errors (15) | 12 words | 14 words |
| Payout (18) | 12 words | 16 words: coins 0..7, tickets 8..15 |
| Chance games (23) | six nibbles, prizes in words 1..3 | eight nibbles, prizes in words 1..4 |
| Golden fish (26) | 7 words | 9 words |
| Game state (5) | 13 words: bets 1..6, date 7, register 11, key 12 | 15 words: bets 1..8, date 9, register 13, key 14 |
| Catch asked (13 / 25) | player << 16, weapon << 8, level | player << 18, shot << 8 (10 bits), level |
| Catch answer (14) | player << 16, weapon << 8 | player << 16, shot << 6 |
| Push-to-pay, next key, asset key | 37, 42, 43 | 38, 43, 44 |
| Check words | chip → game 45 (dongle 188..196) | chip → game 46 (HASP 28..36) |
| MAC | game → chip 44 | game → chip 45 |

### Books

`RecordPC`, 567 words: 24-word rows (total 0..7, this period 8..15, last period 16..23): 0 credits in, 24 credits out, 48 coins in, 96 coins out, 120 key-in, 144 key-out, 168 tickets out, 192 played, 216 won, 240 shots; chance blocks of 16 (times, won) from 312: lucky wheel, fish-hunt task, depth bomb, super golden fish; 376 / 377 jackpot fish and their win; 378 / 386 the searchlight, 394 its golden fish; 395 / 396 play and on time; 398 days kept − 1, 399.. dates, 441 / 483 / 525 per day credits in, out, tickets.  The pages show the stations in label order (columns 1..8 = stations 0, 6, 1, 5, 3, 7, 4, 2).

## Useful addresses

| Address | What |
| --- | --- |
| `0x806D060` | main init: HASP reads, card, version, message 46 check, asset key |
| `0x8066E10` | card: chip image (`0x82D4D20`, `0x90000` bytes), keys 20 / 16 |
| `0x8065240` | receive: register, XOR, running sum |
| `0x80653E0` | chip → game messages |
| `0x80660A0` | game → chip messages |
| `0x806A960` | HASP client thread (`THaspKeyPro`) |
| `0x808A380` | total book page |
| `0x8288340` | station key table |
