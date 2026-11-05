E2000 sound lists: text, one sound per line.

| File | Games | |
| --- | --- | --- |
| `sound/weaponx/sound.cmd` | Pirate Revenge, Gold Captain | the TSG tool's sound list for a bank: one `.wav` name per line. A [[Format TSGROM]] `"   SOUND"` chunk names the bank's list; no game binary reads it |
| `sound/**/*.txt` (`sound.txt`, `cutin.txt`, ...) | Pirate Revenge, Gold Captain | the sound tables the game loads |

Tables: `load <file.wav> <flag>` per line, optional `// comment` (Big5). `ActionGroupLoadSoundTable` (`sship` `0x805EDF0`) reads them with `fgets(80)` and `strtok(" \n\t")`: after a `load` token the next is the file (relative to the table's directory), the next the flag; flag starting with `1` loads it looping (`SoundPlay`: loops −1), else once. Sound *i* of the action group is the *i*-th `load` (step op 9 in [[Format TSGROM]]). The loop stops when `fgets` meets EOF, so a last line without a newline is ignored.

## igs-assets

Format `sndtab`. → JSON: the sounds in order (index, file, loop, source line, comment).
