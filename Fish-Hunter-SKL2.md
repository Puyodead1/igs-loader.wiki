E2100 six-station fish shooter: Fish Hunter SKL's game with 16 fish (up to 500 × the bet), bets up to 30 and a new chance game, the searchlight. Behind it: a Sentinel dongle, a new chip loader and an executable that exists only after boot. The IGS036 firmware isn't dumped; the loader rebuilds catches, chance games and payouts as for [[Fish Hunter 6]], and the odds are not the cabinet's.

Keys, operator menu, coin / key-in / payout rules and the options are [[Fish Hunter 6]]'s, plus `FISH_CHANCE_KIND` 6 (the searchlight).

Status: playable through the loader on both front ends (plugin `games/fishhunter6`, variant `skl2`).

## Versions

| Version | Id (`hash/e2100.xml`) | Kernel, ROFS profile | Executable |
| --- | --- | --- | --- |
| M105CN | `fishhunterskl2_m105cn` | `FishSKL2-OS` (bzImage in p1), `fishskl2` | 3,091,292 bytes, assembled at boot, FPGA-encrypted |

## The disk

| Partition | LBA, sectors | Contents |
| --- | --- | --- |
| p1 | 63 + 24,129 | boot: LILO's sector map and the kernel (no usable filesystem: the "Game Image" text sits where the superblock would) |
| p2 | 24,192 + 352,800 | `igs_rofs` root (profile `fishskl2`): `/sbin/spfdisk`, `/usr/sbin/grub`, `/usr/lib/libqtx1..9.so`, `/bin/bzcat`, `/boot/boot.b` (the chip image) |
| p3 | 436,464 + 3,282,048 | SquashFS at `/FishSKLv2`: `action/`, `sound/`, `system/`, `FishHunterSKLv2 -> /FishSKLv2.bin/FishHunterSKLv2`; the executable's first KiB at p3 sector 1,921,665 and the GECA stub's at 1,911,234, past the SquashFS |
| p4 | 376,992 + 59,472 | ext2, `ScreenCutOff` |

