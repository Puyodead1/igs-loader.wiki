Music game (MuziBox Plus, M-101CN), E3000, 2011.  Ten note buttons under a
portrait screen playing licensed music videos, three songs per credit.
Its own engine (SDL 1.2, OpenGL, FMOD Ex, Lua 5.1).

| Key | Action |
| --- | --- |
| `5` | coin (4 per game) |
| Z X C V B N M , . / | the ten note buttons |
| Space / Enter | OK |
| left / right Shift | the two shift buttons |
| F7 | the button at bit 8 |
| F2 / F3 | test / service |

**Status: playable** (`muzibox`, Windows loader): attract loop with sound
(caution, logos, music video previews), coins, guest play through the
tutorial and a song, the results and back to attract.  The cabinet monitor
is on its side; the list sets `IGS_ROTATE=90` and the loader turns the
frame upright.  Not done: member card (RS232 reader), network contests,
song downloads.

## Set

Disk: p1 `MuziBox-OS`, p2 an igs_rofs root (profile `muzibox`,
[[Disk Formats]]), p4 ext on `/MuziBox`, p3 SquashFS on `/MuziBox/system`.
`/etc/X11/IGS` runs `cd /MuziBox; ./system/net/net; ./poweron`; `poweron`
decrypts `mbCliGame.exe` (FPGA cipher, mask
`774b89a1bed8ff2bcf32d9b4230a27e0`, no header) to `/MuziBox.bin/mb`, which
the list holds.  FMOD Ex is linked as `./lib/libfmodex.so`.

## Protection

`/dev/pccard0` is the E2100 card in request/response mode: a request's byte
length in BAR1 word 0, the bytes at BAR0 0, one interrupt per reply.  Boot:
`P2A_LoaderAdv_iLoadDataPointer` as [[Power Truck]] (session key).

Messages are `[u32 cmd][u32 n][payload]`, RC4 keyed `MUZIBOX_` once: the S
box runs on through both directions, but each message starts i and j at 0.
A request's payload is `[u32 pad][pad bytes][data][u32 pad + sum of the
data's signed bytes]`; a reply's is the data.

| Cmd | Meaning |
| --- | --- |
| 3 | versions and fuses: FPGA 1.0, fuses OK |
| 4 | per frame: 16 output bytes (lamps, volumes, coin inhibit) -> inputs (bits 0..17) and coins since the last poll |
| 5 / 6 / 7 | lamp patterns / groups / the 512-byte challenge table |
| 8 / 9 | store ID write / read |
| 13 | a challenge per state (the answer is not checked) |
| 14 | the main state script `state.mba` |
| 16 / 17 | signature write / read (`MusicBox`) |
| 20..23 | noise |
| 24 | the chip's date |

The store ID (10000000..11000000) and signature persist in
`/MuziBox/info/a36_nv.bin`; a signature other than `MusicBox` resets the
settings.

**State script (cmd 14):** Lua 5.1 source, FPGA-encrypted with the script
key, holding one `<Name>StateNext` per screen; each returns the next state.
The chip's own is in its encrypted image.  The plugin serves a
reconstruction (`games/muzibox/muzibox_state.h`) from the state classes and
the arguments each function gets: attract Logo -> Opening -> Promotion ->
DemoPlay / Preview / Staff, game Coinpage -> Login -> PlayerDataHead ->
Pratice (tutorial) -> SelectSong -> Loading -> GamePlay -> ResultSingle ->
(next song while passing) PlayerDataTail -> Continue -> GameOver.

## Settings

`info/setting.cfg` is Lua source, byte i XORed with `(i - 88) & 0xFF`:
`key = 'value'` lines (Big5).  A store name starting with `MuziBox` (the
factory value, any case) opens the first-boot store wizard; the plugin
renames it `IGS`.  Operator password `1234`; `startCredit` / `conCredit`
4.

## Open

- Member card, contests and downloads (network).
- The chip's own state script and image (key `Start MuziBox !!`, [[Keys]]).
