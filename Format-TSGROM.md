`TSGROM01`: the TSG image/action bank of the E2000 and E1000 2D engine: images, palettes and the animations ("actions") drawn from them.

| Game | Files |
| --- | --- |
| Pirate Revenge | `pr/linux/image/**/*.rom`, `main/*.rom`, `system/biglogo.rom` |
| Gold Captain | `GoldCaptain/image/**/*.rom`, `main/keyl.rom`, `system/biglogo.rom` |
| Go Go Ball 2 | `GoGoBall2/main/*.rom`, `system/biglogo.rom` |
| Panda Family | `PF/main/**/*.rom`, `system/biglogo.rom` |
| Percussion Kids (E1000) | `pkids/linux/band1/rom/*.rom`, `main/*.rom`, `system/biglogo.rom` |

The `.rom` files in `system/` that start with `00 00 00 00` are not banks but fonts ([[Format TSGFONT]]).

Reversed from `ActionGroupLoad` (Pirate Revenge `sship` `0x805D9D0`, Percussion Kids `pkids` `0x8056814`), `ActionGroupLoadFromMemory` (`0x8064AB0`), the image loaders `ImageLoadPCXData` `0x8053A00`, `ImageLoad{PCX,Zero,TGA,BMP}Lzss` `0x8056360`..`0x80565E0`, `ImageLoad{TGA,BMP}Data`, `OpenGLLoad{TGA,BMP}Data[Lzss]` `0x80566B0`..`0x8057060`, `OpenGLLoadDDSData` `0x8056AE0`, `TgaMergeBytes` `0x8054E40`, pkids `ImageLoadBMPLzss` `0x805226C` / `ImageLoadTGALzss` `0x8052314`, `ActionLoadNextStep` `0x8060B30`, `action_vActionActive` `0x805FAB0`, `ActionCrash` `0x8063230`.

## Chunks

`"TSGROM01"`, u32 0, then chunks `tag[8]`, `u32 size`, payload, up to `FILE_END`. Unknown tags are skipped by `size`. Images are numbered in file order across all image chunks; palettes likewise.

A `" VERSION"` chunk (size 0) right after the magic holds `char[12]` `"00.0000.0004"` and a u32 0; the E2000/E1000 loaders refuse any other version, or none. In versioned banks every `PCX_*`, `PK0_*`, `TGA_*` and `BMP_*` chunk starts with a u8 flag before its payload (the `*_OPSS` loaders take it as "keep the memory mark"). `biglogo.rom` (all games) has no `VERSION` chunk and no flag bytes; no loader here accepts it.

| Tag | Payload (after the flag byte where there is one) |
| --- | --- |
| `BASEDATA` | u32 palettes, images, actions (counts) |
| `ACTINDEX` | u16 group id (< 2000; `pActionGroup[id]`) |
| `"   SOUND"` | the TSG tool's sound list path (e.g. `\bigmap\cutinwave\cutin.cmd`, [[Format SNDTAB]]), NUL-padded; skipped |
| `PALETTE1` | 256 × RGB8 (768 bytes, read whatever `size` says) |
| `PCX_DATA` | a PCX header (128 bytes) and RLE rows of `bytes_per_line` (`size` bytes); 8-bit indices |
| `PCX_LZSS` | u16 w, u16 h, `size - 4` bytes LZSS of `w*h` indices |
| `PK0_LZSS` | u16 w, u16 h, u32 unpacked size, `size - 8` bytes LZSS; image type 3, used by no bank, its blitters are empty |
| `TGA_DATA` | i32 w, i32 h, `w*h*4` bytes (whatever `size` says) |
| `TGA_LZSS` | u16 w, u16 h, `size - 4` bytes LZSS |
| `BMP_DATA` | i32 w, i32 h, `w*h*2` bytes |
| `BMP_LZSS` | u16 w, u16 h, `size - 4` bytes LZSS |
| `TGA_OPGL` | i32 show_w, show_h, w, h; `w*h*4` bytes A B G R (`GL_UNSIGNED_INT_8_8_8_8`), read whatever `size` says |
| `TGA_OPSS` | the same head, `size - 8` bytes LZSS |
| `BMP_OPGL` | i32 show_w, show_h, w, h; `w*h*2` bytes `GL_UNSIGNED_SHORT_5_5_5_1` (R 15-11, G 10-6, B 5-1, A bit 0) |
| `BMP_OPSS` | the same head, `size - 8` bytes LZSS |
| `DDS_OPGL` | a DDS file (DXT1/3/5, mip levels), no flag byte |
| `DDS_OPSS` | the same, LZSS |
| `MTV_INAC` | Percussion Kids: 108 bytes read into `intact_rMtvData` (the MTV interaction table, 27 × i32); other games skip it |
| `ACT_DATA` | an action (below) |
| `FILE_END` | end |

