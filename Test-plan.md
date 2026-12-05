# Test plan

How each part of Wavie will be checked once the V0.2 boards are assembled, and what counts as a pass. **These are targets, not results.** Nothing on this page has been run on the V0.2 hardware yet. Results will be added here, with dates, as each test is done.

Some of these were partly done on the first main board (V0.1) and the early prototypes (see [Build history](Build-history)): bring-up of the main board, pump calibration by weight, and an optical bench test with cuvettes.

## 1. Board bring-up

| Check | Method | Pass |
|---|---|---|
| Power rails | Measure 24 V, 5 V and 3.3 V, and each isolated 5 V, with no load and with both motors running | Within ±5 % of nominal |
| Idle current | Measure 24 V input current at idle | Recorded; compared with [Design calculations](Design-calculations#power-budget) |
| Processor and USB | Flash over USB-C; serial console answers | Works first time |
| I²C devices | Scan each bus: LED driver, light sensor, three ADS1119s through their isolators | Every device answers at its address |
| Motor drivers | Read each TMC2209 over UART; set current; read the temperature flags | Both answer, and current settings read back |
| Isolation | Measure resistance between each probe ground and main ground | Over 100 MΩ |

## 2. Pump

| Check | Method | Pass |
|---|---|---|
| Calibration | Pump 10 × 1.000 mL into a tared vial on a 0.001 g scale, in each direction | Steps per mL recorded for each direction |
| Repeatability | 10 further doses of 1.000 mL and 10 of 0.100 mL | Coefficient of variation ≤ 1 % at 1 mL, ≤ 3 % at 0.1 mL |
| Drift | Repeat after 1,000 doses | Steps per mL changed by ≤ 2 % |

## 3. Valve

| Check | Method | Pass |
|---|---|---|
| Homing | Home 200 times from random positions | Stops within ±1 step of the switch every time |
| Position | Move port to port 1,000 times at random, then home | Step count and switch agree every time |
| Cross-leak | Fill one port's line with dye, select each other port, pump 5 mL of clear water through each | No dye detected by the photometer (absorbance change under 0.002) |
| Hold-off | Leave each closed port under 30 cm of head for 24 h | No liquid passes |

## 4. Photometer

| Check | Method | Pass |
|---|---|---|
| Dark and noise | 50 readings of each LED through clear water | Absorbance standard deviation ≤ 0.001 |
| Drift | Reference, then reading 5 minutes later, clear water, repeated 20 times | Mean absorbance error ≤ 0.002 |
| Linearity | Dilution series of a stable dye at each wavelength, absorbance 0 to 1.0 | R² ≥ 0.999 below 0.8 |
| Temperature | Repeat the drift check at 20 °C and 28 °C room temperature | Error ≤ 0.004 |

## 5. Tests with reagents

These need the finished chemistry, so the targets will be set with it. The method is fixed already: each test is run 10 times on reference seawater standards at low, typical and high values, and compared with a lab instrument or a certified standard. Accuracy and precision are published per test, as stated on [Specifications](Specifications).

## 6. Probes

| Check | Method | Pass |
|---|---|---|
| pH | Two- and three-point calibration with 4.00, 7.00 and 10.01 buffers, then read a fresh 7.00 | Within ±0.02 pH |
| ORP | Read a 225 mV standard | Within ±10 mV |
| Salinity | Read 35 ppt reference seawater after a one-point calibration | Within ±0.5 ppt |
| Temperature | Against a reference thermometer at about 25 °C | Within ±0.2 °C |
| Noise | Probes in a running tank while the pump and valve move | Readings move by less than 0.01 pH, 2 mV and 0.1 ppt |
| Saturation | Apply a voltage past each input's range | Reported as a fault, never as a value |

## 7. Safety

Each failure in the [safety analysis](Safety-analysis) is caused on purpose, and the response checked.

| Check | Method | Pass |
|---|---|---|
| Power loss | Cut the power at random points in 20 tests | Every restart empties the cell to waste and homes the valve before anything else |
| Valve slip | Move the valve by hand mid-test | Fault reported before any liquid moves to the wrong port |
| Stall | Block the valve | Motion stops within the homing time limit |
| Overfill | Command a dose past 3.5 mL | Refused before the pump moves |
| Empty and full | Set the reagent estimate to empty and the waste estimate to full | The test does not start |

## 8. Soak and endurance

| Check | Method | Pass |
|---|---|---|
| Soak | 72 h of tests every 2 h on a running tank | No leaks, no faults, results stable |
| Energy | Log input power over the 72 h | Recorded and published |

## 9. Materials

Every wetted printed part is checked against Wavie's own reagents before any reagent runs in a unit. See [Fluid path](Fluid-path#manifold-material-and-the-reagents) for the published resin data this test confirms.

| Check | Method | Pass |
|---|---|---|
| Manifold soak | Printed and post-cured Rigid 10K coupons and one complete manifold, immersed in each of the six reagents, tank water and treated waste: 28 days at room temperature, and 14 days at 40 °C | Weight change ≤ 0.5 %; no cracking, softening, swelling or surface loss; port bores within ±0.05 mm; the manifold passes the valve cross-leak and hold-off checks afterwards |
| Cell soak | Cell coupons in the same liquids for 28 days | As above, and light transmission at each LED within 2 % of a new coupon |
| Calcium line, extended | Continue the calcium titrant soak to 6 months, checking monthly | As above at each check |

---

See also: [Design calculations](Design-calculations), [Safety analysis](Safety-analysis).
