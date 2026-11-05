We Dance Online 2's `texture/rom/*.rom` (24 files): [[Format ACT]] with two differences. Reversed from `CActionGroup::vLoad` (`wedo` `0x80736C0`).

## Images

No pixels in the file: every image is a `TEXTURE0` chunk (u32 w, u32 h, a `.tga` name, padded with `0xCD`). The loader replaces the name's last three characters with `dds` and loads `./texture/dds.<lang>/<name>` (`version_iGetLanguage`: 0 `dds.tw`, 1 `dds.cn`, 2 `dds.en`). The set ships `dds.cn` only.

## Pictures

After the frames (`ACT_STEP` chunks as in [[Format ACT]]), each of the `pictures` records is one chunk:

| Offset | Type | |
| --- | --- | --- |
| 0 | char[8] | `ACT_POOL` |
| 8 | u32 | size (8) |
| 12 | i16, i16 | ox, oy (hotspot) |
| 16 | u16 | image |
| 18 | u16 | 0 |

No `ACTBLOCK` hit chunk follows (the Fish games always have one); the parser tells them apart by that tag.

## Names

The 21-byte action names are Big5 (the game never reads them; the tool that wrote them was Big5). igs-assets converts them as Big5 for files under `texture/rom/`, as GBK elsewhere.

## igs-assets

`act`: as [[Format ACT]]; `TEXTURE0` entries carry `file` and `dds` (the path the game loads, `dds.cn`). The DDS files themselves are standard.
