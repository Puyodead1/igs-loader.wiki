`volume.desc`: Panda Family's per-sound volume list, `PF/pf_data/volume.desc`.

Path from `voldesc.ini` (`DescriptorFilePath`, read by `sub_806FAB0`; its other keys are the volume tool's colours, `SoundFileNameFilter`, `SoundFileInitPath`, `PlatformMaxVolume`). `VolDesc_LoadDescriptor` (`PF.bin` `0x80700C0`, `sys/c/voldesc.c`) reads it with `fscanf("%s %d\n")` into a linked list of 168-byte nodes; `_SaveDescriptor` (`0x8070E80`) writes it back in the same form from the operator's volume tool.

Text, one line per sound: `<file name> <volume>\n`. The name is a bare file name (74-byte field) looked up under `sound/`; the volume is kept as a byte (0..255; the tool caps it at `PlatformMaxVolume`, 85).

## igs-assets

Format `pfvol` (probe: every line is `<name> <0..255>\n`; `.desc` breaks ties). → JSON: the list.
