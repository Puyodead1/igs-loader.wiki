zl engine effect files (`.zhl`): a GLSL program and its inputs, named by `.shader` `ZHL` lines. We Dance Online 2 `model/*/`, `scene/*/` (75 files, 3 empty).

Reversed from `zlEffect::Load` (`wedo` `0x82FECD0`) and `zlEffectMgr::LoadZHL` (`0x8300900`). Text, read with `zlReader::GetNextTok` (`0x8300EE0`): one statement per line, words split on spaces and tabs; lines starting `//` or `\\` and `/*` … `*/` blocks are comments. Unknown words are ignored.

| Statement | Arguments | |
| --- | --- | --- |
| `Name` | name | effect name |
| `Vertex` | flags… | vertex inputs (`GetVertexTypeFlag`) |
| `GLSL` | file | the GLSL source (OpenGL renderers only) |
| `FX` | file | a DirectX effect (DX renderers only) |
| `Set` | param, floats… | uniform (type 10) |
| `SetVec4` | param, floats… | vec4 uniform (type 35) |
| `SetMat4` | param, floats… | mat4 uniform (type 38) |
| `Alias` | param, semantic | binds a uniform to an engine value (`KW_SHADERKEY`, 54 names: `World`, `WorldViewProjection`, `Texture0`..`Texture9`, `lightPos`, `eyePos`, `FogColor`, `ScrW`, …) |
| `Texture` | param, file, flags… | a texture; flags `Cube`, `1D`, `2D`, `3D`, `NoMip`, `NoCompress` |
| `TextureID` | param, id | a texture by engine id |

## igs-assets

`wedozhl`: `index.json` with every statement in order.
