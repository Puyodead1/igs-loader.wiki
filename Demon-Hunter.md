E2100 four-station monster shooter (捉鬼特工) on Fish Hunter 6's protocol and kernel family (`DemonHunter-OS`). The IGS036 firmware isn't dumped; the loader rebuilds catches, the three station games, the pumpkin bonus and payouts as for [[Fish Hunter 6]], and the odds are not the cabinet's.

Keys, operator menu, coin / key-in / payout rules, books and the options (`FISH_RTP`, `FISH_CHANCE`, `FISH_CHANCE_KIND`, `FISH_CREDITS`) are [[Fish Hunter 6]]'s; stations 5 and 6 are unused. `FISH_CHANCE_KIND` 1..3 starts a station game, 4 the bonus.

Status: M202CN and M100CN playable through the loader on both front ends (plugin `games/fishhunter6`, variants `demon` and `demon100`). M102CN_A38 is an E3000 disk (below).

## Versions

| Version | Id (`hash/e2100.xml`) | Variant | Executable | Assets |
| --- | --- | --- | --- | --- |
| M202CN | `demonhunter_m202cn` (parent) | `demon` | 2,690,696 bytes, stripped | FPGA-encrypted (`asset_mask`) |
| M100CN | `demonhunter_m100cn` | `demon100` | 2,651,560 bytes, stripped | FPGA-encrypted, its own mask |
| M102CN_A38 | none | | | |

## The disk (M202CN, M100CN)

| Partition | LBA, sectors | Contents |
| --- | --- | --- |
| p1 | 63 + 48,321 | boot: the kernel `DemonHunter-OS` |
| p2 | 48,384 + 352,800 | `igs_rofs` root (profile `demonhunter`) |
| p3 | 460,656 + 3,257,856 | SquashFS at `/Zombie`: `action/`, `sound/`, `zombie`, `asic36.bin` |
| p4 | 401,184 + 59,472 | ext2, `/Zombie/ScreenCutOff` |

`/etc/X11/IGS` mounts p3 and p4, starts Xorg and loops `./zombie` in `/Zombie`. The executable is not encrypted. ROFS layout: [[Disk Formats]]; keys and masks: [[Keys]].

## M102CN_A38

Not an E2100 disk: its 8 GB layout is the E3000 `_a38` sets' (Ocean King 2, Golden Decision): MBR and an embedded GRUB 0.97 stage 1.5 (stock but for the install patches), p1 at LBA 18,436 an ext2 `/boot` with GRUB's `stage2` and a `menu.lst` booting `/bzImage` with `/ramdisk`, which p1 doesn't hold. LBA 2,048..18,431 (8 MB) is high-entropy, p2 (LBA 65,536, 3.6 GB) is encrypted per sector (no repeated 16-byte blocks; plaintext residue at 192 MB and in its last 64 MB), p3 an empty FAT16. No plain code on the disk decrypts either region, so there is no kernel or game to run.

## Protection and runtime channel

The P2A loader as Fish Hunter 6 (upload key `Open pccard0 ok!`, `./asic36.bin` read and the embedded image used; `E2100_HS_NOSUM`).

M607CN's `6p` channel ([[Fish Hunter 6]]): `[running sum, payload, headers]`, XOR per word with keys `0xCD4CABED` (chip → game) and `0xADECB0A7`, header registers and keys re-announced in messages 5 / 6. Message numbers from 24 up are one lower than M607CN's in both directions:

| | Game → chip | Chip → game |
| --- | --- | --- |
| below 24 | M607CN's | M607CN's |
| 24 | the bomb's catch (M607 25) | |
| 25 | | big-game counts (26) |
| 26, 27, 28 | big-game report, chance over, test data (27..29) | |
| 30, 31 | default settings, close the period (31, 32) | |
| 33 | bonus hits (34) | |
| 34 | | bonus result `[station, small, big]` (35) |
| 36 | | push-to-pay (37); M100CN ignores it |
| 41 | | next key (42); M100CN: 40 |
| 42 | | asset key, 16 words (43), the FPGA AES key; M100CN has none |

Both count the catch messages in four words of bytes: M202CN 14 kinds (1, 2, 4, 3, 20, 50, 70, 30, 40, 10, 5, 100, 200, 120), M100CN 13 (the same without the last). M100CN's reset (20) carries no word.

## Chance games and the bonus

Message 23's per-station kind: 1, 2, 3 are the station's own games (1 the card pick), 4 the bonus. A station game is taken within 10 s or times out; each game ends with chance over `[station, win]` then `[0, 0xFF0F]`. Kind 4 on any station, with no station game running, starts the bonus for every station holding 4: whack-a-pumpkin, small pumpkins 10, big ones 300..1000 (× the bet). The bonus reads message 25 (per station the big pumpkins, word 6 the total), reports each hammer hit in 33 `[station, small hit, big hit]` and pays what 34 returns. It ends with chance over for every station and `0xFF0F`.

## What the plugin rebuilds

As [[Fish Hunter 6]], with the game's fish values in the catch odds (`RTP / value`); station games pay what the game reports at their end × the bet; the bonus pays half the small pumpkins hit and, at 15 %, a big one.

## Useful addresses

| Address | What |
| --- | --- |
| M202 `0x80660E0` | channel start-up: chip image, keys |
| M202 `0x80653B0` | chip → game messages |
| M202 `0x80649C0` | game → chip messages |
| M202 `0x80759E0` | station game timer (AssignGame) |
| M202 `0x8086780` | the bonus |
| M202 `0x82CFB80` | fish table, 28 bytes per kind, value at +12 |
| M100 `0x8065EB0` | channel start-up |
| M100 `0x80650C0` | receive: register, XOR, running sum |
| M100 `0x8065260` | chip → game messages |
| M100 `0x8064870` | game → chip messages |
| M100 `0x82C6320` | fish table, 24 bytes per kind, value at +12 |
