`zlPack`: the zl engine's asset archive. Speed Driver 2 keeps every 3D asset, camera path and 2D texture in `race/linux/data/data.ZPK` (238 MB, 4944 members); its directory is a separate file, `data.hdr`.

Reversed from `zlPack::Open` `sub_81BC9E0`, `zlPack::Save` `sub_81BA030`, `IGS_PK::LoadHead` `sub_808CBF0` (system/c/IGS_PK.cpp), the zlib callbacks `sub_81B9740` (compress) / `sub_81B9810` (uncompress), member read `sub_81B9B10`.

## data.ZPK

| Offset | Type | |
| --- | --- | --- |
| 0 | char[12] | `zlPack 0002\0` |
| 12 | members | at the offsets the directory gives, back to back to the end of the file |

A member: u32 unpacked size, then zlib (`compress`). When `compress` failed at build time the writer stores u32 size and the plain bytes (`sub_81B96A0`). The archive has no directory of its own; the base class would read one from the last 8 bytes (u32 offset, u32 size), `IGS_PK` takes `data.hdr` instead.

## data.hdr

| Offset | Type | |
| --- | --- | --- |
| 0 | u8 | XOR of the missing 128-byte prefix (`0xDD`) |
| 1 | bytes | the directory from byte 128 on |

The directory's first 128 bytes are not in the file: the IGS036 sends them (message 0xB2, [[E2000]]); `LoadHead` checks their XOR against byte 0 and prepends them. Their rebuilt value is in [[Keys]] (E2000: Speed Driver 2). The full directory:

| Type | |
| --- | --- |
| u32 | directory count (143) |
| per directory: u32, char[] | first file index, path (`data\2d\ui`, GBK, NUL-terminated) |
| u32 | file count (4944) |
| per file: u32, u32, u32, char[] | directory index, offset in the archive, packed size, name |

A file's path is `<directory>\<name>`; the game looks it up by `h = 33*h + c` over the path as normalised by `sub_81E7C70`. The writer allocates 4 bytes more than it fills: the file ends in 4 bytes of `0xCD`.

## Members

| Kind | Count | Format |
| --- | --- | --- |
| `.dds` | 3484 | DDS (DXT1/3/5, ARGB) |
| `.cam` | 804 | [[Format ZLCAM]] |
| `.z` | 161 | [[Format ZLZ]] (models, scenes) |
| `.zxp` | 150 | [[Format ZXP]] |
| `.shader` | 133 | [[Format ZLSHADER]] |
| `.map` | 37 | [[Format ZLMAP]] |
| `.tga` | 44 | TGA |
| `.png` | 7 | PNG |
| `.scc`, `.swp`, `.obj` | 122 | authoring leftovers (SourceSafe, vim swap, a Max2Obj export) |

## igs-assets

`zpk` (`data.ZPK`, reads `data.hdr` next to it) and `zpkhdr` (`data.hdr`). `list` names every member; `extract` writes each member as is under its path, a `.dds`/`.tga` member also as `<member>.png`, and every member in a known format through that format into `<member>.d/` (its `index.json` and outputs; model OBJ textures point at the PNGs). `dump` nests each parsed member's document as `content`. `check` inflates and parses every member.
