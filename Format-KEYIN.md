`keyindat/`: the data of IGS's Zhuyin (Bopomofo) name-entry input method, Big5.

| Game | Files | Read by |
| --- | --- | --- |
| Gold Captain | `GoldCaptain/keyindat/` | nothing (`GoldCaptain` has no input method) |
| Pirate Revenge | `pr/linux/keyindat/` (identical) | nothing (`sship` has no input method) |
| Go Go Ball 2 DX | `./keyindat/table.dat` (not in the set) | `sub_80801A0` loads it, `sub_80808C0` looks up (`pitch`) |
| Speed Driver 2, Percussion Master 3, We Dance Online 2 | `race/linux/data/keyindata/table.dat`, `PM3/media/ime/phonetic.tab`, `WeDo/system/phonetic.tab` (same format, not reversed there) | |

Go Go Ball 2's entry screen (`sub_8081080`, the store name and network settings) uses `table.dat` for Zhuyin and built-in tables for its pinyin mode (`0x820BCE0`, 421 entries); `ROMAN.BOX`, `PHONETIC.TAB`, `DIR.DOC`, `stdtable.txt`, `temp.txt` and the `inp_*.tga` / `layout.bmp` keyboard pictures are read by none of the executables. `storename.dat`: [[Format STORENAME]].

## `table.dat`, `PHONETIC.TAB` (`keyintab`)

| Offset | Type | |
| --- | --- | --- |
| 0 | u16 × 111 | section offsets; offset[0] = 222, offset[110] = file size |
| 222 | | sections |

Section `initial × 5 + tone` spans offset[s] .. offset[s+1] (empty when equal). Initial 0 = none, 1..21 = ㄅ..ㄙ (Big5 `A374`..`A37E`, `A3A1`..`A3AA`); tone slot 0..4 = 1st, neutral (˙), 2nd, 3rd, 4th.

A section is a run of groups: a code byte `medial << 4 | final` (medial 0 none, 1 ㄧ, 2 ㄨ, 3 ㄩ; final 0 none, 1..13 = ㄚ..ㄦ, Big5 `A3AB`..`A3B7`), then the syllable's characters, 2-byte Big5, while the next byte is ≥ `0x80`. Code 0 in a section with an initial lists the bare initial. The lookup (`sub_80808C0`) reads the u16 at `2 × (initial × 5 + tone)`, scans for the code byte, and takes the following characters (skipping those `sub_8082270` ranks above 13138).

`PHONETIC.TAB` (29827 bytes) is a variant of `table.dat` (29674 bytes) with a few more characters (e.g. 啊 under ㄚ).

## `ROMAN.BOX` (`keyinbox`)

Text, `<pinyin>\t<Big5 zhuyin>\r\n` per syllable (410 lines; `zang` has a trailing blank).

## `DIR.DOC` (`keyindir`)

Text, `\\ <Big5 name>\r\n` per line; the shipped file has one line, 我的電腦.

## igs-assets

Formats `keyintab` (probe: the offset index ending at the file size and every section a valid run of codes and Big5 pairs), `keyinbox` (every line `pinyin\tzhuyin`), `keyindir` (every line `\\ name`; the name breaks ties). → JSON: sections with initial, tone and the syllables (code, medial, final, zhuyin, characters, UTF-8); the pinyin pairs; the names.
