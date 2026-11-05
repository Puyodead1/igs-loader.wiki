Hero of Robots `media/cache/<script>.sbin` (998 files, `igs-assets` format `sbin`): Ogre scripts (`.material`, `.program`, `.compositor`, `.particle`, `.pu`, `.os`) as compiled abstract syntax trees. Written and read by `data/so/Plugin_ScriptSerializer.so` (`Ogre::ScriptSerializerManager`, configured by `data/ScriptCache.cfg`: extension `.sbin`, folder `../media/cache`); `ScriptSerializer::deserialize` (`0x17F0E`) and `readStringTable` (`0x17742`) in the plugin. Little-endian; structures are written whole, padding included.

| Offset | Size | |
| --- | --- | --- |
| 0 | 4 | `OGRE` |
| 4 | 2 | version 1 (+2 padding) |
| 8 | 4 | source modification time |
| 12 | 4 | string table offset |
| 16 | | blocks |

Block header (12): u8 class (+3 padding), u32 type, u32 block id.

| Class | Type | Body |
| --- | --- | --- |
| 2 transition | | u32 direction (2 push the last node, 1 pop), u32 list of the pushed node (object: 1 children, 2 values, 3 overrides) |
| 1 node | 1 atom | u32 line, u32 id, u32 value string |
| 1 node | 3 property | u32 line, u32 name string, u32 id; its children are its values |
| 1 node | other: object | u32 line, name, class, id, u8 abstract (+3), u32 bases, u32 variables; bases × u32 string, variables × (u32 key, u32 value) |
| 3 | | the string table: u32 count, count × (u32 id, u32 length, bytes); its header ends the blocks |

A node's parent is the node on top of the stack (none: the root list).

Outputs: the script rebuilt as text (`<name>`, e.g. `BB_Light.material`), the tree as JSON. 998 files parse.
