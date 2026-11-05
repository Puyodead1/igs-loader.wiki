zl engine bitmap font: one 8-bit alpha bitmap per character code.

| Game | Files |
| --- | --- |
| Fish Hunter 4, 6, Final 6, Harpoon Lagoon, Ocean Party | `<game>/system/Font16.fon`, `ChineseFont16.fon` |
| Speed Driver 2 | `race/linux/data/*.fon` |
| We Dance Online 2 | `WeDo/linux/info/font_*.fon` |

Plain in every game. Reversed from `zlFontFile::LoadFont` (Fish Hunter 4 M107CN `0x8152C20`), `CreateTexture`, `zlFontBase::FillA4R4G4B4`.

| Offset | Type | |
| --- | --- | --- |
| 0 | u32 | glyph count |
| 4 | glyphs | per glyph: u8 lead, u8 trail, u8 w, u8 h, `w*h` alpha bytes (rows top-down) |
| end − 1032 | i32, i32 | cell width, cell height |
| end − 1024 | i32[256] | advance of each single-byte code |

The game looks a glyph up as `table[lead][trail]`: a GBK character is (lead byte, trail byte), a single-byte code is (code, 0). It draws a glyph as A4R4G4B4, alpha = the byte's top nibble, white; style bits add a 1-pixel outline.

## igs-assets

`fon`: `glyphs.png` (white, alpha from the font; 64 cells per row, cell = the largest glyph side), `index.json` with each glyph's code and size in sheet order, the cell size and the width table.
