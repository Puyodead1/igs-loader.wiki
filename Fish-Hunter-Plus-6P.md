E2100 six-station fish shooter: Fish Hunter 6 M607CN's game with a new fish (the lobster, 200 × the bet), on M607CN's kernel and channel. The IGS036 decides every catch and its firmware isn't dumped, so the loader rebuilds catches, chance games and payouts as for [[Fish Hunter 6]]; the odds are not the cabinet's.

Keys, operator menu, coin / key-in / payout rules and the options (`FISH_RTP`, `FISH_CHANCE`, `FISH_CHANCE_KIND`, `FISH_CREDITS`) are [[Fish Hunter 6]]'s.

Status: playable through the loader on both front ends (plugin `games/fishhunter6`, variant `plus`).

## Versions

| Version | Id (`hash/e2100.xml`) | Kernel, ROFS profile | Variant | Executable |
| --- | --- | --- | --- | --- |
| M602CN | `fishhunterplus6p_m602cn` | `Fish6Pv2-OS` (M607CN's), `fish6pv2` | `plus` | 2,703,776 bytes, stripped, encrypted on disk |

## The disk

M607CN's layout and boot: p1 (63 + 24,129) ext2 boot, p2 (24,192 + 352,800) `igs_rofs` root with `/Fish6P/fish` (FPGA-encrypted) and `asic36.bin`, p3 (436,464 + 3,282,048) SquashFS at `/Fish6P` (`FH6P -> ../Fish6P.bin/fish`), p4 (376,992 + 59,472) `ScreenCutOff`. The kernel decrypts the executable into a tmpfs at `/Fish6P.bin` (`/usr/bin/info ... Hello-Fish6PV2.0`); the set does the same with the list's `exe_mask`.  Sounds and animations are FPGA-encrypted (`asset_mask`); with a wrong mask the game stops at `Group.vLoad() File ID Error`.  Keys and masks: [[Keys]].

## Protection and runtime channel

M607CN's `6p` channel ([[Fish Hunter 6]]): XOR keys per direction, running sum, the embedded chip image (upload key `PC Card0 Opening`, not uploaded). Differences:

| | M607CN | Plus 6P |
| --- | --- | --- |
| Chip → game: push-to-pay | 37 | 38 |
| Chip → game: the chip's next key | 42 | 43 |
| Chip → game: the asset key (16 bytes, one per word) | 43 | 44 |
| Game → chip | | 45 at start: the MAC of `eth0` (else `eth1`), bytes 0..3, 4..5; 37 (one word) exists in the request table but no code sends it |
| Chip → game 1 | | 24 bytes, one per word, printed (`puts`); the plugin does not send it |
| Fish kinds per catch | 13 | 13, kind 12 the lobster |
| Records (12) | 420 words | 456 words |

### Books

`RecordPC` as M607CN's for rows 0..180 (credits, coins, key-in/out, tickets, played, won, shots: [[Fish Hunter 6]]). Two more 18-word rows follow at 198 and 216 (no page reads them; the plugin leaves them 0), and everything after moves up 36 words:

| Word | Item |
| --- | --- |
| 234, 240 | lucky wheel: times, won |
| 246, 252 | fish-hunt task |
| 258, 264 | depth bomb |
| 270, 276 | super golden fish; 282, 283 beside the last two totals: jackpot fish, their win |
| 284, 285 | play and on time, seconds |
| 287 | days kept − 1 |
| 288.. | 42 dates `yyyymmdd`, newest first |
| 330, 372, 414 | per day: credits in, credits out, tickets out |

## What the plugin rebuilds

As [[Fish Hunter 6]] (`6p`), with the lobster's value in the catch odds (`RTP / value`) and the books above.

## Useful addresses

| Address | What |
| --- | --- |
| `0x8065550` | channel start-up: chip image, keys |
| `0x8064BA0` | game → chip messages |
| `0x8063FC0` | chip → game messages |
| `0x8065700` | requests (default settings, version, reset, settings, records, close period, 37) |
| `0x8069420` | start-up: MAC (45), version, asset key to the FPGA (`0x80657F0`) |
| `0x806B170` | payout panel, push-to-pay (38) |
| `0x8086820` | total book |
| `0x8084A90` | day book |
| `0x8052230` | fatal error: `ScreenCutOff/<date>.log` and `.bmp`, exit |
| `0x82CD140` | fish table, 36 bytes per kind, value at +10 |
