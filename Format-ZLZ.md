zl engine binary models (`*.z`) and scenes (`*.map.z`).

| Game | Files |
| --- | --- |
| Speed Driver 2 | `data.ZPK` members `data/3d/model/**/*.z`, `data/3d/scene/**/*.z`, `*.map.z`; `race/linux/data/3d/scene/boundary/map/*_bounding.z`, `*_bounding.map.z` |
| We Dance Online 2 | `WeDo/linux/**/*.Z`, `scene/**/*.map.z` (all parse with this module) |

Reversed from Fish Hunter 4 M107CN, whose engine has symbols (`LoadZ(zlModel&, zlReader&, bool)` `0x80C4080`, `LoadZ(zlMesh&)` `0x80B7A00`, `LoadZ_MESH_HEAD` / `HEAD2`, `LoadZ(zlMeshBase*)` `0x80B0BD0`, `zlMeshBase::SetFVF` `0x80A3500`, `LoadZ(zlBone&)`, `LoadZ(zlAnimation&)`, `LoadZ2`, `LoadZ(zlTrack&)`, `LoadZ(zlSkinMesh&)`, `LoadZ(zlMorphMesh&)`, `LoadZ(zlMorphTrack&)`, `LoadZ(zlShadowMesh&)`, `LoadZ(zlScene*)` `0x81213C0`, `LoadZ_STOCK`, `LoadGeomMov`, `LoadZ(zlOctTree&)`, the `SaveZ_*` writers for names); Speed Driver 2's copies are byte-identical in size: model `sub_81AE380`, mesh `sub_81A1CF0`, heads `sub_81A1A00` / `sub_81A1700`, skeleton `sub_819D9C0`, track `sub_81A0800`, animations `sub_81A7AB0`, morph `sub_81ADD50`, shadow `sub_81ADFF0`, scene `sub_8207E30`, stock `sub_8206C50`, objects `sub_8207B60`, octree `sub_82052B0`.

## Chunks

`u32 id, u32 size, data`. A container's children end with `u32 0xFFFFFFFF` (counted in its size). The loader reads known chunks field by field and continues where the content ends, skipping only unknown ids by `size`; the boundary scenes' tri-mesh chunks state 4 bytes more than they hold, and the on-disk boundary scenes end in zero padding. The file is a model chunk (`0x10000`) or a scene chunk (`0x100000`).

| Id | Name | Data |
| --- | --- | --- |
| `0x10000` | model | children, end mark |
| `0x10001` | model head | name, u32 counts: animations, meshes, meshes (second list), morph meshes, skin meshes |
| `0x10010` | mesh | children (head, mesh data per LOD), end mark |
| `0x10013` | mesh head | name, shader name, u32 index, u32 (0), u32 LODs, f32[3] min, f32[3] max |
| `0x10014` | mesh head 2 | as `0x10013`, then u32 flags |
| `0x10011` | mesh data | u32 FVF, u32 vertices, u32 indices; when both > 0: u32 bytes + vertex buffer, u32 bytes + index buffer |
| `0x10020` | skeleton | u32 bones, then that many bone chunks (no end mark) |
| `0x10021` | bone | name, i32 id, i32 parent (−1 root), f32[3] position, f32[4] rotation (quaternion), f32[3] scale |
| `0x10022` | bone 2 | as `0x10021`, then f32[16] matrix |
| `0x10030` | animation | f32 length, u32 tracks, then that many track chunks |
| `0x10035` | animation 2 | name, then as `0x10030` |
| `0x10031` | track | u32 bone, u32 keys, f32[keys] times, key chunks, end mark |
| `0x10032` / `0x10033` / `0x10034` | track keys | positions f32[3], rotations f32[4], scales f32[3] per key |
| `0x10040` | skin mesh | head, mesh data, influence chunks, end mark |
| `0x10041` | skin influences | u32 groups; per group u32 n, n × {i32 bone, f32 weight, f32[3] position, f32[3] normal} |
| `0x10042` | skin influences + basis | as `0x10041`, records add f32[3] tangent, f32[3] binormal (56 bytes) |
| `0x10043` | skin bones | u32 vertices; per vertex f32[3] position, normal, tangent, binormal, u32 n, n × {i32 bone, f32 weight} |
| `0x10050` | morph mesh | head, mesh data, morph tracks, end mark |
| `0x10051` | morph track | u32 frames; `0x10052` f32[frames] times, `0x10053` u32 vertices + frames × vertices × {position, normal}, `0x10054` the same with tangents (48 bytes); end mark |
| `0x10070` | shadow mesh | mesh data, `0x10072` vertex map: u32 n, n × {u32 k, i32[k], u32 m, f32[4][m]}; end mark |
| `0x100000` | scene | children, end mark |
| `0x100100` | octree | u32 depth, u32 nodes, f32[3] min, max, node chunks (skipped by the loader), end mark |
| `0x100300` | stock | meshes (`0x10010`), `0x100302`..`0x100305`, end mark |
| `0x100302` | names | u32 n, n strings |
| `0x100303` | poly mesh | u32 polys, f32[3] min, max; per poly f32[4] plane, u32 n, f32[3][n] vertices, f32[4][n] edge planes, f32[3] min, max |
| `0x100304` | object defs | u32 n, n × {i32 type, kind, object, target} |
| `0x100305` | tri mesh | f32[3] min, max, u32 n, f32[3][n] vertices, u32 k, i32[k] indices, u32 m, f32[3][m] normals |
| `0x100400` | objects (`zlGeomMov`) | u32 n; per object i32 id, type, object, shader, f32[3] position, f32[4] rotation, f32[3] scale, f32[16] matrix, f32[3] min, max |

Strings are NUL-terminated, GBK. A mesh's shader name selects the `Shader` block of the model's `<model>.shader` file ([[Format ZLSHADER]]), a scene's `<base>.z.shader`.

## FVF

`zlMeshBase::SetFVF`, Direct3D style; components in this order:

| Bit | Component |
| --- | --- |
| `0x2` | f32[3] position |
| `0x10` | f32[3] normal |
| `0x20` | f32 point size |
| `0x40` | u32 diffuse ARGB |
| `0x80` | u32 specular ARGB |
| `0xF00` | texture sets (count); set i's size in bits `16+2i`: 0 two floats, 1 three, 2 four, 3 one |
| `0x2000` | 32-bit indices (else 16-bit) |

Indices are triangle lists.

## igs-assets

`zlmodel`, `zlscene`. `index.json`: the chunk tree with every field (skeleton, animation keys, skin weights, collision polys, objects). Entries `<file>.json` (every mesh and LOD: positions, normals, colours, texture coordinates, triangles) and `<file>.obj` + `<file>.mtl` (one object per mesh and LOD, V flipped; materials from the shader file's first `Map`, as `../<texture>.png` inside `data.ZPK`).
