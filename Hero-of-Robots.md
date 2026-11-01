Robot card-battle game. A game needs a credit and points on the (emulated) smart card. Printed cards can't be scanned; NFC tags can stand in for them (below).

| Key | Action |
| --- | --- |
| `5` | coin |
| `X`, Space, Enter, Ctrl | button 1 (confirm, start) |
| `Z`, `C` | buttons 2 and 3 |
| ↑ ↓ | lever |
| `M` `N` `B` | player 2's buttons |
| `9` | service credit |
| F1 | show / hide the key help |

| Variable | Default | |
| --- | --- | --- |
| `HERO_CARD_CREDIT` | 100 | points on the smart card |
| `HERO_REGION` | `0x24` (USA, English) | region byte |

## NFC cards (experimental)

With an ACR122U reader and NTAG215 tags: scan a tag to play its card, write a blank tag when the game dispenses a card, and keep the points balance on the tag. Off by default; nothing changes without a reader. Not yet tested with a real reader and tags.

| Variable | Default | |
| --- | --- | --- |
| `HERO_NFC` | off | `1` or `all`, or a list of `scan`, `dispense`, `points` |
| `HERO_NFC_READER` | `ACR122` | part of the reader's name; other readers are never touched |
| `HERO_NFC_WAIT` | 30 | seconds a dispensed card waits for a blank tag |
| `HERO_NFC_CARD` | random | dispense this 9-digit card code |

Only blank tags or the loader's own are ever written. Under WSL the reader needs `usbipd` passthrough and `pcscd`.

With dispensing on, the "cards obtained" screen stays until the card has been written to a blank tag (or `HERO_NFC_WAIT` runs out), so take your time placing the tag.

### Card tool (experimental)

`hero-nfc` (Windows and Linux downloads) creates and edits cards; `hero-nfc-gui.exe` is the same on Windows in a window, with the card artwork and the tag on the reader shown live.

| Command | |
| --- | --- |
| `hero-nfc list paladin` | find a card (code, kind, printed id, name) |
| `hero-nfc write M01-01` | put that card on a blank tag |
| `hero-nfc points 100` (`+10`, `-5`) | set the tag's points |
| `hero-nfc info` | show what's on the tag |
| `hero-nfc dump` / `restore tag-<UID>.bin` | back up / restore a tag |
| `hero-nfc erase` | make the tag blank again |

Every write asks first (`--yes` skips); `--wait` waits for a tag. Edit tags while they're off the game's reader, or lift and replace them afterwards.

Start-up takes about 90 s when the set is on a Windows drive under WSL; WSL's own disk is faster.
