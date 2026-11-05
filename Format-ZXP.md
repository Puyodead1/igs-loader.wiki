zl engine model description (`*.zxp`, text): which model and shader file make an object, and its attachments.

| Game | Files |
| --- | --- |
| Speed Driver 2 | `data.ZPK` `data/3d/**/*.z.zxp` (150), `race/linux/data/3d/scene/boundary/map/*.z.zxp` |
| We Dance Online 2 | `*.zxp` |

Reversed from Fish Hunter 4 M107CN `LoadZXP` `0x80C51B0` (and `SaveZXPInfoAscii` for the block keywords); Speed Driver 2 `sub_81AF4B0`.

## Syntax (all zl text scripts)

Lines end in CR LF; a line is a keyword and arguments split by spaces and tabs (`strtok(" \t")`); keywords compare case-insensitively; lines starting `//` or `\\` are comments, lines from one starting `/*` to one starting `*/` a comment block; `{` and `}` alone on a line open and close the block of the statement before. Unknown keywords are ignored (We Dance has a `Scale1.00` line).

| Keyword | Arguments |
| --- | --- |
| `Scale` | f32 x, y, z |
| `Model` | the `.z` file ([[Format ZLZ]]) |
| `Shader` | the shader file ([[Format ZLSHADER]]) |
| `BlendCyc` | animation index, blend time |
| `AttachEmi` | bone, particle file (`.emi`) |
| `HitSphere` | bone, radius |
| `AttachZXP` | bone, another `.zxp` |
| `Raytail` `{ }` | `Texture`, `Blend` src dst, `Color`, `TailNum`, `Time`, `Attach` bone |
| `RayElec` `{ }` | `Texture`, `Blend`, `Color`, `Radius`, `Wave`, `NodeNum`, `Attach` bone bone |

## igs-assets

`zxp`: `index.json` with every statement (keyword, typed arguments, line, block, trailing `//` comment). The same reader serves `zlshader` and `zlmap`.
