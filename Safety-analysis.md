# Safety analysis

Wavie pumps chemicals next to a living tank, so the question that matters most is what happens when something fails. This page goes through each failure, how Wavie is meant to notice it, what stops it doing harm, and what risk is left.

**Status.** The firmware is still being written. Protections marked *Designed* are rules the firmware is being written to (see [Fluid path](Fluid-path#safety-rules-in-the-firmware)). Those marked *Planned* came out of this analysis and are being added to the design. None has been tested on a finished unit yet; the [test plan](Test-plan) covers how they will be.

## What is protected by the hardware itself

Two protections do not depend on software at all:

- **The pinch valve opens one tube at a time.** A reagent bottle and the tank line are never connected to each other, so reagent cannot siphon or flow from a bottle into the tank, even with the power off.
- **The cell holds 3.5 mL.** That is the most liquid that can be in the shared path at any moment, which caps the worst case of any pumping mistake.

## Failure table

| # | Failure | What would happen | How Wavie notices | What stops harm | Status | Risk left |
|---|---|---|---|---|---|---|
| 1 | Valve loses steps and sits on the wrong port | Liquid goes to or comes from the wrong tube | The step count and the home switch disagree at the next homing | The valve homes before every test. It also returns to home and checks the switch before any move that empties the cell, and motion stops with a fault if the switch disagrees | Homing before tests: *Designed*. Check before emptying: *Planned* | Low. See worst case A |
| 2 | Valve motor stalls (jammed or blocked tube) | The valve does not reach its port | The TMC2209 stall detection on the DIAG line (already routed to the processor), plus the homing time limit | Motion stops and Wavie reports a fault | Homing limit: *Designed*. Stall detection: *Planned* | Low |
| 3 | Pump runs longer than commanded (firmware bug, stuck step signal) | Too much liquid is moved | The cell volume the firmware tracks would exceed 3.5 mL | Every pump move is checked against the cell limit before it starts; the drivers can be disabled through a shared enable line | *Designed* | Low. The cell, not the tank, overflows first |
| 4 | Power is lost or Wavie restarts mid-test | Liquid is left in the cell; the valve position is unknown | Every start-up | At start-up the cell is emptied to waste and the valve homed before any other command is accepted | *Designed* | Low |
| 5 | Waste bottle overflows | Used reagent spills into the tray | Waste level is estimated from what has been pumped; there is no level sensor | A test does not start when the waste is estimated full | *Designed* | Medium: depends on the owner emptying the bottle and resetting the count. A level sensor is a candidate for a later revision |
| 6 | Reagent bottle runs dry | Air instead of reagent; a wrong result | Level estimated from what has been pumped | The test does not start when the reagent is estimated empty; results outside plausible limits are withheld | *Designed* | Low |
| 7 | Tube splits, or a fitting leaks | Liquid inside the tower | Not detected directly | The boards are designed to be potted and the main board sits above the base. The tray catches leaks | *Designed* | Medium. A leak sensor in the base is a candidate for a later revision |
| 8 | An LED or the light sensor fails or drifts | A wrong result | The dark and reference readings at the start of every test fall outside the unit's stored calibration | The test stops and reports a fault instead of a value | *Designed* | Low |
| 9 | A probe is unplugged, broken or saturated | A wrong reading | Out-of-range or end-of-range readings; failed calibration checks | Shown as "no reading", never as a value | *Designed* | Low |
| 10 | A motor driver overheats | The driver shuts down mid-move | The drivers' temperature warnings over UART | Motion pauses and Wavie reports it | *Designed* | Low |
| 11 | A wrong result leads to overdosing (with Wavie Dose, in future) | Too much supplement in the tank | Not by the faulty reading alone | Dose changes are capped per day and per change; a large change needs two tests that agree; the owner sets the limits | *Planned*, for [Wavie Dose](Wavie-Dose) | Low with limits in place. Wavie Dose is not built yet |

## Worst cases, in numbers

**A. Reacted sample pumped back into the tank.** This would take a valve on the sample port (failure 1) at the moment the pump empties the cell. The most that can go back is the cell's 3.5 mL, of which reagent is only part (at most 1.5 mL with the example volumes on [Design calculations](Design-calculations#titration-what-one-step-means-in-reef-units)). In a 100 L tank, 1.5 mL of reagent is 15 parts per million by volume, and is diluted further in the sump. With the planned check before each emptying, this needs two failures at once: the valve slipping, and the home switch failing to show it.

**B. Reagent pumped straight into the tank.** This is not possible through the valve, because a reagent port and the sample port are never open together (failure 1 can only connect one port to the shared path). Reagent can only reach the tank as part of a full cell being emptied the wrong way, which is case A.

**C. Tank water drained.** The sample line only ever takes small, metered draws, at most 3.5 mL per fill. It cannot siphon, because the pinch valve holds it shut whenever the sample port is not selected, including when the power is off.

## What would make this stronger later

- A level sensor in the waste bottle (failure 5).
- A leak sensor in the base (failure 7).
- An input fuse and transient protection on the 24 V input, planned for the next board revision (see [Electronics](Electronics#water-protection)).

See also: [Fluid path](Fluid-path), [Design calculations](Design-calculations), [Test plan](Test-plan).
