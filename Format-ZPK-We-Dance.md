We Dance Online 2's `model/boy/19101501.ZPK`: a [[Format ZPK]] archive that carries its own directory instead of a `.hdr`. Reversed from `zlPack::Load` (`wedo` `0x832FAF0`) and `zlPack::LoadHead` (`0x832F9A0`).

| Offset | | |
| --- | --- | --- |
| 0 | char[12] | `zlPack 0002\0` |
| 12 | | members: u32 unpacked size, zlib |
| dir | | directory: u32 unpacked size, zlib |
| end − 8 | u32 | directory offset |
| end − 4 | u32 | directory size |

The unpacked directory is the `.hdr` layout without its IGS036 prefix: u32 ndirs, {u32 first file, name\0}; u32 nfiles, {u32 dir, u32 offset, u32 size, name\0}; up to 4 bytes of writer slack. Member offsets are from the file's start. The loader looks members up by lower-cased name (hash `h = 33h + c`).

## igs-assets

`wedozpk` (probes over `zpk` when the trailer directory is valid): each member raw under its path, DDS members also as `<member>.png`, the others parsed by their own format; `index.json` with the directories and members.
