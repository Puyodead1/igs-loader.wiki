Hero of Robots `media/osmbin/<name>.osmenc` (4288 files, `igs-assets` format `osmenc`): the game's OgreMax scenes (`.osm` XML, kept plaintext under `media/`) compiled to a boost::serialization text archive and encrypted.

## Loading

`OsmMgr::LoadOSMFile` (`0x88FBF40`): `Encrypt_iAESCryptoForFile` reads `<folder><name>` + `enc` and decrypts it with the FPGA cipher ([[Sound Crypto]]; mask `asset_mask`, [[Keys]]). The last 4 plaintext bytes are the text length, big-endian (1..0x7FFFF). Files over 0x80000 bytes are read without decryption (`Encrypt::AES_iCryptoForFile` `0x89193C0`); the two such files (`eff_energy_ball_04`, `eff_multi_firesword01_B_ALL`) are no archive either way and are not parsed. `OsmMgr::LoadFromCharArray` (`0x88FA0A0`) loads an `OsmParser` from a `text_iarchive`; on failure the game falls back to `LoadFromOSMBinIndividual`.

## The archive

`22 serialization::archive 5`, then the objects: numbers and length-prefixed strings (`<n> <bytes>`) separated by whitespace. Boost's rules as this build writes them:

- A class's first use is preceded by its tracking level and version (all 0 here).
- A tracked object (tracking 1) is followed by its object id, numbered in load order.
- A pointer is a class id (−1 null); class ids follow registration order, the pointed-to class being registered before its id is read. A pointer to an object already read is its object id.
- Collections: count, item version, items (each `std::pair` a class).

Classes (`iserializer<text_iarchive, T>::load_object_data`, `0x8910D50`..`0x89167CA`):

| Class | Members |
| --- | --- |
| `OsmParser` | string name, u32 type (0 scene, 1 actor, 2 cameras), `OSMSceneFile *`, `OSMActorFile *`, `OSMCameraFile *`, `OSMHeader *` |
| `OSMHeader` | f32 lightColor[3], bkgcolor[3], string |
| `OSMSceneFile` | header, s32 sceneManager, s32 fog type, f64 density, linearStart, linearEnd, f32 fog color[3], s32 shadow type, tex_size, tex_count, f32 shadow color[3], map<string, OSMLight *>, map<string, OSMEntity *> |
| `OSMActorFile` | header, map<string, OSMEntity *>, map<string, f64> |
| `OSMCameraFile` | header, map<string, OSMCamera *> |
| `OSMEntity` | string name, filename, parent, bool hidden, CastShadows, ReceiveShadows, `OSMTransInfo`, map<string, OSMAnim *>, map<string, f64> (animation lengths), map<string, string>, string |
| `OSMLight` | string name, type, bool on, CastShadows, f64 intensity, `OSMTransInfo`, f32 color[3], specular[3], map<string, OSMAnim *>, map<string, f64> |
| `OSMCamera` | string name, f64 FOV, `OSMTransInfo`, map<string, OSMAnim *>, string target, `OSMTransInfo` target, map<string, OSMAnim *> target, map<string, f64> |
| `OSMAnim` | string name, bool loop, f64 length, u32 key count, vector<`OSMKeyFrame`> |
| `OSMKeyFrame` | f64 time, f64 FOV (radians; XML degrees), `OSMTransInfo` |
| `OSMTransInfo` | f32 position[3], rotation x y z w, scale[3] |

The XML names come from the compiler (`OsmParser::_ParseOSMScene` `0x891D350`, `_ParseOSMEntities`, `_ParseOSMAnimations`, `_ParseOSMHader`, `_ParseOSMShadowTech`, `_ParseOSMFogMode`). Bools are written `true` / `false`, as the compiler compares (the source files' `yes` reads as false).

## Outputs

`<name>.osm` (the rebuilt `oe_scene` XML), `<name>.json` (every member), `<name>.archive.txt` (the decrypted archive). 4286 files parse.
