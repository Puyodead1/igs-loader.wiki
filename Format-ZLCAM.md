zl engine camera paths (`*.cam`): the replay and live-show cameras.

| Game | Files |
| --- | --- |
| Speed Driver 2 | `data.ZPK` `data/cam/**/*.cam` (804); `race/linux/data/3d/scene/boundary/map/*_cam01.cam` |
| We Dance Online 2 | `*.cam` |

Reversed from Fish Hunter 4 M107CN `LoadCam` `0x8091580`, `LoadZ(zlCamera&)` `0x8091350`, `zlcamera_iProcess` (key interpolation); Speed Driver 2 `sub_817B850`, `sub_817B620`.

Chunks as in [[Format ZLZ]], up to `0xFFFFFFFF`; the loader takes chunk `0x10200`:

| Type | |
| --- | --- |
| char[] | name |
| u32 | keys |
| per key, 52 bytes | f32 time, f32 fov (degrees), f32 near, f32 far, f32[3] eye, f32[3] target, f32[3] up |

The game interpolates linearly between keys and feeds fov/near/far to `zlCamera::SetPersective`, eye/target/up to `LookAt`.

## igs-assets

`zlcam`: `index.json` with every key.
