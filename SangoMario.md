Three Kingdoms lamp-chase betting game (小玛丽 style), E2100, 2011.  Never dumped:
recovered from leftovers on a Westtrip disk.

| Key | Action |
| --- | --- |
| `5` | coin (+10 credit, `SANGO_COIN`) |
| Q W E R T Y | bet on GuanYu, XiahouDun, MengHuo, LuBu, ZhangFei, HuangZhong |
| A S D F G H | bet on HuaJi, SheMao, TianGong, GuanDao, LingDao, YaBang |
| X | take the bets back (while bets are open) |
| Tab | show or hide the player panel |

**Status: playable** (`sangomario`, both loaders, about 50 fps): betting
countdown, the lamp run, wins, history, coin and bet sounds.  The ASIC's side is
re-implemented, so **the odds are made up**.  Lost with the old filesystem: the
twelve `Award*` banks (the win animations; the odds badge still shows),
`Loading.rom`, the title animation and 36 of the 120 sounds.  The jade seal
(the jackpot) plays its lamp run and dragons, then waits on the lost banks; the
plugin leaves it out unless `SANGO_SEAL_RATE` asks for it.

## Recovery

Westtrip MD018CN (and MD108CN, the same bytes) were imaged over an older ext3
filesystem from a build machine (created 2011-12-06, 4 KiB blocks, about 7.6 GB,
starting at disk sector 771,120).  The part past today's p3 data survives in p3's
free space: kernel sources and two copies of this game's directory.  The inode
tables for those files lie past the disk's end, so the files were carved by
following their ext2 indirect blocks.  Names come from the surviving directory
blocks: the sound directory names its 120 WAVs in creation order, and the second
copy holds the same files in sorted order.  `.rom` files end at `FILE_END`; their
names come from the game's load calls.

| File | State |
| --- | --- |
| `SangoMario` | complete, plain i386 ELF (3,018,324 bytes) |
| `asic36.bin` | complete (two copies agree); read at boot, not used |
| `system/ChineseFont16.fon` | complete (two copies agree) |
| `sound/*.wav` | 84 of 120, asset-encrypted |
| `action/` | `SysFont`, `TestMark`, `UserInterface`, `Background1..3`, `Jackpot`, `Effect`, `Option`, `IOTest` |

Asset mask `d6467a35a3f0567e9770edd09d26564e` ([[Keys]]).  The set is a folder
of these files under `/SangoMario`, with `TestMark.rom` copied to the lost
`Loading.rom` and `Award1..12.rom` (the game refuses to start without them), and
the game's runtime libraries from Ocean Party's root (`libSDL_mixer`, `libmad`,
`libstdc++`, `libgcc_s`, `libz`, Ogg/Vorbis) for the Windows loader.  The list
entry has no disk.

## Protection

The E2100 batch transport ([[E2100 Protection]]): header `payload << 7 | n`,
body `[running checksum, payload, headers]`, one running checksum shared by both
directions.  The P2A loader's boot handshake; `asic36.bin` is read but not
uploaded.

- **Cipher:** RC4 per direction keyed with a 32-bit key as 4 little-endian
  bytes, the stream kept between batches (Ocean Party's).  First keys
  `0x82675251` (ASIC → game) and `0x80678267` (game → ASIC).
- **ASIC re-key:** message 3 word 8 = next header index | 24-bit key << 8; the
  game re-keys before reading the next batch.
- **Game re-key:** message 12 word 2, the same layout; the game switches after
  sending.  Until its first re-key it announces the low 24 bits of its 32-bit
  first key (no switch).

### ASIC → game

| Type | Data |
| --- | --- |
| 1 | 24 words: assert text (the game prints it and stops) |
| 2 | version text (`36Ver`, `RomVer`) |
| 3 | status: word 0 bits 0–5 step, 6–9 stage, 10 sound, 11 music, 12 release (below); word 1 the betting countdown in frames (`/ 60 % 100`); words 2–7 per seat: error and pay-mode nibbles (0 = fine); word 8 next index and key |
| 7 | history, 20 words newest first: byte 0 symbol, 1 odds, 2 seal (40 + n, 255 none); then 5 words of flags |
| 8 | operator menu data, sub-typed by word 0 (pages: record, test, system, adjust, time, password, debug) |
| 9 | sound: `0x02000000 | id` |
| 11 | result: symbol, odds, seal, seal odds |
| 4, 5, 6, 14 | per-seat and bookkeeping blocks; this build never reads them |

Sound ids: 0–4 ButtonSound, 5 Take, 6 CoinIn, 7 KeyIn, 8 KeyOut, 9–17
BetSound_01–09, 18–22 award music and sounds, 23 BonusMusic, 24 ErrorSound.

### Game → ASIC

| Type | Data |
| --- | --- |
| 12 | heartbeat: byte 0 bits 4–6 state, bit 7 a flag; bytes 1–6 the date and time; byte 7 the countdown left; word 2 next index and key |
| 13 | the PC keyboard as a bitmap (operator tools) |
| 7 | the result was read (stage 1 step 36) |
| 10 | bets closed (stage 2 step 3) |

### Symbols

The ASIC's symbol index → the game's model (`IgsIo::GetSymbolType`): 0 GuanYu,
1 XiahouDun, 2 MengHuo, 3 LuBu, 4 ZhangFei, 5 HuangZhong (heroes); 6 HuaJi,
7 SheMao, 8 TianGong, 9 GuanDao, 10 LingDao, 11 YaBang (weapons); 12 YuXi, the
jade seal.

## Screen flow

The game follows the ASIC's (stage, step) only when its own scene is done and its
state is 0; status bit 12 holds that state at 0.

| Stage | Scene |
| --- | --- |
| 1 | the draw; at step 36 the game takes history entry 0 as the result |
| 2 | betting: step 1 runs the countdown from word 1; step 3 closes bets |
| 3 | the lamp runs to the result; the win badge |
| 4 | the jade seal's bonus (waits on the lost `Award` banks) |
| 7 | the result joins the history |
| 8 | operator menu, the step is the page |
| 0, 6, 9 | idle, an effect, a menu exit |

## The loader's controller

`games/sangomario/sangomario.c`: rounds of 1 → 2 → 3 → 7 with a made-up odds table
(heroes 40, 30, 25, 20, 15, 10; weapons 5, 5, 5, 4, 3, 2; draws weighted by
1 / odds), one keyboard player, credits and bets in an on-screen panel (the
cabinet's seats are the ASIC's own).  Tunables in the list entry.

## Open

- The real odds, the six seats' panels, the operator menu (message 8).
- The jade seal's bonus (stage 4) without the `Award` banks.
