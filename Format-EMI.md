zl engine particle systems (`.emi`): We Dance Online 2 `model/*/` and `scene/*/` (357 files), attached to models by `.zxp` `AttachEmi` and to scenes by `.map` `Emi`.

Reversed from `wedo`: `LoadEmi(char*, zlParticle&, zlTexture*)` `0x8332D10`, `LoadEmi(zlParticle&, zlReader&)` `0x83329C0`, `zlEmitter*::Load` `0x83A07F0`..`0x83A1F40`, `zlForce*::Load` `0x83A5410`..`0x83A6750`. Chunk names are the engine's `Z_CHUNKID_*` strings (`SaveEmi` `0x83325A0`).

## Chunks

Little-endian, `u32 id`, `u32 size`, data, as in the zl `.Z` files. The loader skips top-level chunks up to `0x20000`; a particle's sub-chunks run to an id of `0xFFFFFFFF`. Unknown sub-chunks are skipped by size.

| Id | Name | Data |
| --- | --- | --- |
| `0x20000` | PARTICLE | sub-chunks to -1; may nest |
| `0x20001` | PARTICLE_DATA | below |
| `0x20100` | EMITTER | type name, the type's fields |
| `0x20200` | FORCE | type name, the type's fields |

PARTICLE_DATA:

| Offset | Type | |
| --- | --- | --- |
| 0 | f32[3] | zlParticle+192 |
| 12 | f32[3] | zlParticle+204 |
| 24 | u32, u32 | zlParticle+252, +256 |
| 32 | u32 | particle count (virtual +124) |
| 36 | char[] | texture, NUL-terminated |
| +0 | f32[17] | parameters (zlParticle+264) |
| +68 | u32[16] | colours, each through the renderer's colour conversion |
| +132 | f32[2] | parameters |

Emitters and forces (fields after the NUL-terminated type name):

| Type | Fields |
| --- | --- |
| Line | f32[3] |
| Rect | f32[3], f32[3] |
| Plane | f32[3], f32[3], f32, f32 |
| Disk | f32[3], f32, f32 |
| Sphere | f32, f32 |
| Points | u32 n, n × f32[3] |
| Mesh | 8 bytes, a zl mesh (`MESH_HEAD`/`MESH_HEAD2`, `MESH_DATA` chunks to -1, as in `.Z`) |
| Acceler (force) | f32[3] |
| Push, Gravity | f32[3], f32 |
| Twirl, Rotate | f32[3], f32[3], f32 |
| Wave | f32[5] |

`MESH_DATA`: u32 fvf, u32 vertices, u32 indices, then (when both are non-zero) u32 bytes + vertices and u32 bytes + indices. fvf (`zlMeshBase::SetFVF` `0x830D240`): `0x2` position f32[3], `0xC` blend weights + indices (32 bytes), `0x10` normal, `0x20` 4 bytes, `0x40` diffuse, `0x80` specular, bits 8–11 texture sets, each sized by 2 bits from bit 16 (0: 2 floats, 1: 3, 2: 4, 3: 1), `0x2000` 32-bit indices (else 16-bit). Triangle lists.

## igs-assets

`wedoemi`: `index.json` with every chunk; Mesh emitters also as `<name>.obj` / `.mtl`.
