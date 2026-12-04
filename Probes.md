# Probes

Wavie reads five probes. Four come with the Beta Kit. The dissolved oxygen probe will be sold separately at launch; its input is already on the board.

<img src="images/render-rear-ports.jpg" alt="The back of Wavie: the 24 V, CAN and temperature connectors, the four BNC probe sockets, and the tubes leaving at the sides" width="640">

| Probe | Included | Connector | How it is read |
|---|---|---|---|
| pH | Yes | BNC | Glass electrode, isolated input |
| ORP | Yes | BNC | Electrode, isolated input |
| Salinity | Yes | BNC | Conductivity probe, driven with alternating current |
| Temperature | Yes | 3.5 mm jack | DS18B20 digital probe |
| Dissolved oxygen | Sold separately | BNC | Galvanic probe, isolated input |

The Beta Kit includes calibration fluids for the four probes, and the app walks you through calibrating each one.

The probe calibration routines are part of the firmware and app, which are still being built. This page describes how they are designed to work.

## Rules every probe follows

- **Temperature is read first.** Salinity and dissolved oxygen both need it for correction, and pH uses it too. If the temperature probe is missing, the readings that depend on it are withheld.
- **No made-up numbers.** A probe that is unplugged or out of range shows as having no reading. Wavie never shows an old or invented value as if it were live.
- **Every reading carries its calibration state:** uncalibrated, factory default, calibrated, or stale. pH counts as stale after 90 days, the others after 180.
- **Bad calibrations are refused.** If a calibration produces values outside sensible limits, it is rejected and the previous calibration is kept, so a channel never ends up worse than it started.
- **Readings are filtered.** Each value is the median of several samples, with outliers thrown out, and taken while the motors are idle where possible.

## Input ranges

The pH input covers about pH 1.5 to 12.5 and the ORP input about ±1,080 mV, set by the amplifier gain on the main board. A reef tank sits well inside both. A reading at the edge of either range means the amplifier is saturated, and is treated as a fault. The working is on [Design calculations](Design-calculations#probe-front-ends).

## Temperature

A DS18B20 digital probe, read to 0.0625 °C. Every reading is checked for transmission errors, and a failed check counts as no reading rather than a wrong one. Each unit can store a small offset to trim it.

## pH

The glass electrode feeds an amplifier that draws only femtoamps, which matters because a pH electrode's internal resistance is tens to hundreds of megohms. The input is isolated from the rest of Wavie.

**Calibration** uses buffer solutions: pH 7.00 always, plus pH 4.00, pH 10.01, or both. Two points is the minimum; three is better. pH 7 sets the offset and the others set the slope. Buffer values shift slightly with temperature, so Wavie uses each buffer's temperature table rather than its nominal value.

**Electrode health.** After calibration Wavie reports the electrode's slope as a percentage of the ideal. Below 85 % it suggests replacing the electrode. A calibration whose slope is outside 50–62 mV per pH unit is rejected, because the electrode is too worn to trust.

## ORP

Same isolated front end as pH. ORP needs no temperature correction. It is calibrated at one point against a standard solution.

## Salinity

Wavie measures conductivity and converts it to salinity. The probe has a cell constant of 10, suited to the range seawater sits in.

A conductivity probe must be driven with alternating current; direct current would damage it. Wavie generates that signal on the main board and checks the oscillator is running before trusting a reading. If it is not, salinity is refused rather than reported.

Conductivity is corrected for temperature, and salinity is calculated with the standard seawater formula (PSS-78).

## Dissolved oxygen

A galvanic probe on its own isolated input. Its signal is converted using a table of oxygen saturation against temperature.

**Salinity correction is required.** Seawater holds about 20 % less oxygen than fresh water at the same temperature, so an uncorrected reading would be too high in every reef tank. Wavie corrects for the measured salinity; if salinity is unavailable, it uses a set value and marks the reading as estimated.

It works out of the box on a default calibration, reported as "factory default" rather than "calibrated". A one-point calibration in water-saturated air improves it.
