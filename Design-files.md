# Design files

Wavie's hardware design files are published in the [wavie-hardware repository](https://github.com/reefmetrics/wavie-hardware). They are pre-release designs: they show Wavie as it is being built and will change before Beta Kits ship.

## Mechanical CAD

In [`cad/`](https://github.com/reefmetrics/wavie-hardware/tree/main/cad), made in [FreeCAD](https://www.freecad.org) 1.1 (free). Open `WavieFrame/wavieFrame.FCStd` to see the whole instrument; it links the other parts, so keep the folders together.

| Part | File |
|---|---|
| Frame assembly | `WavieFrame/wavieFrame.FCStd` |
| Mainboard and RGB ring board, in 3D | `waviePCB/pcb.FCStd` |
| RGB ring board outline | `rgbBoard/rgbboard.FCStd` |
| Cell and holder | `cuvette/cuvette.FCStd` |
| Peristaltic pump (NEMA 11) | `Nema11Pump/NEMA11Pump.FCStd` |
| Rotary pinch valve | `rotaryPinchValve/rotaryvalvebody.FCStd` |
| Eight-tube manifold | `manifold/circular8tubemanifold.FCStd` |
| Valve motor (NEMA 17) | `stepperMotor/stepper_motor.FCStd` |
| Home switch | `limitSwitch/limitswitch.FCStd` |

## Circuit boards

In [`pcb/`](https://github.com/reefmetrics/wavie-hardware/tree/main/pcb), as EasyEDA Pro projects (`.epro`). Each file holds the schematic, the board layout and the parts. Import it into [EasyEDA Pro](https://pro.easyeda.com) (free, in the browser) with File → Import → EasyEDA Pro, then export Gerbers, a BOM or anything else you need. KiCad can also import them.

| Board | Folder |
|---|---|
| Mainboard (V0.1) | `mainboard/` |
| LED board | `led-board/` |
| RGB ring board | `ring-board/` |
| Logo backlight | `logo-board/` |

## What you may do with them

Build, repair and modify a Wavie for your own use, and share your changes with credit. Not for commercial use. See [Licence](Licence).
