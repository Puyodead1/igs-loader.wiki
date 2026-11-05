Speed Driver 2 car physics (`car/<nn>_<id>/<NN>_<ID>.dat`): one per car, 20 player cars, 5 AI cars and `25_DEF` (the defaults every car is set up against).

Reversed from `sub_812CE2C` (load), `sub_812AA42` (physics init, physics/c/physics.cpp), `sub_811A986` (copies the values into the car).

| Offset | Type | |
| --- | --- | --- |
| 0 | 788 bytes | parameter block (197 words, floats; read byte by byte) |
| 788 | u32 | curve count, must be 31 |
| 792 | curves | 31 × {u32 samples, u32 (unused, 0 at load), f32 range, f32 param, f32[samples]} |

The block's words 42..196 (offset 168..) are the runtime copy of the curve table (count, pointer, range, param per curve, 20 bytes) and are overwritten at load. A curve's samples are evenly spaced over `[0, range]` (`range / (samples − 1)` apart). `sub_811A986` copies words 11..32 (offsets 44..128) into the car (word 28 plus 0.01 × a member-card refit difference), and curves 3, 24, 29, 30 (and the defaults' 11, 24, 25) by index; words 33 and 34 (132, 136) go to the collision model (`sub_82F3640`, `sub_82F36A0`). The words have no names in the binary.

## igs-assets

`sd2car`: `index.json`: every word of the block (offset, as f32 and i32) and every curve with its samples.
