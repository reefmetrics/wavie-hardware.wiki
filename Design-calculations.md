# Design calculations

The numbers behind the design, worked out from datasheets, the board files and the CAD. **None of this is measured on a finished unit.** Where a figure depends on chemistry that is still in development, it is marked as an example. The measured versions will replace these as the [test plan](Test-plan) is carried out.

## Pump: what one step is worth

The pump was calibrated by weight on a prototype at about **2,325 steps per mL** (see [Fluid path](Fluid-path#the-pump)). The motor makes 200 full steps per revolution.

| | Value |
|---|---|
| One step | 1 ÷ 2,325 ≈ **0.43 µL** |
| One revolution | 200 ÷ 2,325 ≈ **86 µL** |
| Revolutions per mL | ≈ 11.6 |
| Default speed | 18.6 s per mL ≈ 125 steps/s ≈ 37 rpm |

**Resolution is not accuracy.** A peristaltic pump delivers in pulses as each roller leaves the tube, so the volume per step is not even across one revolution. Short doses are therefore less repeatable than whole revolutions. The accuracy that matters is the calibration (steps per mL in each direction), and that is what the pump repeatability test in the [test plan](Test-plan) measures.

## Titration: what one step means in reef units

Alkalinity, calcium and magnesium are titrations: the pump adds titrant until the colour changes, and the result comes from how much was added. The titrant strengths below are **examples** to show the scale; the real formulations are still in development.

The cell holds 3.5 mL, so a 2.0 mL sample leaves room for up to 1.5 mL of titrant.

| Test | Example titrant | Titrant for a typical reef value | One pump step equals | Upper limit with 1.5 mL |
|---|---|---|---|---|
| Alkalinity | 0.01 N acid | 8 dKH → 0.57 mL (≈ 1,330 steps) | ≈ 0.006 dKH | ≈ 21 dKH |
| Calcium | 0.02 M EDTA | 420 ppm → 1.05 mL (≈ 2,440 steps) | ≈ 0.17 ppm | ≈ 600 ppm |
| Magnesium | 0.1 M EDTA, total hardness minus calcium | 1,350 ppm Mg + 420 ppm Ca → 1.32 mL | ≈ 0.5 ppm Mg | about 1,600 ppm Mg |

Working for alkalinity: 8 dKH × 0.357 = 2.86 meq/L. In 2.0 mL that is 5.7 µeq, which takes 5.7 µeq ÷ 0.01 N = 0.57 mL of titrant.

What this shows: the step size is 10 to 100 times finer than a reef keeper needs. The error budget is dominated by other things:

- **Sample volume.** The sample is also measured by the pump. A 1 % error in the sample volume gives a 1 % error in the result (0.08 dKH at 8 dKH), which is more than ten pump steps. Pump calibration matters more than pump resolution.
- **Titrant strength.** The result scales with it directly, so it has to be made and checked to better than 1 %.
- **Endpoint detection.** How sharply the photometer sees the colour change.
- **Dilution.** The titrant dilutes the indicator, so the absorbance has to be corrected for the known volume added.

## Photometer

### Light path

The printed cell in the V0.2 design release (`wavie-cuvette.stl`) has a **10.5 mm square inside**, with 0.7 mm walls and a 0.5 mm floor. 3.5 mL fills it to about 32 mm. The light path through the sample is therefore about **1.05 cm**.

### LEDs

| LED | Part | Wavelength (datasheet) | Used for |
|---|---|---|---|
| Green | OSRAM LT Q99G.01, wavelength group 5 (next LED array; V0.2 carries the LT Q39G) | 535–540 nm dominant, about 525–530 nm peak, 34 nm bandwidth. The nitrate dye absorbs most strongly near 540 nm; this part keeps about 93 % of the sensitivity of an ideal 540 nm LED, and calibration accounts for the rest | Visible colour changes, nitrate |
| Orange-red | ROHM SML-D14U2WT86A | 615 nm | Visible colour changes |
| Near infrared | SunLED XZTHI53W | 880 nm peak | Colours that absorb beyond the visible |

The OSRAM part is marked "not for new design" by its maker, so it will be replaced with a current part of the same colour in a later revision of the LED array.

### Green LED replacement: fit and drive check

The LT Q99G.01 was checked against the V0.2 LED array design and the manufacturer datasheets: OSRAM LT Q99G.01 version 1.4 (4 December 2026), OSRAM LT Q39G version 1.10, and Awinic AW9523B version 1.1.1. This is a paper check; nothing has been built.

| Check | LT Q39G (V0.2) | LT Q99G.01 | V0.2 LED array | Result |
|---|---|---|---|---|
| Recommended solder pads | 0.8 × 0.8 mm, 0.7 mm gap | 0.8 × 0.8 mm, 0.7 mm gap | 0.80 × 0.80 mm pads, 0.70 mm gap (footprint LED0603) | Same land pattern |
| Package | 0603 | 1.6 × 0.8 × 0.65 mm | 0603 | Same size |
| Polarity | As fitted on V0.2 | Cathode marked on the package | Pad 1 is the cathode, to the driver | Fits the same way round |
| Forward voltage | 2.60–3.10 V at 5 mA | 2.60–3.10 V at 5 mA; about 3.2 V typical at 20 mA | | Same at 5 mA |
| Maximum forward current | 15 mA | 20 mA | | See below |

**Fit.** The LT Q99G.01 is a drop-in part for the V0.2 LED array: same pads, same size, same polarity. No board change is needed to fit it.

**Supply headroom.** The green LED runs from the LED array's 5 V rail through a 22 Ω resistor (R2) into one AW9523B constant-current output. The AW9523B needs about 80 mV across its output at 20 mA. At 20 mA, with the forward voltage taken 0.2 V above typical:

5.0 V − (0.020 A × 22 Ω) − 3.4 V = 1.16 V across the driver

That is more than ten times what the driver needs, so the current stays regulated at any setting the LED allows.

**Drive current limit.** The AW9523B's full-scale current is 37 mA by default. That is above the maximum of either green LED: 15 mA for the LT Q39G and 20 mA for the LT Q99G.01. The resistor does not limit it, because the headroom above is large enough for 37 mA to flow. The firmware must therefore:

- set the driver's current range to half scale (GCR register 0x11, ISEL = 10, 0–18.5 mA) before it switches any output to LED mode;
- on V0.2, with the LT Q39G fitted, keep the green setting at 206 of 255 or below (about 15 mA).

The AW9523B starts in GPIO mode, so nothing is overdriven at power-up; the risk only arises once the firmware enables LED mode.

**Wavelength at the drive current.** OSRAM bins the dominant wavelength at 5 mA. The LT Q99G.01 shifts by about +3 nm at 10 mA and +5 nm at 20 mA. Per-unit calibration is done at the drive current actually used, so the shift is absorbed.

**For the next LED array revision:**

- Change the part to LT Q99G.01-R2T1-25-1 (LCSC C26633040), ordered in wavelength group 5 if a group 5-only supply can be found.
- Change the silkscreen "540" beside the LED to "GRN". The fabricated V0.2 boards keep "540", which refers to the nitrate dye, not to the LED.
- Change the schematic name "540 nm" to "Green".

### Sensor resolution

Absorbance is A = −log₁₀(I / I₀). A change of one count in I changes A by 0.434 ÷ I.

| Light reaching the sensor | One count changes A by |
|---|---|
| Clear sample, I ≈ 30,000 counts | ≈ 0.000014 |
| A = 1, I ≈ 3,000 counts | ≈ 0.00014 |

So the 16-bit sensor's counting is not what limits a reading. Noise and drift are.

### LED drift: the biggest term

LED output falls as the LED warms. Typical figures from LED datasheets are about −0.2 to −0.3 % per °C for green InGaN parts and up to about −1 % per °C for orange-red AlInGaP parts.

A 1 % change in LED output between the reference (I₀) and the reading (I) is an absorbance error of 0.434 × 0.01 ≈ **0.004**. That is why each reading and its reference get the same warm-up and on-time (see [Optics](Optics#how-a-reading-is-taken)). The test plan measures how much drift is left after that.

### Example: how big a phosphate signal is

This uses a typical published method, not Wavie's own chemistry. Molybdenum blue has a molar absorptivity of about 2 × 10⁴ L mol⁻¹ cm⁻¹ near 880 nm. Phosphate at 0.03 ppm is 3.2 × 10⁻⁷ mol/L, so over 1.05 cm:

A ≈ 2 × 10⁴ × 3.2 × 10⁻⁷ × 1.05 ≈ **0.007**

A low-phosphate reef tank therefore produces an absorbance only about twice the size of a 1 % LED drift. Holding the LED steady matters more than anything else in the photometer.

### Bandwidth

LEDs are not single wavelengths: each emits over a band roughly 20 to 50 nm wide. Over that band, absorbance stops being exactly proportional to concentration at high values. This is why each test uses its own calibration curve rather than a single factor.

## Probe front ends

Read from the main board V0.2 schematic.

| Channel | Amplifier | Gain | Input range | One ADC count |
|---|---|---|---|---|
| pH | LMP7721, non-inverting, 1 MΩ / (100 kΩ + 51 kΩ) | 1 + 1,000/151 ≈ **7.6** | ≈ ±330 mV around the 2.5 V bias, about **pH 1.5 to 12.5** at 25 °C | ≈ 20 µV ≈ 0.0003 pH |
| ORP | LMP7721, non-inverting, 200 kΩ / (100 kΩ + 51 kΩ) | 1 + 200/151 ≈ **2.3** | ≈ **±1,080 mV** | ≈ 66 µV |

The input range is the 2.5 V of headroom either side of the bias divided by the gain. One ADC count is the ADS1119's 16-bit step over its reference, divided by the gain.

A reef tank sits around pH 7.8 to 8.5 and ORP 200 to 450 mV, well inside both ranges. A reading that reaches the end of the range means the amplifier has saturated, so it is treated as a fault and not as a value (see [Specifications](Specifications)).

A pH electrode gives about 59 mV per pH unit at 25 °C, so 0.0003 pH per count is far finer than the electrode itself can hold. Calibration and electrode drift, not the converter, set pH accuracy.

## Power budget

The motor figures come from the motors' rated current and coil resistance. The 5 V figures come from datasheets. Nothing here is measured.

### 24 V loads

| Load | Basis | Estimate |
|---|---|---|
| Valve motor, moving | 17HS13-0404S1: 0.4 A, 30 Ω, two coils | ≈ 9.6 W |
| Valve motor, holding | Current turned down between moves; at a quarter of rated current | ≈ 0.6 W |
| Pump motor, moving | 11HS20-0674S: 0.67 A, 9.25 Ω, two coils | ≈ 8.3 W |

The valve and the pump do not move at the same time: the valve sets a port, then the pump runs.

### 5 V and 3.3 V loads

These run from the TPS54360 buck converter, which is rated for 3.5 A.

| Load | Basis | Estimate |
|---|---|---|
| ESP32-S3 with Wi-Fi, through the AMS1117 | About 0.1 A on average, 0.35 A peaks | 0.5 W average, 1.75 W peak |
| Three ADM3260 isolators | 6.8 mA each with no load, 104 mA at most each at full isolated load; the probe circuits draw only a few mA | ≈ 0.2 W in all, 1.6 W at most |
| Salinity circuit (CD4060, LM2660, TL074) | A few tens of mA | ≈ 0.1 W |
| Photometer LED and light sensor | One LED on at a time, 15 mA at most (the limit of the V0.2 green LED) | ≈ 0.1 W |
| RGB ring | 33 LEDs × 3 channels × about 12–16 mA at full white | up to 6–8 W; firmware will cap brightness |
| Stirrer motor | Small fan motor, part not final | ≈ 0.5 W while stirring |

### Totals

| State | Estimate |
|---|---|
| Idle: probes reading, Wi-Fi on, ring dim, valve holding | about **2–3 W** |
| Running a test, one motor moving | about **12–14 W** |
| Worst case: a motor moving, ring at full white, all isolators at full load | about **23 W** |

The worst case is well under the 60 W (24 V, 2.5 A) rating of the power jack. On the 5 V rail, the worst case is about 2.4 A against the converter's 3.5 A rating.

**Energy.** At about 2.5 W idle, plus a few minutes of tests a day at about 13 W, Wavie would use roughly **22–25 kWh a year**. The [test plan](Test-plan) includes measuring this.

---

These figures will be replaced with measured ones as the hardware is built. See [Safety analysis](Safety-analysis) for what happens when parts fail, and [Test plan](Test-plan) for how each number will be checked.
