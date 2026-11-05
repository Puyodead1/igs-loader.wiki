Speed Driver 2's 2D image table, `race/linux/data/inf/2dtexture.inf` (also `2dtexture_all.inf`, `2dtexture_ddsold.inf`): every 2D sprite as a rectangle of a texture in `data.ZPK`, grouped in pages the IGS036 loads (message 0x13) and releases (0x19).

Reversed from `sub_8058372` (load page, system/c/2ddraw.cpp, up to 1300 images) and `sub_8058938` (release).

```
[PAGE<n>]
<texture> <tex_w> <tex_h> <x0> <y0> <x1> <y1> <cols> <rows>
```

Scanned with `"%s %d %d %d %d %d %d %d %d"`; lines with fewer fields are skipped (2dtexture.inf has one). The rectangle holds a `cols × rows` grid of frames, each `(x1−x0)/cols × (y1−y0)/rows`; the game keeps `tex_w − 2`, `tex_h − 2` and texture coordinates `x / tex_w`, `y / tex_h`. Images are numbered in load order across the loaded pages.

## igs-assets

`sd2tex`: `index.json` with every page and image (and the skipped lines).
