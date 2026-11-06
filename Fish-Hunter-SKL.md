E2100 six-station fish shooter: Fish Hunter 6's game on its own kernel (`FishSKL-OS`), with the golden fish and golden bream (120 and 250 × the bet) among the fish the chip decides. The IGS036 firmware isn't dumped; the loader rebuilds catches, chance games and payouts as for [[Fish Hunter 6]], and the odds are not the cabinet's.

Keys, operator menu, coin / key-in / payout rules, books and the options (`FISH_RTP`, `FISH_CHANCE`, `FISH_CHANCE_KIND`, `FISH_CREDITS`) are [[Fish Hunter 6]]'s.

Status: playable through the loader on both front ends (plugin `games/fishhunter6`, variants `skl` and `sklcn`).

## Versions

| Version | Id (`hash/e2100.xml`) | Channel | Variant | Executable | Assets |
| --- | --- | --- | --- | --- | --- |
| M104CN | `fishhunterskl_m104cn` (parent) | M607CN's re-keyed XOR | `skl` | 2,695,392 bytes, stripped | FPGA-encrypted (`asset_mask`) |
| M103CN | `fishhunterskl_m103cn` | M606CN's RC4 | `sklcn` | 2,684,008 bytes, stripped | plain |

Both run the same kernel and ROFS. The M103CN dump is intact: its decompressed data hashes to the CHD's data SHA-1 (`51c07d4e…`), the value the list carries.

## The disk

| Partition | LBA, sectors | Contents |
| --- | --- | --- |
| p1 | 63 + 48,321 | boot: LILO, `FishSKL-OS` (Linux 2.6.32.8) |
| p2 | 48,384 + 352,800 | `igs_rofs` root (profile `fishskl`): `/FishSKL.bin/fish`, `asic36.bin` |
| p3 | 460,656 + 3,257,856 | SquashFS at `/FishSKL`: `action/`, `sound/`, `system/`, `FHSKL -> ../FishSKL.bin/fish`, `asic36.bin` |
| p4 | 401,184 + 59,472 | ext2, `ScreenCutOff` |

`/etc/X11/IGS` mounts p3 and p4, starts Xorg and loops `./FHSKL` in `/FishSKL`.  The executable is not encrypted.  ROFS layout: [[Disk Formats]]; keys and masks: [[Keys]].

## Protection and runtime channel

The P2A loader as Fish Hunter 6 (upload key `Pccard0 Open !!!`, `./asic36.bin` read and the embedded image used; DONE's word 1 = 0, `E2100_HS_NOSUM`).

- **M104CN** is M607CN's `6p` channel message for message ([[Fish Hunter 6]]): `[running sum, payload, headers]`, XOR keys `0x82675251` / `0x80678267`, header registers and keys re-announced in messages 5 / 6 / 42, push-to-pay 37, asset key 43.  A running-sum mismatch hangs the game (`jmp $`).
- **M103CN** is M606CN's `cn2` channel: `[payload, headers, sum]`, RC4 set once with the same keys, BAR1 register 0, inputs and version as words, message 5 of 11 words, push-to-pay 37.
- **Both** count 14 fish kinds in the catch messages (13 / 25 → 14, four words of bytes): 1, 2, 4, 3, 20, 50, 70, 30, 40, 10, 5, 100, 120 (golden fish), 250 (golden bream).

## What the plugin rebuilds

As [[Fish Hunter 6]], with SKL's 14 fish values in the catch odds (`RTP / value`).

## Useful addresses

| Address | What |
| --- | --- |
| M104 `0x8065330` | channel start-up: chip image, keys |
| M104 `0x8064460` | receive: register, XOR, running sum |
| M104 `0x8064600` | chip → game messages |
| M104 `0x8063BD0` | game → chip messages |
| M104 `0x82CB060` | fish table, 36 bytes per kind, value at +10 |
| M103 `0x8064620` | channel start-up |
| M103 `0x80633A0` | RC4 keys |
| M103 `0x8063C10` | receive: RC4, trailing sum |
| M103 `0x8063D60` | chip → game messages |
| M103 `0x8063430` | game → chip messages |
| M103 `0x82C8440` | fish table |
