zl engine scene description (`*.map`, text): a course's scene file, shaders, sky and fog.

| Game | Files |
| --- | --- |
| Speed Driver 2 | `data.ZPK` `data/3d/scene/*/map/*.map` (37), `race/linux/data/3d/scene/boundary/map/*_bounding.map` |
| We Dance Online 2 | `scene/**/*.map` |

Reversed from Fish Hunter 4 M107CN `LoadMap` `0x8121660`, `LoadSky` `0x8127270`, `LoadFog` `0x8097DB0`; Speed Driver 2 `sub_82080E0`. Syntax as [[Format ZXP]].

| Keyword | Arguments |
| --- | --- |
| `Shader` | the scene's shader file ([[Format ZLSHADER]]) |
| `SceneZ` | the scene ([[Format ZLZ]], `.map.z`) |
| `Sky` `{ }` | `UseSphere`, `WorldSize`, `SkySize`, `SkySlice`, `SkyHeight`, `RingSize`, `RingSlice`, `RingHeight`, `ShaderFile`, `SkyShader` texture, a nested `Fog` block |
| `Fog` `{ }` | `Enable` / `Range` True/False, `Start`, `End`, `Density`, `Color RGBA(r,g,b,a)`, `PMode`, `VMode` (`None`, `Linear`, ...) |

## igs-assets

`zlmap`: `index.json` with every statement; `RGBA(...)` becomes `{r, g, b, a}`, True/False booleans.
