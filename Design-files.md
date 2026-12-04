# Design files

Wavie's hardware design files are published in the [wavie-hardware repository](https://github.com/reefmetrics/wavie-hardware). They are pre-release designs: they show Wavie as it is being built and will change before Beta Kits ship.

**Downloads:** the [V0.2 design release](https://github.com/reefmetrics/wavie-hardware/releases/tag/v0.2-design) bundles the 18 printable parts as STL files, a BOM (CSV) for each board with LCSC part numbers, Gerber and drill files for each board, the schematics as PDFs, and the EasyEDA Pro project.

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

## Printed parts

The [V0.2 design release](https://github.com/reefmetrics/wavie-hardware/releases/tag/v0.2-design) has these 18 parts as STL files, in millimetres.

| STL | What it is |
|---|---|
| `wavie-frame.stl` | The frame that holds the three tiers |
| `wavie-sleeve.stl` | The outer sleeve that slides over the frame |
| `wavie-base-plate.stl` | The base plate |
| `wavie-diffuser.stl` | The diffuser over the RGB ring |
| `wavie-logo-insert.stl`, `wavie-logo-led-bracket.stl` | The crescent logo and the bracket for its backlight |
| `wavie-valve-body.stl`, `wavie-valve-top.stl` | The rotary pinch valve |
| `wavie-manifold.stl` | The eight-tube manifold every liquid passes through |
| `wavie-pump-cover.stl`, `wavie-pump-motor-plate.stl`, `wavie-pump-roller-carrier.stl`, `wavie-pump-roller.stl` | The peristaltic pump head |
| `wavie-cuvette.stl` | The cell: 10.5 mm square inside, 0.7 mm walls |
| `wavie-cuvette-holder.stl`, `wavie-cuvette-cap.stl`, `wavie-cuvette-tube-slot.stl` | The holder, cap and tube guide around the cell |
| `wavie-stirrer-magnet-holder.stl` | Holds the stirring magnet on the stirrer motor |

The manifold is printed in Formlabs Rigid 10K resin for its chemical resistance; see [Parts and links](Parts-and-links). The other parts were ordered from [JLCPCB's 3D printing service](https://jlcpcb.com/3d-printing), so no printer of your own is needed: upload the STL, choose the material, and they are printed and shipped. These are the settings used for the November 2026 set:

| Parts | Process | Material | Finish |
|---|---|---|---|
| Frame, sleeve, base plate, valve body and top, pump motor plate, roller carrier and rollers (3), cuvette holder, cap and tube guide, logo LED bracket | SLA resin | Imagine Black | General sanding |
| Logo insert | SLA resin | 8001 resin, transparent | |

The 14 parts in that order cost about $16.50 to print, before shipping. The diffuser and pump cover were printed in an earlier batch.

## Circuit boards

In [`pcb/`](https://github.com/reefmetrics/wavie-hardware/tree/main/pcb), as one EasyEDA Pro project, `wavie-v0.2.epro`, which holds the schematic, board layout and parts of all three boards. Import it into [EasyEDA Pro](https://pro.easyeda.com) (free, in the browser) with File → Import → EasyEDA Pro, then export Gerbers, a BOM or anything else you need. KiCad can also import them.

| Board | Layers | Size |
|---|---|---|
| Main board (V0.2) | 4 | 70 × 70 mm |
| LED array | 2 | 25.4 × 20 mm |
| RGB board | 2 | about 89 × 89 mm |

### View them online

[![Open the boards in EasyEDA on OSHWLab](https://img.shields.io/badge/OSHWLab-Open%20the%20boards%20in%20EasyEDA-1677FF?style=for-the-badge&logo=easyeda&logoColor=white)](https://oshwlab.com/fatguy1216/wavie-v0-2)

All three boards are also published on [OSHWLab](https://oshwlab.com/fatguy1216/wavie-v0-2), EasyEDA's open hardware platform, where you can browse the schematics, the board layouts in 3D and the parts list in your browser, with nothing to install. The printable parts are attached there as STL files.

## What you may do with them

Build, repair and modify a Wavie for your own use, and share your changes with credit. Not for commercial use. See [Licence](Licence).
