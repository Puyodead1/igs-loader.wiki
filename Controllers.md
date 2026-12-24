Wheels, pedals, gamepads and joysticks drive each game's cabinet controls
through its emulated I/O: a wheel's position becomes the board's wheel value,
a pedal its pot value, a stick the crosshair or the turret.  Buttons press
the cabinet keys.  The keyboard keeps working: a held key overrides the
device for that control.

## Devices

| Loader | Backend |
| --- | --- |
| Linux | SDL2 (`libSDL2-2.0.so.0`, loaded at the first frame): GameController for pads, Joystick for the rest; haptic constant force and spring, rumble |
| Windows | XInput (pads, rumble), DirectInput 8 (wheels, pedals, joysticks; constant force and spring, autocentre off); system DLLs only |
| GUI | the same backend as its platform's loader |

- **Classes:** a device is `pad` (XInput or an SDL game controller),
  `wheel`, `pedals` or `stick`, from its type and name.
- **Hot-plug:** devices can come and go while a game runs; the overlay
  shows a notice for 4 s.
- **Axes:** −1..1, down or pulled back = +.  Pad triggers are 0..1.
- **DirectInput:** devices XInput already reads are skipped.  Force
  feedback devices are opened exclusive in the background.

## Controls

A game's controls come from its software-list entry:
`<info name="controls" value="SET [stations]"/>` takes a set from
`hash/controls.xml`; `<info name="control" value="..."/>` adds one.  The
loaders pass them to the core in `IGS_CONTROLS`.

| Kind | Value | Plugin |
| --- | --- | --- |
| `axis` | −1..1 | steering, lean, rudder |
| `pedal` | 0..1 | gas, brake, throttle |
| `aim` | a position: absolute, or moved at `vel=` ranges per second | crosshair |
| `button` | presses its key (on above 0.5, off below 0.35) | everything else |

A plugin reads them through `igs_core.pad_find`, `pad_value`, `pad_aim` and
sends `pad_feedback` (`core/padctl.h`).  An axis or pedal with a bound,
present device replaces the key ramp.

### Bindings

`IGS_PAD_<control>` in the game's ini section (or the environment) replaces
the default.  Alternatives are `;`-separated; the one moved furthest wins.

```
DEVICE/INPUT[:OPTION...]
```

| Part | Values |
| --- | --- |
| DEVICE | `pad`, `wheel`, `pedals`, `stick`, `dev` (any); a number for the n-th (`pad2`); `[text]`: the first device whose name contains it (`[text]2`: the second) |
| INPUT | `aN` axis, `aN+` / `aN-` half, `bN` button, `hNu` / `d` / `l` / `r` hat; pads: `lx ly rx ry` (`lx+` ...), `lt rt`, `a b x y back guide start ls rs lb rb up down left right` |
| OPTION | `inv`; `dz=F` deadzone; `lo=F` / `hi=F` raw value at rest / at full travel; `vel=F` aim speed |

`none` unbinds.  Pad sticks have a 0.15 deadzone (`IGS_PAD_DEADZONE`).
Pedals on a full axis that rests at +1 need `inv`; `lo` / `hi` calibrate
one that does not reach the ends.

### Defaults

| Set | Games | Controls |
| --- | --- | --- |
| `pirate` | Gold Captain, Pirate Revenge | `steer` (lever / rudder), `fire`, `lbutton`, `rbutton`, `coin` |
| `speeddriver2` | Speed Driver 2 | `steer`, `gas`, `brake`, `n2o`, `view`, `gearup`, `geardown`, `start`, `navleft`, `navright`, `coin` |
| `speed` | Speed Driver 3, 4, Power Truck | as `speeddriver2`, with `boost` and `boostl` for `n2o` |
| `speedrider` | Speed Rider | `lean`, `throttle`, `brake`, `boost`, `sensor`, panel `w/s/a/d`, `coin` |
| `speedrider2` | Speed Rider 2 | `lean`, `throttle`, `brake` (both levers), `rearbrake`, `start`, `redline`, panel, `coin` |
| `gogoball2` | Go Go Ball 2 | `aimx`, `aimy` (stick, `vel=1.5`), `throw`, `key1`, `key2`, `coin` |
| `fish N` | Fish Hunter 4, 6, Final 6, Plus 6P, SKL, SKL2, Demon Hunter, Harpoon Lagoon | per station `upN downN leftN rightN fireN betN coinN`: pad N or stick N |
| `crazyshoot 3` | Crazy Shoot | per station `upN downN leftN rightN shoot1N shoot2N shoot3N coinN` |

