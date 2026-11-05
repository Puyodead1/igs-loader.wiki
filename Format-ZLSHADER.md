zl engine shader library (`*.shader`, text): the materials a model's or scene's meshes name.

| Game | Files |
| --- | --- |
| Speed Driver 2 | `data.ZPK` `data/3d/**/*.z.shader` (133), `race/linux/data/3d/scene/boundary/map/*.z.shader` |
| We Dance Online 2 | `*.shader` (36 are empty files) |

Reversed from Fish Hunter 4 M107CN `LoadShader` `0x80E9430` / `ParseShaderPass` (keyword table `KW_MAP`, 48 entries); Speed Driver 2's keyword strings at `0x83CC6D0`..`0x83CC920`. Syntax as [[Format ZXP]].

```
Shader <name>          a material; meshes select it by name
{
    Ambient r g b a     material colours (also at pass level)
    Diffuse r g b a
    Specular r g b a
    Emission r g b a
    Shininess f
    {                   a pass (any number)
        Map <texture>   the pass's texture (.dds)
        Blend <src> <dst>
        NoCull
    }
}
```

Pass keywords: `Map`, `Blend` (`One`, `Zero`, `SrcAlpha`, `InvSrcAlpha`, `DstAlpha`, `OneMinusSrcColor`, `OneMinusSrcAlpha`, `OneMinusDstAlpha`, `OneMinusDstColor`), compare functions (`Never`, `Less`, `LEqual`, `Greater`, `NotEqual`, `GEqual`, `Always`), cull sides (`Back`, `Front`, `No`, `Disable`), `NoCollide`, `NoBlock`, `NoDraw`, `NoCull`, `NoLight`, `NoFog`, `Flat`, `Depth`, `DepthWrite`, `DepthTest`, `DepthBias`, `tcGen` (`Identity`, `Bump`, `Toon`, `Camera`, `Reflect`, `Environment`, `Eye`), `tcMod` (`Scroll`, `Stretch`, `Transform`, `Turb`, `Grow`; waves `Sin`, `Triangle`, `Square`, `InvSaw`, `Noise`), `tcID`, `RGBGen`, `CubeMap`, `VolumeMap`, `LightMap`, `BumpMap`, `SpecularMap`, `Animap`, `TexBind`, `PolyMode`, `PointSize`, `LineWidth`, `FXFile`, `ZHL`, `TexFilter` (`Nearest`, `Mipmap`, `Anisotropic`, `PyramidalQuad`, `Gauss`), `TexAddress` (`Wrap`, `Mirror`, `Clamp`, `Border`, `MirrorOnce`), `BorderColor`. A missing final `}` is accepted (the loader stops at the end of the file).

## igs-assets

`zlshader`: `index.json` with every statement and block; `unclosed_blocks` when the file ends inside one.
