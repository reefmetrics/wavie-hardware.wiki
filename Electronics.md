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

*The first main board, V0.1, whose functions have been validated on the bench. The render above is V0.2; bare V0.2 boards have been made but are not yet assembled.*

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

### System block diagram

<img src="images/diagram-electronics.svg" alt="System block diagram: a 24 V supply feeds the main board, which makes 5 V and 3.3 V; the ESP32-S3 connects to the USB-serial chip, CAN, the temperature probe, two stepper drivers, the stirrer, the home switch, the RGB ring and the logo light; an I2C bus runs to the LED array with its light sensor and to three isolated probe channels; salinity is read by the ESP32 ADC; the probes plug into two dual BNC connectors" width="1000">

*The V0.2 electronics: the main board, the LED array, the RGB board and the parts that plug into them, drawn from the V0.2 board files. 24 V feeds the stepper drivers, the CAN connector and the buck converter; everything else runs from 5 V or 3.3 V, and each isolated probe channel gets its own supply from its ADM3260.*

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

A conductivity probe must be driven with alternating current; direct current would damage it. The main board generates that alternating signal itself, and the firmware is designed to check the oscillator is running before it trusts a salinity reading. A stopped oscillator could otherwise produce a believable but wrong value.

### Motors

The two stepper drivers share one serial line to the processor. Over it the firmware sets each motor's current precisely and reads back the drivers' temperature warnings, so it can pause before anything overheats. Both motors run in full steps.

### I²C addresses

Everything below shares the processor's one I²C bus. The isolators pass the bus straight through, so every device, including the three probe converters, needs its own address. Fixing an I²C address conflict found on V0.1 was one of the V0.2 changes. Each ADS1119 is now set by tying its A0 and A1 pins on the isolated side:

| Device | Address | Set by |
|---|---|---|
| pH converter (ADS1119, U27) | 0x40 | A0 and A1 to ground |
| ORP converter (ADS1119, U30) | 0x41 | A0 to the isolated +5 V, A1 to ground |
| Dissolved oxygen converter (ADS1119, U33) | 0x44 | A1 to the isolated +5 V, A0 to ground |
| Light sensor (TSL2591) | 0x29 | Fixed |
| LED driver (AW9523B, on the LED array) | in 0x58 to 0x5B | Address pins on the LED array |

### Power budget

Estimated from datasheets: about 2–3 W idle, 12–14 W while a motor runs a test, and about 23 W in the worst case, against the 60 W rating of the power jack. The working is on [Design calculations](Design-calculations#power-budget).

### Cables and pinouts

Read from the board files. Pin 1 is marked on each board.

| Main board | Connector | Pin 1 | Pin 2 | Pin 3 | Pin 4 | Goes to |
|---|---|---|---|---|---|---|
| U14 | JST PH, 4-pin (B4B-PH-K-S) | SCL | SDA | +3.3 V | GND | LED array CN1 |
| U15 | Molex 1724480004, 4-pin | CAN H | CAN L | +24 V | GND | Expansion devices. EasyEDA shows its second set of pads as three unrouted connections; they are left unjoined on purpose |
| U7, U9 | JST XH, 4-pin | Coil A | Coil A | Coil B | Coil B | The two stepper motors (U7 from driver U2, U9 from driver U3) |
| U12 | JST XH, 2-pin | Switch | GND | | | Valve home switch |
| U13 | JST XH, 2-pin | +5 V | Switched low side | | | Stirrer motor |
| U35 | JST XH, 3-pin | +5 V | Data (3.3 V) | GND | | RGB board; the level shifter is on the RGB board |
| U36 | JST XH, 4-pin | +5 V | Red | Green | Blue | Logo backlight, common anode |
| U24 | 3.5 mm jack | | | | | DS18B20 probe: data, +3.3 V and GND |

| LED array | Connector | Pin 1 | Pin 2 | Pin 3 | Pin 4 | Goes to |
|---|---|---|---|---|---|---|
| CN1 | JST SH, 4-pin (Qwiic order) | GND | +3.3 V | SDA | SCL | Main board U14 |
| CN2 | JST SH, 4-pin (Qwiic order) | GND | +3.3 V | SDA | SCL | TSL2591 light sensor module |

**The main board to LED array cable is not one-to-one.** U14 and CN1 run in opposite order, and they are different connector families (PH at 2.0 mm, SH at 1.0 mm). Wire it pin 1 to pin 4, 2 to 3, 3 to 2 and 4 to 1, so that SCL, SDA, +3.3 V and GND each meet their match. A cable wired straight through would put SCL on ground. CN2 to the light sensor is a standard Qwiic / STEMMA QT cable, wired straight through.

## The LED array

The photometer's three LEDs (540, 615 and 880 nm; the green LED in the current BOM is 530 nm and is to be replaced) and an AW9523B constant-current driver, which sets each LED's brightness in 256 steps. It connects to the main board over I²C and passes the bus on to the light sensor. See [Optics](Optics).

## The RGB board

A ring of addressable RGB LEDs at the base of the tower, with a level shifter so the 3.3 V processor can drive the 5 V LEDs reliably. The crescent logo has its own RGB backlight, driven directly by the main board. See [Lighting](Lighting).

## Water protection

Wavie sits beside a tank of salt water, so the electronics are built to survive the odd spill or leak.

- **Potted boards.** The main board and the RGB board are designed to be potted: coated in a waterproof material that keeps water off the components. No board has been potted yet; the material, and which areas are left uncovered (the probe inputs, the antenna, USB-C and the motor-driver heatsinks), will be settled on the next build.
- **Raised main board.** The main board sits above the RGB board in the base, so water pooling under the unit does not reach it.
- **Splash-resistant sleeve.** The sleeve keeps splashes off the inside.
- **Current limiting.** The 5 V converter and both motor drivers limit their own current and shut down on a short. There is no fuse on the 24 V input yet; adding one is planned for the next board revision.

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
