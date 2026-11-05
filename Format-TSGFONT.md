The E2000/E1000 2D engine's 1-bit fonts: headerless arrays of glyphs, rows top first, MSB = leftmost pixel. Identical in Pirate Revenge, Gold Captain, Go Go Ball 2, Panda Family and Percussion Kids (`system/`).

Reversed from `TextInit` (`sship` `0x80595A0`), `TextChangeFont` `0x8059A30`, `TextChangAsciiFont` `0x80598A0`, `TextReadWord` `0x805A1B0`, `TextOut` `0x8059C00`, `Big5Code` `0x805A100`, `TextOutRomFile` `0x805A2C0` (the generator).

| File | Glyph | Bytes | Glyphs | Codes |
| --- | --- | --- | --- | --- |
| `font_m24.rom`, `font_k24.rom`, `font_l24.rom`, `font_s24.rom` | 24×24 | 72 | 13094 | Big5, lead 0xA4.. (`FontFileName[0..3]`, `TextChangeFont`) |
| `font_l24.gb` | 24×24 | 72 | 13094 | the same layout; written by `TextOutRomFile` from a 40-column PCX sheet, listed as `FontFileName[6]` (the `.gb` is not GB2312) |
| `font_e24.rom` | 24×24 | 72 | 408 | Big5 symbols, lead 0xA1..0xA3 |
| `font_a24.rom` | 16×24 | 48 | 256 | single-byte codes (`AsciiWordType` 5) |
| `font_a15.rom` | 8×15 | 15 | 256 | single-byte codes (`AsciiWordType` 7; the loader doubles every byte and `TextOut` draws 8×30, each row twice) |
| `STDFONT.15` | 16×15 | 30 | 13094 | Big5, lead 0xA4..; no loader in these binaries opens it |

`Big5Code(lead, trail)`: a code is double-byte when the lead is 0x81..0xFE and the trail 0x40..0x7E or 0xA1..0xFE; index = `157 * (lead - base) + (trail <= 0x7E ? trail - 0x40 : trail - 0x62)`, base 0xA1 for leads ≤ 0xA3 (`font_e24`), 0xA4 otherwise. Anything else is a single-byte code into the ASCII font.

On load every glyph's rows are reversed in memory (bottom row first, for `glBitmap`); the files are top-down.

## igs-assets

Format `tsgfont` (chosen by file name and a whole number of glyphs). → `glyphs.png` (white, alpha = ink; Big5 fonts 157 glyphs per row, one lead byte per row; ASCII 16 per row) and JSON with each glyph's code and, for Big5, the character.
