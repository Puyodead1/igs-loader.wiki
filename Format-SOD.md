SOD: the stage scripts of the E2000 shooters: the stage's enemies, items and traps, their paths and summons, the war zones.

| Game | Files |
| --- | --- |
| Pirate Revenge | `pr/linux/sod/*.sod`, `sod/release27/`, `sod/release36/`, `sod/test/` |
| Gold Captain | `GoldCaptain/sod/*.sod`, `sod/release36/` |

Reversed from `sodReader_LoadFile` (`sship` `0x80C5980`), `sodReader_ReadSODData` `0x80C50E0`, `sodReader_ReadSOD{37,38,39,40,42}CoreObjectData` `0x80C4310`..`0x80C4BF0`, `sodReader_ReadSOD{37,41}OASetting`, and the getters (`sodReader_GetObj*`, `GetPathFrames`, `ObjPathProcess`, `SummonProcess`, `GetWarZoneIndexByZ`, `GetForwardSpeed`, `GetSOD*`).

## Sections

The file is a run of sections: `char name[32]` (right-aligned with spaces, NUL-terminated), `char length[6]` (decimal, NUL-padded), `length` bytes. The loader matches each name against its table (`sodReaderSOD36Header`):

| Name | Record | Read into |
| --- | --- | --- |
| `Version` | `"SOD37"` | checked |
| `Sod37_Cod` | 580 | objects, converted |
| `Sod38_Cod` | 700 | objects, converted |
| `Sod39_Cod` | 1420 | objects, converted |
| `Sod40_Cod` | 1404 | objects, converted |
| `Sod42_Cod` | 1404 | objects, converted |
| `Sod43_Cod` | 1528 | `LoadedObjects`, raw (all shipped files) |
| `Sod37_OASetting`, `Sod40G_OASetting` | 12 | `LoadedObjectsAppSetting`, bytes 0, 4-7, 8 kept; 9 = 0, 10 = 1 |
| `Sod42_OASetting` | 12 | `LoadedObjectsAppSetting`, raw (all shipped files) |
| `Sod37_SODSetting` | 12 | `LoadedSodSetting` |
| `Sod37_WarZone` | 12 | `LoadedWarZones` (≤ 10) |

At most 640 objects; after loading they are sorted by z. Every war zone value is then replaced by the protection chip's answer (`sodReader_MergeBitFieldForIGS036`, shared-RAM command 5).

## Object (`Sod43_Cod`, the in-memory layout)

| Offset | Type | |
| --- | --- | --- |
| 0 | i32 ×3 | x, y, z |
| 12 | i32 | frames |
| 16 | i8 | class: 0 enemy, 1 item, 2 trap; other = empty slot (`IsCoreObjEmpty`) |
| 17 | i8 | type within the class |
| 20 | i32 | id (641 once summoned) |
| 24 | i32 | summoner index (set at load) |
| 28 | i32 ×15 | parameters (`GetObjParameter`; e.g. carried item, gold, appear warning, custom HP) |
| 88 | 30 × 20 | paths |
| 688 | 30 × 28 | summons |

Path: i32 frames, dx, dz (per path: `x += dx / frames`, `z += dz / frames` each frame), delay, type (5 = force forward). Empty when frames ≤ 0 or delay < 0.

Summon: i32 frames (fires when the summoner's setting frame counter equals it), id (of the summoned object), dx, dz (offset from the summoner), two i32, i32 summoned index (set at load). Empty when frames or id < 0.

The older readers copy into the same layout:

| Layout | x, y, z | class, type | id | params | paths | summons |
| --- | --- | --- | --- | --- | --- | --- |
| Sod37 | 0 | 16, 17 | | 20 × 20 | 96 + 16k, the 4 dwords at +4 (type 0) | |
| Sod38 | 0 | 16, 17 | | 20 × 20 | 100 + 20k | |
| Sod39 | 0 | 16, 17 | record index | 20 × 20 | 100 + 20k | 700 + 24k: frames, id |
| Sod40 | 0 | 16, 17 | 20 | 24 × 15 | 84 + 20k | 684 + 24k: frames, id |
| Sod42 | 0 | 16, 17 | 20 | 24 × 15 | 84 + 20k | 684 + 24k: frames, id, dx, dz, a, b |

## Settings

Object setting (12, per object): u8, i32 frames (the warzone frame counter, `AddWarZoneFrames`; summons compare against it), u8 ×3, pad. The other bytes are not read by `sship`.

SOD setting: i32 whole distance, elapsed time, speed.

War zone (12): i32 z, length (the zone spans `z .. z + length + 15992`), forward speed.

## igs-assets

Format `sod`. → JSON: sections; objects with class names, parameters, the non-empty paths and summons (with their slot), settings, war zones.