Driving defaults: `wheel/a0` steers, `wheel/a1:inv` / `wheel/a2:inv` (or
`pedals/a0:inv` / `pedals/a1:inv`) are gas and brake, a pad's `lx`, `rt`,
`lt`.  Button-only games (Ocean Party, Scratch, Hero of Robots, We Dance,
the drum games, MuziBox, Panda Family, SangoMario) take none.

## GUI

The Controllers section of a game's page (closed while a game runs):

- **Devices:** each connected device, its class, axes as bars, buttons and
  hats as lamps, and a force-feedback test pulse.
- **Controls:** per group, the binding text, **Bind** (move the input; Esc
  or 10 s cancels; **+** adds an alternative), **Default**, **None** and the
  live value.  Each alternative opens to invert, deadzone, rest / full raw
  values with **Calibrate**, aim speed and remove.

Bindings are saved to the game's ini section as `IGS_PAD_<control>`.

## Force feedback

Untested on real hardware.  The plugin decodes the game's motor output; the
core sends it to the device driving the control: constant force (+ turns
right), spring (centring) and rumble.  Pads without a force motor get the
rumble only.

| Game | Source | Sent |
| --- | --- | --- |
| Speed Driver 3, 4, Power Truck | the I/O board's motor frame (below) | torque as constant force, the board's position spring |
| Pirate Revenge | word [2] of the exchange, `IOCardMotorValue` | the rudder force; rumble while it shakes |

**Speed engine motor frame** (`GameIO::setMotor`, filled by
`speed::OutputJob` from `FFBMgr`), 22 bytes, or 11 on I/O version 0:

| Byte | Content |
| --- | --- |
| 0 | `C1`; `C7` on I/O version 2 (Speed Driver 4); `C4` on Power Truck, whose frame is 24 bytes |
| 1 | torque: bits 0..6 = abs(force) × 63, bit 7 set for a negative force; the game's positive force turns the wheel left (its menu centring pushes +0.7 √wheel when the wheel is right) |
| 2..4 | lamps, card-reader gate, flags |
| 5..6 | condition gain, 10 bits (0..1023); byte 6 bits 2..7 a flag |
| 7..13 | bit fields, MSB first: deadband 10, coefficient 11 (bit 10 = negative, 0..1023), saturation 7, then the second effect's saturation 7, coefficient 11, deadband 10 (position spring, damper) |
| 14..20 | the same for the third effect and an unused fourth |
| 21 | sum of 0..20 |

The 11-byte form is the torque byte, nine zeros and the sum.  In a race
Speed Driver 3 sends gain 1023, spring coefficient about 370 and saturation
about 25; the spring sent is coefficient / 1023 × gain / 1023.

**Pirate Revenge** (`GameMotor_Process`): `force << 2 | dir << 1`, force
0..15, dir set when force ≤ 0; +15 moves the rudder right.  Hits and fire
(`GameMotor_SetShake`) alternate the direction; the motor is off outside
play.

## Testing

| Variable | Effect |
| --- | --- |
| `IGS_PAD=0` | no controllers |
| `IGS_PAD_LOG=1` | log control values every second and feedback sent |
| `IGS_PAD_SCRIPT="sec:input=value,..."` | a virtual device on a timetable from the first frame; inputs as in bindings (`lx=-1`, `a=1`, `h0u=1`, `a1=0.5`) |
| `IGS_PAD_VIRTUAL=pad\|wheel\|pedals\|stick` | the virtual device's class (default `pad`) |

```
IGS_PAD_LOG=1 IGS_PAD_SCRIPT="15:back=1,15.5:back=0,20:a=1,20.5:a=0,50:lx=-1,60:lx=0" ./run.sh piraterevenge_m101cn
```
