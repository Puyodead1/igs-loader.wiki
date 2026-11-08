Motorbike racer, E3000, 2011 (M-101CN; FA build M-100FA).  Its own C++
engine (`sr::` classes, Ogre 1.6.1, Cg, OpenAL Soft, zziplib), Lua for data
and some pages.  Not the Speed engine of [[Speed Driver 3]].

| Key | Action |
| --- | --- |
| `5` | coin (2 per game) |
| `1` / Enter / Space | start, nitro, OK |
| Up | throttle |
| Down | both brakes |
| `B` | rear brake |
| Left / Right | lean |
| `X` | red line (infrared sensor) |
| W / S / A / D | panel up / down / left / right |
| F2 / `9` | test / service |
| F1 | hide the key help |

**Status: playable** (`speedrider2`, Windows loader): attract, coins, story
mode, a race with AI riders, the continue screen.  `speedrider2fa` runs the
same plugin.  Not done: member card, link play (RakNet), lamp board and card
dealer (write only).

## Set

Disk: p2 a keyed Game Image root (profile `speedrider2`, [[Disk Formats]]),
p3 SquashFS on `/SR2`, p4 ext on `/SR2/rewrite` (FA: p4 on `/SR2`, p3 on
`/SR2/rewrite`).  `/etc/X11/IGS` runs `cd /SR2/bin_linux; ./speedrider2`.
Scripts `*.lua.enc`: FPGA cipher, mask per build ([[Keys]]).

## Protection

`/dev/pccard0` is the E2100 card in ring mode (as [[Speed Driver 3]]).  Boot:
the session ladder (`P2A_LoaderAdv_iLoadDataPointer`); the 512 KiB chip image
is linked into the executable (upload key per build, [[Keys]]); `sr2.bin` on
disk is unused.

A command the game waits on carries bit 31 (`cmd | 0x80000000`) and wants
its action with the bit; commands 0 and 3 get an action without it, which
unlocks the game's chip mutex.  Every action feeds a watchdog (100 frames).

| Cmd | a | In | Out |
| --- | --- | --- | --- |
| 0 | random | 0..11 random words, per frame | ack |
| 3 | 0 | AI setup `[x, y] x1000` | ack |
| 3 | 1 | per AI rider `[id, speed error, throttle, brake] x1000` | action 3 value 1: per rider `[id, throttle, brake] x1000` |
| 4 | -1 / off | FRAM read `[off, len]` / write | words / - |
| 6 | 0 | - | 16-byte FPGA key |
| 7 | 0 | - | fuses, versions, word 6 version (CN 101, FA 100), words 7.. region letters |
| 8 | 0 | 11 output words (lamps, meter) | 21 words, RC4 |
| 8 | 2 / 3 | - | - / 2 counters |
| 9 | 0 / 1 | member card protection | bytes |
| 11 | `0x100A0000 + k KiB` | - | the first KiB of scene archive k |

**I/O board (cmd 8 a=0):** each reply word XORed with 4 RC4 bytes (key
`16 03 00 00`, one stream for the session).  Words 2k / 2k+1: held and
presses since the last poll of button `{6,2,3,0,1,7,5,4}[k]` (slots: test,
service, left, right, up, down, start, red line); 16 lean (0..2000, 1000
centre); 17 left brake, 18 throttle, 19 right brake (0..1000); 20 coins.

**FRAM:** word 0 magic 100, words 1..37 the operator settings; the plugin
keeps it in `/SR2/rewrite/a36_fram.bin`.

**AI:** the riders' control law is the chip's; the plugin uses
[[Speed Rider]]'s proportional one.

## Scene archives

`data/general/scene/<name>.sepzip` are stored zips without their first 1024
bytes ([[Format ZIPSEP]]); `header_index` orders them (hongkong_night,
hongkong_day, heylong, shanghai_day, shanghai_night, beijing).  The missing
KiB is the first entry's local header and the start of its deflated data.
Rebuilt from intact copies of the same file: Hong Kong's `ag00001.dds` from
[[Speed Driver 3]]'s `hongkong.zip`, Shanghai day's `a7c24e75_day.dds` from
Speed Driver 4's `shanghaid.zip`, Shanghai night's and Beijing's meshes
from their duplicates in the same archive (CRCs match).

Heylong's `day.dds` (the day skybox, 2048x2048 DXT1) has no copy anywhere:
its first 987 compressed bytes (the first deflate block's header and start)
are lost; the stream's later blocks are intact from bit 146675 on.  The head
is synthesized: a fixed block with the DDS header (as `snow.dds`'s) and
black blocks, then a dynamic block whose Huffman table (found by search,
starting from block 2's) parses the orphaned bits of block 1 and ends on
their end-of-block code at bit 146675.  The stream inflates without error
to 20480 bytes more than the entry's size; zziplib stops at the size, so
the sky is 20 pixel rows lower and its top rows are invented.

## Open

- Heylong `day.dds`'s first 987 compressed bytes (synthesized).
- Member card, link play, the chip's AI law.
