Speed Driver 2's text tables: `race/linux/data/inf/*.inf`, `*.ini`, `*.txt`, `race/linux/io.inf`, `data/camerapictime.ini`, and the boundary tools' dumps `3d/scene/boundary/info/*_boundingAI.dat`, `*_boundingBD.dat`, `boundary data.txt`.

The game reads them word by word (`fscanf`, `ifstream >>`); each loader knows its own keywords: `sub_813877C` (`aidatafiles_*.inf`: `STAGE <course> <direction>`, `NumOfDataSetting`, `#StartAIPathData#` .. `END_STAGE`), `sub_81381F6` (`aiobjmapaipath_*.inf`), tactics (`tacticssetting_*.inf`: `STAGE`, `Boss`, `KeepDistance`, `Overtake`, `Passive`, ...), `sub_8142896` (`#StartFollowerData#`), `soundengine.inf` (`[CARTYPE<n>]` sections of numeric rows), `sound3d.inf` (IGS036 message 0x70), `2dtexture.inf` ([[Format SD2TEX]]), `BoundaryInfo` (`Mesh\t%d\t%d\t%f\t%f`, `Tri ...` rows with `(x,y,z)` tuples; boundaryinfo.cpp).

Common shape: CR LF lines, `[SECTION]` headers, words split by spaces and tabs, `//` to the end of a line a comment (GBK).

## igs-assets

`sd2txt` (text bytes, by extension `.inf` `.ini` `.txt` `.dat`, lowest priority): `index.json` with the sections and every line's typed values (numbers, `(x,y,z)` arrays, words) and comments.
