Racing game, E3000 (an E2100-generation FPGA card on a newer cabinet PC), 2011.
Ogre 1.6.1, Cg, Scaleform UI, Theora videos, LuaJIT game logic.

| Key | Action |
| --- | --- |
| `5` | coin (3 per game) |
| `1` / Enter | start |
| arrows | wheel, throttle, brake (and the menu buttons) |
| X / Z | N2O / left N2O |
| Q / W | gear up / down |
| C | view |
| F2 / F3 | test / service |

**Status: playable** (`speeddriver3_m109cn`, both loaders): attract loop, coins,
no-card play through car and mode selection, story, time attack and crash
races.  30 fps, the game's own cap.  Under WSL the Linux loader renders in
software (WSL's GPU path is 64-bit only): about 10 fps in menus, under 1 in a
race.  Not done: the smart card (card play), the cabinet network (versus).
Force feedback goes to the wheel ([[Controllers]], untested).

## Set

Disk: LILO, p1 `SD3-OS`, p2 a plaintext "Game Image v2" root ([[Disk Formats]]),
p3 SquashFS on `/SD3`, p4 ext on `/SD3/readwrite`.  `/etc/X11/IGS` mounts them,
applies `patch.tar` and runs `cd /SD3/readwrite; ./sd3 24836 7056 3728`.
`sd3` is UPX-packed: the list holds the unpacked executable.  `/SD3.bin/sd3.bin`
(512 KiB) is the chip's image.  Scripts `enc_script/`, `enc_speed/` are
`.lua.enc`, FPGA-encrypted Lua 5.1 source, asset mask
`832c2bbde379fe571e8c39b0bb988dd7` ([[Keys]]).

## Protection

The IGS036 on the card ("Real36").  Boot: the plain P2A LoaderAdv (`0x08080808`
start, `0xF0F0F0F0` ready, `0xD0D0D0D0` upload, `0xB0B0B0B0` received,
`0x90909090` sum check, `0x0C0C0C0C` done, no masking); the loader skips the
upload and reports sum 0.  The game then closes the card and opens it again.

### Ring transport

BAR1 words 0..59: 12 five-word slots each way, no cipher.

- **Game → chip:** `[cmd, a, n, -, cmd + a + n + counter]`, then counter +=
  sum + 3; interrupt.  Data: n words at the input pointer (BAR0 words
  0..0xBFFF, wrapping to 0).
- **Chip → game:** `[id, -, n, value, -]` and one event; data at the output
  pointer (words 0xC000..0x17FFF).  The game polls every 1 ms and takes an
  event only at count 1.
- **Data mask:** going down from the last word, `w[k] ^= ++v`, v starting at
  `ptr + n + 0x5CFA37E9`.
- A command leaves the game's chip mutex locked until an action arrives (the
  interrupt thread unlocks it); an action every 100 frames feeds its watchdog.

| Cmd | a | Data | Reply |
| --- | --- | --- | --- |
| 0 | random | per frame | ack |
| 3 | 0 range, 1 reset, 2 road `[road, nodes, nnext, nprev, next..., prev...]`, 3 node `[road, node]`, 4 cars `[road, node]...` | | 3, 4: range words `road \| count << 8 \| first << 16` |
| 4 | -1 read `[off, len]`, -2 fill `[start, count, value]`, else write at a | | FRAM words (0x10000, blank `0xFFFFFFFF`) |
| 5 | 0 current state, 1 branch | `[n]` | 1: action 5, value = next state |
| 6 | | | 16-byte FPGA key |
| 7 | | | fuses, chip and FPGA versions |
| 9 | `0x10000000 + offset` | `[words]` | chip memory: two Lua chunks |

### What the chip holds

- **The main flow.**  Lua's `game.setMainState(n)` with a number sends a
  branch (0..3); the chip answers with the next state's id
  (`game.state.map`, 1 Logo .. 51 DownloadPatch) and Lua enters it.  A name
  goes straight there and reports its id.  The table is rebuilt from the
  scripts and the autotest flows (`games/speeddriver3/speeddriver3.c`); the
  attract order and some card branches are inferred.
- **Two Lua chunks**, served from `sd3.bin` at the offsets in the command line
  (24836, 7056 + 3728 bytes), FPGA-encrypted, run after `require 'config'`.
  `sd3.bin` is encrypted with the IGS036's ROM key, not known.  Their content
  follows from what the scripts lack: `lib.machine`, the FSM layer every
  machine module is written in (Machine, State, Group, Finalize, timers,
  runs, setState, component states), and the boot: the modules, the global
  `sendEvent`, the persistent entities (`packs/game_entities`), and the globals
  the C side calls: `update(frameTime)` (with `speed.coin.update`),
  `pushFlashCmd`, `pushNetCmd`, `pushLocalCmd`, `setNextState`.  The plugin
  serves its own (`games/speeddriver3/sd3_lua.h`).

## Cabinet

- **I/O board** on COM1 (`/dev/ttyS0`, 115200 8N1), polled by writing: fuse
  query `C6 55 AA C5` → `f0, f1, f0 + f1`; steering bounds `C3 ...` (no
  answer); motor frame (22 bytes `C1 ...`, or 11; [[Controllers#force-feedback]]) → a 9-byte input frame:
  b0 START VIEW BOOST GEAR_UP GEAR_DOWN COIN TEST SERVICE, b1 LEFT BOOST_L
  RIGHT UP DOWN - G2 G1, then little-endian throttle (68..800), brake
  (42..370), wheel (20..980, centre 500), and the sum of b0..b7.  Coins are
  counted from the COIN bit.
- **Smart card** (`libcasmcard`, pcscd): absent.
- `ifconfig eth1`: the machine UUID comes from its MAC (a fixed, locally
  administered one).  `./curl` fetches news, settings and patches from the
  maker's server: offline.

## Loader notes

- The shaders want NVIDIA's vp40 / fp40.  `IGS_CG_ARB=1` on Mesa compiles them
  as arbvp1 / arbfp1 with 256 constants, `tex2Dlod` read at the base level,
  and blur loops bounded by a uniform unrolled to 32 steps.
- Ogre's file log is off: a debugger can turn it on at
  `Ogre::LogManager::createLog` (suppressFileOutput).

## Open

- Card play (the SLE card through `libcasmcard`), versus over the cabinet
  network.
- The chip's own `lib.machine` and flow table (the `sd3.bin` ROM key).