**Boot** (the kernel's init, E2000 style; [[Disk Formats]]):
1. ramfs on `/mnt`; stage 1 `/sbin/spfdisk __KERNEL__ "-no-print -FHSKLv2"` writes `/mnt/head` (1 KiB at p3 sector 1,921,665) and `/mnt/GECA` (1 KiB at p3 sector 1,911,234 + `/usr/sbin/grub`, an ELF).
2. `/mnt/GECA` mounts a ramfs at `/FishSKLv2` and cats `head` and the pieces `/usr/lib/libqtx<d>.so`, `d` in `137865429`, into `/FishSKLv2/fish`; each piece in Speed Rider's `cut` mode, `s` 6 (+2), `t` 30 (−1).
3. A tmpfs on `/FishSKLv2.bin`; `/bin/bzcat /FishSKLv2/fish Start_FishSKL-v2` FPGA-decrypts the result into `/FishSKLv2.bin/FishHunterSKLv2`.
4. p3 squashfs on `/FishSKLv2`, p4 on `ScreenCutOff`; `/etc/X11/IGS` copies `/boot/boot.b` to `/FishSKLv2.bin/asic36.bin`, starts the Sentinel daemon and loops `./FishHunterSKLv2`.

The set does the same with the build steps `assemble` (feature `head_cipher fpga`: the pieces are the encrypted file) and `decrypt` (`exe_mask`). Sounds and animations are FPGA-encrypted (`asset_mask`). Keys: [[Keys]].

## Protection and runtime channel

- **Dongle:** SafeNet Sentinel Keys, its client linked in ([[Fish Hunter Final 6]]): data object 47, decrypted 16 bytes at a time by AES feature 43. Bytes 0..15 the asset key (to the FPGA), 16 / 20 the game's and the chip's first keys, 24 the running sum's start, 188 / 192 / 196 three words. The game reads it before it opens the card, and hangs if a read fails. The plugin's dongle holds `0x80678267` / `0x82675251`, sum 0 and invented words.
- **Loader (`P2A_LoaderAdv`):** after the reset hello the host sends `(r ^ 0xAA55AA55, r)`, four session keys at BAR1 `0x108..0x114` and key 0 ^ 2 at `0x118`, and fills BAR1 words 0..7 with `0xAA55AA55`. Each ASIC command comes masked in the mailbox and plain in BAR1 words 0..7; the session key `k` is the one for which the first command ^ `k` = `0x55AA55AA`.

| ASIC command | Host reply | |
| --- | --- | --- |
| `0x55AA55AA` | `0x5A5A5A5A` | ready |
| `0x11223344`, `0xAABBCC00`, `0xAABBCCDD` | `0xAA55AA55` | retry (counted, at most 5) |
| `0x55555555` | `0xAAAAAAAA` | |
| `0xA0A0A0A0`, `0xA5A5A5A5`, `0x5A5A5A5A`, `0xFFFF0000` | `0xAA55AA55` | |
| `0xAAAA5555` | upload | the 0x90000-byte image: a 64 KiB header with the key blocks, then eight 64 KiB pages by CRC (`0x12345678`, page) → (`0x87654321`, crc), then (`0x5555AAAA`, size) |
| `0xAA55AA55` | `0xFFFF` | done: word 1 ^ `k` must be the upload's sum (none: 0); a dummy 64 KiB FPGA crypt first |

The machine skips the upload: ready, then done (`E2100_HS_ADV`).

- **Runtime:** M607CN's `6p` channel ([[Fish Hunter 6]]): XOR keys, running sum (a mismatch hangs the game), header registers and keys re-announced in messages 5 / 6 / 42. Differences:

| | M607CN | SKL2 |
| --- | --- | --- |
| Catches (13 / 25 → 14) | 13 kinds, 4 words | 17 bytes, 5 words (16 fish, byte 16 never a fish) |
| Chance games (23) | 12 words: kinds, prizes | 4 words: six 4-bit kinds in word 0, six 16-bit prizes in words 1..3 |
| Chance kinds | 1, 3, 4, 5 | + 6 the searchlight: every station in play; hits report as 34, the end as 28 per station and `0xFF0F` |
| Game → chip 44 | | the MAC (as Plus 6P's 45) |
| Game → chip 46 | | the dongle's words 188 / 192 / 196 |
| Chip → game 45 | | three words; the game compares them with dongle words 188 / 192 / 196 at boot and hangs on a mismatch |
| Asset key (43) | `Fish6PHunterV2.0` | dongle bytes 0..15 |

### Settings

As [[Fish Hunter 6]], with: word 2 maximum bet 1..10 (9 = 20, 10 = 30); word 4 coin rate 0..6: 1:1, 1:2, 1:3, 1:4, 1:5, 1:10, 2:1 (`CoinRate` `0x8257660`); word 5 the weapon type.

### Books

`RecordPC`, 433 words: M607CN's rows 0..247, then

| Word | Item |
| --- | --- |
| 248, 254 | searchlight: times, won (6 words each); 260 beside the total: its golden fish |
| 261, 262 | play and on time, seconds |
| 264 | days kept − 1 |
| 265.. | 42 dates `yyyymmdd`, newest first |
| 307, 349, 391 | per day: credits in, credits out, tickets out |

## What the plugin rebuilds

As [[Fish Hunter 6]], with SKL2's fish values (1, 2, 4, 3, 20, 50, 70, 30, 40, 10, 5, 100, 150, 500, 120, 250) in the catch odds, the searchlight (10 % of the chance games: golden fish 500..1000 × the bet), the dongle and message 45.

## Useful addresses

| Address | What |
| --- | --- |
| `0x806D720` | main init: dongle reads, card, MAC, version, message 45 check, asset key |
| `0x8066DF0` | card: chip image (`0x829A3C0`, `0x90000` bytes), keys |
| `0x8094A80` | `P2A_LoaderAdv` handshake and upload |
| `0x80650E0` | receive: register, XOR, running sum |
| `0x8065280` | chip → game messages |
| `0x8066220` | game → chip messages |
| `0x806ABA0` | dongle client thread (objects 47, 48, AES 43) |
| `0x822EAFA`.. | Sentinel client API entries |
| `0x808C0C0` | total book |
| `0x808E670` | system settings page |
| `0x832AA00` | fish table, 36 bytes per kind, value at +10 |
