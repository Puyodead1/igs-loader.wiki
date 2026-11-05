Percussion Master 3 charts and song list (`igs-assets` formats `pm3chart`, `pm3songs`).

| Path | |
| --- | --- |
| `media/script_AES/<song>_<level>.enccut` | 814 charts, first 16 bytes cut |
| `media/script_AES/SongList.enc` | the song list, whole |
| `rewrite/script_download/<name>.enc` | downloaded replacements (whole files; read first) |
| `rewrite/script_download/*.txt` | plaintext leftovers (`SongList.txt`, `p001_easy.txt`), not read by the game; parsed as text |

## Encryption

`AES::iAESDecrypt` (`0x86252C0`), the FPGA cipher ([[Sound Crypto]]) with a key's mask ([[Keys]], E2200):

| Offset | Size | |
| --- | --- | --- |
| 0 | 4 | key-id word: bits 4, 10, 17, 29 = key id bits 0..3 |
| 4 | | cipher text, 16-byte blocks |
| end − 12 | 12 | (plaintext) u32 random (> 0), u32 text length, u32 key id (must match the header) |

- Charts use the chip's key table (PowerOn's ten keys); `SongList.enc` the key built into `pm3` (`0x98A2A80`).
- `.enccut`: the file starts at offset 16 of the whole file. Block 0 (header word + 12 cut bytes + the file's first 4 bytes) is every chart's first 16 characters, `#------ BASE DAT`; the file continues at block 1. The parser restores block 0 and picks the key whose trailer names itself.

## Chart text

`BandScript::iLoadBandFile` (`0x85ED050`): lines; `#`, CR, LF lines skipped; `q` or `END` stops; tokens split by space, tab, comma.

| Command | Arguments | Stored |
| --- | --- | --- |
| `ChangeBPMCount` | n | u8 |
| `ChangeBPM` | tick, BPM × 100 | u16, u16; seconds per tick = 6000 / (12 × BPM×100) (`vSetChangeBMP_TotalTime`) |
| `ChangeRhythmCount` | n | u8 |
| `ChangeRhythm` | section, beat, event | u8, u8, u16 |
| `TRACK` | n (0..23) | events per track ≤ 512 |
| `EVENT` | grid, idx, vol, HSta, HEnd, HNum | 14-bit signed tick (−1 ends the track), 10-bit sound index, u8 volume, 1, 1, 6 bits |
| `WAVNUM` | n | |
| `WAV` | index, file | 32 chars |
| `TotalNote` | n | |

Event time = (tick − tick of its BPM segment) × seconds per tick + segment start (`vSetAllEventTime`). Events on tracks 0..5 with HSta, HEnd and HNum 0 are counted (`vEventParse`): JSON `hits`.

## Song list

`BandScript::iLoadList` (`0x85ECB60`), one chart per line: `BPM, MinBPM, MaxBPM, Length, TotalHit, MaxCombo, WavDir, SongName, SingerName, SongID, SingerID, MusicStyle, Hide, Class, Lv, FileName` (BPMs × 100; Class 0..4 easy, normal, hard, special, master; names Big5, leading spaces trimmed). The dump: 809 charts of 165 songs.

## Outputs

`chart.json`, `chart.txt` (the decrypted text); `songlist.json`, `songlist.txt`. 815 charts and 2 lists parse.
