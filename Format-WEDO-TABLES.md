We Dance Online 2's avatar tables in `model/`: the clothes lists `boy_*.mlt`, `girl_*.mlt` (16), `npc_list.lst`, `clothes_probability.ini`, and the plain `avatar_setting.set`. Read by `cardinfo_iAvatarTableInit` (`wedo` `0x8142B50`).

## Encoding

Every byte of the `.mlt`, `npc_list.lst` and `clothes_probability.ini` is the text byte + 5 (`cardinfo_iTransDecode` `0x8153140` subtracts 5, `cardinfo_iTransEncode` adds it; `cardinfo_iEnAndDecodeAllFile` `0x8152CE0` converts the whole set). Decoded: Big5 text, LF lines, tab-separated, a header row, an `END` row. The loader counts rows up to `END`, skips the header, and reads columns by position.

## Clothes lists (`<sex>_<part>.mlt`)

Seven parts per sex are loaded (part 1 is `hair`); for part 3 column 9 is a `TRUE`/`FALSE` flag (+282) and column 10 the suit index. `suit` and `hand` are also converted by `cardinfo_iEnAndDecodeAllFile`. Header (Big5) and use:

| Column | Header | Stored at (288-byte record) |
| --- | --- | --- |
| 0 | 序號 index | |
| 1 | 檔名 file | +4, 16 bytes: the `.zxp` |
| 2 | 名稱 name | +20 |
| 3–8 | 加速, 減速, 隱藏, 旋轉, 反鍵 (speed up, slow down, hide, rotate, reverse keys), 服裝等級 (level) | +277, +278, +280, +279, +281, +276 (u8); +276 is the store class |
| 9 | 套裝序號 suit index (body: `TRUE`/`FALSE` flag, then the index) | +284 (u32) |

## npc_list.lst

Header `No, 名稱 name, 性別 sex, 膚色 skin, 服裝_五官 face, 服裝_頭髮 hair, 服裝_上衣 top, 服裝_下身 bottom, 服裝_鞋子 shoes, 服裝_背部 back, 舞團 group, 背景 background, 專長 speciality, 口頭禪 catchphrase, 夢想 dream`. NPC numbers run in tens (`nn % 10 <= 3` rows are read); the loader sums the clothes' five ability bytes per NPC.

## clothes_probability.ini

Header `No, 頭 head, 身體 body, 褲子 pants, 鞋 shoes`: four u8 per NPC row (the same `nn % 10 <= 3` numbering).

## avatar_setting.set

Plain Big5, CRLF: `<label>\t<count>`; line 1 the boys' open faces (`m_iTotalBoyModelFace`), line 2 the girls'.

## igs-assets

`wedotable`: `index.json` with the columns and every row (numbers as numbers, Big5 as UTF-8); EXTRACT also writes the decoded `<file>.txt`. `wedoavset`: `boy_faces`, `girl_faces` with label and count.
