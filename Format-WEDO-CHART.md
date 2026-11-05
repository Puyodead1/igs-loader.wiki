We Dance Online 2 song charts: `sound/music/csv/<nnn>.csv` (274), one per song (`csvlist` `No`). Reversed from `cursor_iCsvLoad` (`wedo` `0x80AE580`).

Text, CRLF, read in 128-byte lines. A line starting (after spaces) with `;` or `#` is a comment, `//` too, `/*` … `*/` a block. Words split on space, comma, tab; keywords may follow each other on a line; other words are ignored.

| Keyword | Arguments | |
| --- | --- | --- |
| `Start` | ms | play time (`m_rSongData`) |
| `ChangeTempo` | n | then n lines `section, bpm` (u8, float) |
| `ChangeRhythm` | n | then n lines `section, beats` (u8, u8) |
| `BgWav` | file | the music in `sound/music/ogg/` (copied to `/tmp`); the loader drops the name's last character (the CR) |
| `PulseWav`, `HitsWav`, `PressWav` | file | read and ignored: the game plays its own `wese_g*.wav` set |
| `TotalNode` | n | then n node lines |

Node line: `tick, ms, flags`.

| Bits of flags | |
| --- | --- |
| 0 | not read |
| 1 | beat mark (a tempo change starting at this section takes this node) |
| 2 + 3k .. 4 + 3k | the note at difficulty k: 0 none, 1 tap, 2 linked (nodes ≤ 3 ticks apart join one run), 4 press (a run with the looping press sound) |

The difficulty index is the player's level (`dword_8786D24` byte 1). Ticks are 12 per beat; a section (bar) is 12 × beats ticks, which the loader uses to number each node's section (001: tick 48 at 1609 ms, 149.14 bpm).

## igs-assets

`wedochart`: `index.json` with start, tempo and rhythm changes, the sound names, and every node (tick, ms, flags, beat, the note type per level 0–9).
