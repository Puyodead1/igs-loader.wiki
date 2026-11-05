`ACT_ZL3D`: the zl engine's action group, a bank of images and the animations ("actions") drawn from them.

| Game | Files |
| --- | --- |
| Fish Hunter 4, 6, Final 6, Harpoon Lagoon, Ocean Party | `<game>/action/*.rom` |
| Percussion Master 3 | `media/rom/*.rom` |
| We Dance Online 2 | `texture/rom/*.rom` (variant, below) |

Harpoon Lagoon, Ocean Party, Fish Hunter Final 6 and Fish Hunter 6 M607CN ship them under the FPGA asset cipher ([[Sound Crypto]]; masks in [[Keys]]); the rest are plain.

Reversed from `CActionGroup::vLoad` (Fish Hunter 4 M107CN `0x805FC40`), `LoadTGAData`, `LoadTGADataLzss`, `LoadDDSData`, `LzssLoadImage`, `zlaction_iNextStep`, `zlaction_vDrawImage`.

## Chunks

The file is `"ACT_ZL3D"`, u32 0, then chunks `tag[8]`, `u32 size`, payload, up to `FILE_END` or the end of the file. Unknown tags are skipped by `size`. Images are numbered in file order across all image chunks.

| Tag | Payload |
| --- | --- |
| `TGA_OPGL` | u8 flag, u32 show_w, u32 show_h, u32 w, u32 h, `w*h*4` pixels, bytes A B G R (`GL_RGBA`/`GL_UNSIGNED_INT_8_8_8_8`), top row first. The game reads exactly `17 + w*h*4` bytes whatever `size` says |
| `TGA_OPSS` | as `TGA_OPGL`, the pixels as `size - 8` bytes of LZSS |
| `DDS_OPGL` | a DDS file (DXT1/3/5; mip levels used) |
| `DDS_OPSS` | the same, LZSS |
| `PCX_OPGL` | u32 w, u32 h, a PCX file (`size - 8` bytes) |
| `TEXTURE0` | u32 w, u32 h, a texture file name (`size - 8` bytes, NUL-terminated); the image is that external file (`.dds` when the group is loaded with the DDS flag) |
| `ACT_DATA` | an action (below) |
| `FILE_END` | end |

LZSS: Okumura's — 4096-byte ring filled with spaces, writes start at 4078; flag byte LSB first, 1 = literal, 0 = 2-byte match (offset = `b0 | (b1 & 0xF0) << 4`, length = `(b1 & 15) + 3`).

## Actions

`ACT_DATA`'s payload is the head (`size` bytes, 42 used):

| Offset | Type | |
| --- | --- | --- |
| 0 | u32 | kind |
| 4 | i32, i32 | x, y (default position) |
| 12 | i32 | frames |
| 16 | i32 | pictures |
| 20 | char[21] | name (GBK) |
| 41 | u8 | mode |

Then `frames` chunks (`tag[8]`, u32 length, steps), then, when pictures > 0, one `tag[8]` and per picture: u32 length, the picture head (length bytes), `tag[8]`, u32 hit_length, and `hit_length` bytes of hit boxes only when the head's hit count is non-zero; a `tag[8]` precedes every picture after the first.

A frame is a list of 10-byte steps, `u16 op` and 8 argument bytes, run until a `show`:

| op | | Arguments (offsets in the step) |
| --- | --- | --- |
| 0 | show | u8 time (+2), u8 picture (+3, from the base index), u8 layer (+4, low 5 bits), u8 flags (+5: 0x20 hidden, 0x40 flip vertical, 0x80 flip horizontal), i16 dx, dy (+6, +8: move per step) |
| 1 | loop | u16 count (+2; 0 = forever) |
| 2 | next | loop end |
| 6 | layer | u16 (+8) |
| 9 | sound | i16 sound id (+6) |
| 14 | alpha | u8 (+2), doubled; 0x80 = opaque |
| 15 | scale | u16 sx, sy (+2, +4); 64 = 1.0 |
| 16 | rotate | u16 degrees (+2) |

Picture head: i16 ox, oy (hotspot), u16 image, u8 hit count. A hit box is five i16 (x, y, size, a, b); the game turns x, y, size into a circle centre `x + size/2`, `y + size/2`, radius `size/2`.

## We Dance Online 2

Its `texture/rom/*.rom` use only `TEXTURE0` images, 8-byte `ACT_POOL` pictures without `ACTBLOCK` hit chunks, and Big5 names; see [[Format ACT We Dance]].

## igs-assets

`act`: `images/NNNN.png` per image (DDS decoded, LZSS unpacked), `index.json` with every chunk, action, frame step and picture.
