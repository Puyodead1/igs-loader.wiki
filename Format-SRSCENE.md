Speed Rider scene scripts (`igs-assets` formats `srdesc`, `srinfo`, `srhe`, `srtexinf`). Addresses in the assembled `SR` ([[Speed Rider]]). The same files sit under `script/` and `script_hascard/`.

## script/ground/**/<name>.desc (56)

Named by `[SceneDescPath]:` / `[StoryDescPath]:` in the stage's `Initial.txt`; read by `sub_8330DD0` (called from `sub_8333E70`):

| Line | |
| --- | --- |
| 1 | scene id, `<GUID>@<number>` |
| 2 | collision mesh file (`.he`, a tool-side name) |
| 3 | number, passed to `sub_83324C0`, which ignores it |
| 4, 5 | `SR_TerrainInfo.xml`, `SR_TerrainInfo.h` (the exporter's) |
| 6 | layout id; must equal the game's own (`46a6e077-…`), else the load fails |
| 7 | the `.info` file, next to the `.desc` |

## <name>.info (56)

Whitespace-separated text (`istream >>`): the scene id line (must equal the `.desc`'s), fields per record (28), record count, count × fields numbers, one last number. Field k of a record goes to trigger handler k (`sub_8333E70` registers 28).

## script/he/<name>.he (18)

The collision mesh, `CDTerrain`'s half-edge structure (`sub_82D7670`; file named by `HeFile` in `script/game/*.csv`):

| Offset | Size | |
| --- | --- | --- |
| 0 | 4 | 52 (header size) |
| 4 | 4 | XOR of the 13 header words (`sub_82D6D50`) |
| 8 | 52 | header: u32 ?, vertices, half-edges, faces, the tool's base addresses of the three arrays, f32 bbox max[3], min[3] |
| 60 | 28 × v | vertex: f32 position[3], normal[3], half-edge pointer |
| | 16 × h | half-edge: face, twin (0 none), next, vertex pointers |
| | 20 × f | face: half-edge pointer, f32 plane[4] |

Pointers are the exporter's addresses; the loader rebases them by the stored bases. The parser checks every link and that every face's loop closes.

## ui/tex/output/2dtexture.inf (2)

`sub_84216C0`: lines, `//` comments; one-token lines (`[PAGEn]`) are skipped; image lines `<source.tga> <atlas.dds> <atlas w> <atlas h> <x0> <y0> <x1> <y1>`, UVs = coordinates / atlas size; a duplicated source is an error.

## Outputs

JSON; `.he` also `mesh.obj` (Wavefront). 56 `.desc`, 56 `.info`, 18 `.he`, 2 `.inf` parse.
