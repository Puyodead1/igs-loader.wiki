`TSG_DEMO`: the E2000 engine's screen recordings, played as attract previews.

| Game | Files | Frame |
| --- | --- | --- |
| Pirate Revenge | `pr/linux/preview/area*.dem`, `boss*.dem` | 320×240 (or 640×480) |
| Panda Family | `PF/preview/stage*.demo` | 340×415 (or 170×207) |

`SaveStart` (`sship` `0x806ED00`) records to `/fec_data/YYYY-MM-DD_HHMMSS.demo`. Reversed from `GamePreviewActive` / `GamePreviewProcess` (`sship` `0x806F260` / `0x806F610`; Panda Family `PF.bin` `0x806D4D0` / `0x806D8B0`).

`"TSG_DEMO"`, then pages `tag[8]`, `u32 size`, payload:

| Tag | Payload |
| --- | --- |
| `PAGEDATA` | runs over the previous frame: u16 n; bit 15 set: skip `n & 0x7FFF` pixels; else n pixels follow |
| `LZSSPAGE` | u32 unpacked size, `size - 4` bytes LZSS ([[Format ACT]]) of the same runs |
| `" FILEEND"` | end; the player clears the frame and rewinds |

Pixels are XRGB1555 (R 14-10, G 9-5, B 4-0; the player shifts each left by 3). Rows are bottom-up (the recorder reads the GL frame buffer). The frame size is not in the file: the caller passes a mode (1 or 3 → the small size); each page covers the whole frame, which is how igs-assets finds it.

## igs-assets

Format `tsgdemo`. → `frames/NNNNN.png`, one per page; JSON: size, frame count, the pages (tag, offset, size, unpacked).
