Truck racing game, E3000, 2011.  [[Speed Driver 3]]'s engine (Ogre 1.6.1,
Cg, Scaleform UI, Theora, LuaJIT, RakNet) with trucks: race, crash, drift
and other challenge modes, 2 laps against three AI trucks.

| Key | Action |
| --- | --- |
| `5` | coin (3 per game) |
| `1` / Enter | start |
| arrows | wheel, throttle, brake (and the menu buttons) |
| X / Z | boost / left boost |
| C | view |
| F2 / F3 | test / service |

**Status: playable** (`powertruck`, both loaders): attract loop with sound,
coins, no-card play from truck and stage select through a race, the
results, continue / game over and the replay back to the attract loop.
30 fps on Windows (the game's cap); under WSL the Linux loader renders in
software.  Not done: the smart card (card play), versus over the cabinet
network.  Force feedback goes to the wheel ([[Controllers]], untested).

## Set

Disk: p1 `PowerTruck-OS`, p2 an igs_rofs root (profile `powertruck`,
[[Disk Formats]]), p3 SquashFS on `/PT`, p4 ext on `/PT/readwrite`.
`/etc/X11/IGS` runs `cd /PT/readwrite; ./pt $(cat args)`, args
`25020 7056 10080`.  `pt` is UPX-packed: the list holds the unpacked
executable.  The chip image `pt.bin` is not on the disk.  Scripts are
`.lua.enc`, asset mask `e7daa49ffc202ca9bfe1467887de35f7` ([[Keys]]).

## Protection

The IGS036 as in [[Speed Driver 3]] (ring transport, FRAM, distance lists,
key, chunks), with two differences:

- **Boot:** `P2A_LoaderAdv_iLoadDataPointer`, Speed Driver 3's ladder under
  the session key: the host writes `(r ^ 0x08080808, r)` and four keys,
  takes the key from the chip's first command (`iGetEncKey(cmd,
  0xF0F0F0F0)`), and every command and reply is xored with it (ready
  `0xF0F0F0F0` -> `0x0A0A0A0A`, sum check `0x90909090` -> `0x0C0C0C0C`).
- **Flow:** 33 states (`game.state.map`: 1 OperatorSetting .. 33
  WaitInterruptOver).  The attract loop goes by name; the chip answers the
  play, results and service branches (`games/powertruck/powertruck.c`).
  The engine calls `game.setNextState` itself (not the global).

### What the boot chunk holds

The chunks are the loader's own (`games/speeddriver3/speed_lua.h`,
`powertruck.c`).  Besides Speed Driver 3's boot, Power Truck's scripts call
globals only the chip's boot chunk defined: `prepareRepFile` (restore the
stage replays from `default/`), `initReplay` / `saveReplay` / `playReplay`
(record each race into `rp_temp.rep`; a run that earns the stage's replay
becomes it; the Staff and OverReplay screens play it), `getSize`,
`searchIdx`, `searchKeyMin`, `searchKeyL` (the drift ring bonus), and
`dbConnector` (the network database: offline).  `lib.machine` gains
`pushDialog` (the race HUD caption).

## Cabinet

- **I/O board** on COM1: Speed Driver 3's frame; the VR maps the same bits
  (no gear buttons in the scripts; `LK_G1..G4`, `LK_TEMPERATURE` unused).
- **Network:** a solo race's results go from the game to itself over the
  cabinet network (RakNet loopback: `speed.net.sendServerCommand` ->
  `pushNetCmd`).  The Windows loader's UDP is in-process and `getifaddrs`
  lists the cabinet's `lo` and `eth0` (172.16.1.1).
- **OpenAL:** the cabinet's `alsoft.conf` asks ALSA in four channels; the
  plugin serves OSS stereo instead.

## Open

- Card play, versus.
- The chip's own boot chunk and flow table (the `pt.bin` image is not on
  the disk).
