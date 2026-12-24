Racing game, E3000, 2012 (M-117CN, patch 14).  The Speed engine of
[[Speed Driver 3]] on Ogre 1.8.0, Scaleform (AS2 and AS3) and LuaJIT.

| Key | Action |
| --- | --- |
| `5` | coin (2 per game) |
| `1` / Enter | start |
| arrows | wheel, throttle, brake (and the menu buttons; Right on the card page: no card) |
| X / Z | N2O / left N2O |
| Q / W | gear up / down |
| C | view |
| F2 / F3 | test / service |

**Status: playable** (`speeddriver4`, Windows loader): attract (videos, logos,
coin page), no-card play, QP mode, a race, the continue screen and a second
race.  Not done: the smart card, the cabinet network and the internet race
(Slam).  Force feedback goes to the wheel ([[Controllers]], untested).

## Set

Disk: p2 an igs_rofs root (profile `speeddriver4`, [[Disk Formats]]), p3
IGS_SHFS (SquashFS 4, LZO) on `/SD4`, p4 ext on `/SD4/readwrite`.
`/etc/X11/IGS` runs `cd /SD4/readwrite; sh apply.sh`; `apply.sh` trims the
logs, unpacks a downloaded patch and ends in `go_product`, a loop running
`./olympus 24636 9344 2016`: the patched executable, UPX-packed (the list
holds it unpacked).  The kernel's `eqn` also decrypts `sd3x` (FPGA cipher,
no header, mask in [[Keys]]) to `/SD4/SD4`, the unpatched build, which never
runs.  `boot.lua` reboots unless `readwrite/CLEAN` reads `1` (the set's
does).

## Protection

The ring transport and commands of [[Speed Driver 3]] (0, 3, 4, 5, 6, 7, 9);
the boot reads FRAM words `0xFFFD` and `0xFFFF` and logs them.  Boot loader:
`P2A_LoaderAdv_iLoadDataPointer` in its newer form (`0xAA55AA55` /
`0x55AA55AA` / `0x5A5A5A5A` / `0xFFFF`), as Fish Hunter SKL2's.  The chip
image is linked into the executable, one per locale (`readwrite/locale`).

**Cipher CBC mode.**  Scripts are decrypted with ioctl `0x6614` (CBC on), one
`0xC0106610` request over the whole file, `0x6615` (off).  In this mode 64
KiB chunk k uses the mask XORed with a fixed delta (the same in every file,
measured from the scripts, [[Keys]]); chunk 0 uses the plain mask.  The loader
serves it (`machines/e2100`, per-game deltas).  128 `enc_packs/3Dsound`
stubs are under [[Speed Driver 3]]'s mask and decrypt to nothing, as on the
cabinet.

**Lua chunks (cmd 9):** 9344 bytes at image offset 24636, then 2016.  The
first is `lib.machine`: SD4's scripts use a newer API than SD3's (a bare
`Machine (...)` with no local aliases; `Include "mod"` runs another file in
the machine's env; `setState(name, run, arg)` hands `arg` to `enter`;
`Finalize = f` and `Initialize = f` are assignments; `get(name)`;
`getStateName` returns a string).  Ours (`games/speeddriver4/sd4_lua.h`)
also defines the globals only the chip's chunk did: `trimLogDir`,
`getHardwareClock`, `getMemoryInfo`, `set321Go`, `setIsSoloGame`,
`enableNetGame`, `logNet`, `checkCardID`.  The second chunk boots the game
(main component `SD3Main`).

**Main flow (cmd 5):** SD3's states 1-49 plus 50 SelectCar_QP, 51 Solo_QP,
52 Slam, 53 DeclarePath, 54 CheckPatch, 55 DownloadPatch, 56-58
InformTitle / InformLocation / InformMoney.  Changes: a card read goes to
InformTitle; SingleMode's branches 3 and 4 are Solo_QP and Slam; solo stages
go to DeclarePath.  Table: `games/speeddriver4/speeddriver4.c`.

**I/O board:** [[Speed Driver 3]]'s frame; version 2: the motor frame header
is `0xC7`, the wheel is 11 bits with bit 15 a motor-overload flag (the
motor frame: [[Controllers#force-feedback]]).

## Open

- Card play, the cabinet network, Slam (internet).
- The chip's own chunks (its image is under the ROM cipher).
