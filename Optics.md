# Optics

The photometer is the part of Wavie that turns a colour into a number.

<img src="images/render-optics.jpg" alt="Render of the photometer, exploded: the cuvette cap at the top, the cuvette, the LED array on the left and the light sensor on the right with the beam between them, the stirrer fan below, and the black cuvette holder at the bottom" width="480">

## Layout

A clear cell, the cuvette, sits between two small boards. On one side is the LED array with three LEDs; on the other, facing it, is the light sensor. The cuvette sits in a black printed holder, with a cap on top and the stirrer below.

| Part | Detail |
|---|---|
| LEDs | Green, 615 nm (orange-red) and 880 nm (near infrared). The green LED is chosen for the nitrate dye, which absorbs most strongly near 540 nm. From the next LED array it is the OSRAM LT Q99G.01 in wavelength group 5: 535–540 nm dominant, with its peak at about 525–530 nm. The V0.2 LED array carries the OSRAM LT Q39G, which is no longer recommended for new designs. The replacement fits the V0.2 board without changes ([fit and drive check](Design-calculations#green-led-replacement-fit-and-drive-check)) |
| LED driver | AW9523B constant-current driver, with 8-bit brightness control for each LED |
| Light sensor | TSL2591, with two channels: visible plus infrared, and infrared only |
| Cell | Up to 3.5 mL |
| Mixing | A small fan motor under the cell drives the stirrer |

![Diagram: one LED shines through the cell onto the light sensor; three readings give the absorbance](images/diagram-photometer.svg)

## How a reading is taken

Only one LED is ever on at a time, so each reading belongs to one wavelength.

1. **Dark reading.** With every LED off, the sensor records the light that reaches it anyway. This is subtracted from everything that follows.
2. **Reference, I₀.** With plain sample in the cell, the chosen LED is switched on and the sensor records how much light gets through.
3. **Reading, I.** After the reagent has reacted, the same LED is switched on again and the sensor records the light again.

Absorbance is then

```
A = −log₁₀( (I − I_dark) / (I₀ − I_dark) )
```

A darker colour lets less light through, so I falls and A rises. Each test turns A into a concentration with its own calibration.

Because the reference and the reading are taken through the same cell, with the same LED, minutes apart, most sources of drift cancel out. To keep it that way, a reading and its reference get the same LED warm-up and on-time.

## The light sensor

The TSL2591 has two channels. The green and 615 nm readings use the visible-plus-infrared channel; the 880 nm reading uses the infrared-only channel.

Its sensitivity (gain) and exposure time are adjustable: gain in four steps (1×, 25×, 428× and 9876×), exposure from 100 to 600 ms. For a test, both are fixed before the reference is taken and kept the same for the reading. Changing gain between the two would add the sensor's own gain error straight into the result.

## The LEDs and their driver

The LED driver controls current rather than voltage, which keeps each LED's brightness steadier as it warms. Each LED's brightness is set in firmware, not by choosing a resistor, so it can be trimmed for each unit at calibration and stored with that unit's reference readings.

The driver is wired so the LEDs stay off when the power comes on, until the firmware sets them.

## How good a reading can be

The light path through the printed cell is about 10.5 mm. The sensor's counting is fine enough that it does not limit a reading; LED drift between the reference and the reading is the biggest error, at about 0.004 absorbance per 1 % change in LED output. The working is on [Design calculations](Design-calculations#photometer).

## Why three wavelengths

Different tests produce different colours, and each colour absorbs most strongly at a particular wavelength. Green and orange cover colour changes in the visible range. The near-infrared LED covers methods whose colour absorbs beyond what the eye can see.

## Calibration

Each unit's dark readings and reference levels for every wavelength are measured at calibration and stored on the unit, together with the LED brightness settings. The dark reading is also measured again at the start of each test.
