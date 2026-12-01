# Design files

Wavie's hardware design files are published in the [wavie-hardware repository](https://github.com/reefmetrics/wavie-hardware). They are pre-release designs: they show Wavie as it is being built and will change before Beta Kits ship.

**Downloads:** the [V0.1 design release](https://github.com/reefmetrics/wavie-hardware/releases/tag/v0.1-design) bundles the 18 printable parts as STL files, a BOM (CSV) for each board with LCSC part numbers, and the three EasyEDA Pro projects.

## Mechanical CAD

In [`cad/`](https://github.com/reefmetrics/wavie-hardware/tree/main/cad), made in [FreeCAD](https://www.freecad.org) 1.1 (free). Open `WavieFrame/wavieFrame.FCStd` to see the whole instrument; it links the other parts, so keep the folders together.

| Part | File |
|---|---|
| Frame assembly | `WavieFrame/wavieFrame.FCStd` |
| Main board and RGB board, in 3D | `waviePCB/pcb.FCStd` |
| RGB board outline | `rgbBoard/rgbboard.FCStd` |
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
| Main board (V0.1) | `main-board/` |
| LED array | `led-array/` |
| RGB board | `rgb-board/` |

### View them online

[![Open the boards in EasyEDA on OSHWLab](https://img.shields.io/badge/OSHWLab-Open%20the%20boards%20in%20EasyEDA-1677FF?style=for-the-badge&logo=easyeda&logoColor=white)](https://oshwlab.com/fatguy1216/wavie-v0-2)

All three boards are also published on [OSHWLab](https://oshwlab.com/fatguy1216/wavie-v0-2), EasyEDA's open hardware platform, where you can browse the schematics, the board layouts in 3D and the parts list in your browser, with nothing to install. The printable parts are attached there as STL files.

## What you may do with them

Build, repair and modify a Wavie for your own use, and share your changes with credit. Not for commercial use. See [Licence](Licence).