LZSS: Okumura's, as in [[Format ACT]] (`ImageLzssLoad` `0x8056260`).

Pixel layouts of the software (non-GL) types differ by engine; E2000 has no blitters for them (`ImagePut8/16/Tga` are empty), so the E1000 loaders decide:

| Type | Layout |
| --- | --- |
| 8-bit (`PCX_*`) | index into a `PALETTE1`. The loader swaps palette entries 0 and 255 (not the pixels), so pixel 0 shows file entry 255 and pixel 255 entry 0. The colour key is the swapped entry 0 (`DDSetColorKey(surface, pal[0])`). An image takes the palette of the first `show` step of an action frame that draws it (`show` flags & 31; pkids `ActionGroupLoad` end) |
| `BMP_LZSS` | E1000: RGB565 (the loaders write `B>>3 \| G>>3<<6 \| R>>3<<11`), colour key 0 |
| `BMP_DATA` | E2000 `ImageLoadBMP` layout, RGBA5551 |
| `TGA_LZSS` | E1000 (and `biglogo.rom`): `w*h*2` ARGB4444, key = alpha nibble 0. E2000 (`w*h*4`): `TgaMergeBytes` bytes R>>3, G>>3, B>>3, A8. Told apart by the unpacked size |
| `TGA_DATA` | E2000 `TgaMergeBytes` layout |

## Actions

`ACT_DATA`'s payload is the head (`size` = 44):

| Offset | Type | |
| --- | --- | --- |
| 0 | u32 | kind |
| 4 | i32, i32 | x, y (default position) |
| 12 | i32 | frames (≤ 256) |
| 16 | i32 | pictures (≤ 256) |
| 20 | u8 | flag; non-zero sets display flag 0x40 |
| 21 | char[23] | name, Big5, NUL-terminated (junk after the NUL) |

Then `frames` chunks `ACT_STEP` (`u32 size`, 10-byte steps), then per picture an `ACT_POOL` chunk (the picture head) and an `ACTBLOCK` chunk (hit boxes). The loader does not check these inner tags.

Picture head: i16 hot_x, hot_y; u8 flip_h, flip_v; u16 image; u8 hit count; u8 (unused). A hit box is five i16: x, y, w, h, kind (`ActionCrash`: rectangles from the hot spot, scaled).

A step is u8 op, u8, 8 argument bytes; a frame runs until its `show`:

| op | | Arguments (offsets in the step) |
| --- | --- | --- |
| 0 | show | u8 time (+2), u8 picture (+3), u8 layer (+4, & 31), u8 flags (+5: & 31 palette, 0x20 hidden, 0x40 flip vertical, 0x80 flip horizontal), i16 dx, dy (+6, +8) |
| 1 | loop | u16 count (+2) |
| 2 | next | loop end |
| 3 | shadow | u8 count (+2), u16 palette (+4) |
| 4 | shadow off | |
| 6 | layer | u16 (+8) |
| 9 | sound | i16 group sound (+6), the group's sound table ([[Format SNDTAB]]) |
| 10 | spawn | u8 action + 1 (+2), u8 group id (+3), u16 layer + 32000 (+4), i16 dx, dy (+6, +8) |
| 12 | callback | u16 (+2) to the group's callback |
| 14 | alpha | u8 (+2), doubled; 0x80 = opaque |
| 15 | zoom | u16 sx, sy (+2, +4); 32 = 1.0 |
| 16 | rotate | i16 degrees (+2) |

The action's end behaviour (loop, free, hide, fade, hold) is the caller's (`ActionActive` argument), not the file's.

## igs-assets

Format `tsgrom`. Every image → `images/NNNN.png` (DDS through the DDS decoder, 8-bit through its palette and key; `PK0_LZSS` → `images/NNNN.pk0` raw); palettes, image heads, actions, steps, pictures and hits → JSON.
