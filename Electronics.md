# Electronics

Wavie has three circuit boards and a light sensor module.

| Board | What it does |
|---|---|
| Main board | Runs the instrument: processor, motor drivers, probe inputs, power and connections |
| LED array | Carries the three photometer LEDs and their constant-current driver |
| RGB board | Carries the addressable LEDs of the base ring |
| Light sensor | A TSL2591 module facing the LED array across the cell |

The boards are designed in the open. Their schematics and layouts are in the [design files](Design-files), and you can explore them in your browser on [OSHWLab](https://oshwlab.com/fatguy1216/wavie-v0-2).

## The main board

<img src="images/render-mainboard.jpg" alt="Render of the main board with its rear connectors labelled: 24 V, CAN, temperature, pH, ORP, salinity and dissolved oxygen" width="640">

<img src="images/photo-mainboard.jpg" alt="An earlier main board on the bench: the ESP32-S3 module, USB-C, the barrel power jack, the CAN connector, the 3.5 mm temperature jack, two motor drivers with heatsinks and four BNC probe sockets" width="640">

*An earlier main board design, whose functions have been validated on the bench. The latest revision, shown in the render above, has not been manufactured yet; it will be ordered once the project is funded.*

| | |
|---|---|
| Processor | ESP32-S3 module with 16 MB of flash and 8 MB of RAM |
| Wireless | Wi-Fi and Bluetooth Low Energy |
| Motor drivers | Two TMC2209 stepper drivers: one for the valve, one for the pump |
| pH, ORP, dissolved oxygen | Each on its own isolated 16-bit converter (ADS1119), behind its own isolator |
| Salinity | Conductivity circuit with its own oscillator |
| Temperature | DS18B20 digital probe, through a 3.5 mm jack |
| Expansion | CAN bus transceiver |
| USB | USB-C through a USB-to-serial chip, for recovery and development |
| Power | 24 V DC in, regulated on the board to 5 V and 3.3 V |

### Block diagram and power tree

<img src="images/diagram-electronics.svg" alt="Block diagram of the main board: 24 V feeds the stepper drivers, the CAN connector and a buck converter to 5 V; 3.3 V for the logic comes from 5 V; three isolators each make an isolated 5 V supply and carry I2C for the pH, ORP and dissolved oxygen channels" width="900">

*The main board V0.1, drawn from its schematic. 24 V feeds the stepper drivers, the CAN connector and the buck converter; everything else runs from 5 V or 3.3 V, and each isolated probe channel gets its own supply from its ADM3260.*

### Connections at the back

| Connector | For |
|---|---|
| Barrel jack | 24 V power |
| CAN connector | Expansion devices. It also carries 24 V |
| 3.5 mm jack | Temperature probe |
| BNC × 4 | pH, ORP, salinity and dissolved oxygen probes |

### Why the probe inputs are isolated

A pH or ORP electrode produces a tiny voltage from a source with enormous resistance. Stray currents in the tank water from pumps, heaters or other probes easily swamp it. The pH, ORP and dissolved oxygen inputs each have their own galvanic isolation, with both data and power crossing an isolation barrier, so the probes cannot disturb each other or pick up noise through the main board. The pH and ORP inputs also use an amplifier that draws femtoamps from the electrode, so reading it does not load it.

### Why salinity has its own oscillator

A conductivity probe must be driven with alternating current; direct current would damage it. The main board generates that alternating signal itself, and the firmware checks the oscillator is running before it trusts a salinity reading. A stopped oscillator could otherwise produce a believable but wrong value.

### Motors

The two stepper drivers share one serial line to the processor. Over it the firmware sets each motor's current precisely and reads back the drivers' temperature warnings, so it can pause before anything overheats. Both motors run in full steps.

## The LED array

The photometer's three LEDs (540, 615 and 880 nm) and an AW9523B constant-current driver, which sets each LED's brightness in 256 steps. It connects to the main board over I²C and passes the bus on to the light sensor. See [Optics](Optics).

## The RGB board

A ring of addressable RGB LEDs at the base of the tower, with a level shifter so the 3.3 V processor can drive the 5 V LEDs reliably. The crescent logo has its own RGB backlight, driven directly by the main board. See [Lighting](Lighting).

## Water protection

Wavie sits beside a tank of salt water, so the electronics are built to survive the odd spill or leak.

- **Potted boards.** The main board and the RGB board are fully potted: coated in a waterproof material that keeps water off the components.
- **Raised main board.** The main board sits above the RGB board in the base, so water pooling under the unit does not reach it.
- **Splash-resistant sleeve.** The sleeve keeps splashes off the inside.
- **Short-circuit protection** on the main board.

Wavie is **not** fully waterproof. Do not submerge it, and place it where it will not sit in standing water for long.

If water does damage it, the boards and modules can be replaced by the owner, and ReefMetrics will sell replacement parts at cost. See [Repair and parts](Repair-and-parts).

## Firmware updates and recovery

The firmware is being built to update safely. The flash holds two copies of it: an update is written to the copy not in use; after restarting into it, Wavie checks that every part of the instrument answers before it accepts the update. If the check fails, it goes back to the previous version.

If the firmware is ever badly damaged, the USB-C port can be used to re-flash the unit from a computer.

## Calibration data

Each unit is designed to store two kinds of settings:

- **Factory data**, written when the unit is calibrated: the pump's steps per millilitre in each direction, the valve's home offset, the photometer's dark and reference readings and LED levels, and the probe input settings. A copy is to be kept on our server, so a unit can be restored even after a full erase.
- **Your data**: Wi-Fi details, probe calibrations, schedules, alert ranges and lighting choices.

A factory reset clears your data and keeps the factory data, so the unit still works after a reset.
