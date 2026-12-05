# Possible future tests

Wavie's five reagent tests and four probes are the tests it is being developed for. More tests may be added and supported later, on a second Wavie or in place of the current reagent set. This page records which ones Wavie's hardware could support.

> **Status: not planned.** None of these tests is planned or funded, and there is no timeline. Wavie's first five reagent tests have not yet been bench-tested.

More tests may be added later, for example for strontium, potassium, silicate and other major and trace elements. None of them is planned or funded yet. This section records which ones Wavie's hardware could support, so that the hardware does not rule them out by accident.

## How tests would be added

A Wavie has six reagent lines, all used by the current five tests. Other tests would be added in one of two ways:

- **A second Wavie on the CAN bus**, running a different reagent set. It draws its own sample and has its own waste bottle, so the first unit keeps its current tests.
- **Swapping a unit's reagent set** for another one, in place of the current macro-element tests.

Tests come in **fixed reagent sets** defined by ReefMetrics, never assigned line by line. Each set has its own test routines, calibration and quality checks, so its accuracy can be stated and tested as a whole. The current five tests are the core set. Within any set:

- the six lines are shared out between the set's tests (some tests need two lines);
- magnesium depends on calcium from the same set, so the two stay together;
- every test follows the same flush, carry-over and cell-volume rules as the core set.

## What limits the choice of tests

- **Wavelengths.** The standard LED array has green, 615 nm and 880 nm LEDs. The LED driver has 16 outputs and uses 3, so a **variant of the LED array** with extra LEDs could be fitted for a set that needs other wavelengths, with no change to the main board. The light sensor's sensitivity at any new wavelength must be checked.
- **Concentration.** A 10.5 mm photometer reads parts per million. It cannot read the microgram-per-litre levels of most trace elements.
- **Temperature.** The cell has no temperature control, so methods whose rate changes strongly with temperature are not suitable.

## Scope

| Test | Typical method | Wavelength and reagents | Scope |
|---|---|---|---|
| **Nitrite** | Griess colour: the nitrate test without the reduction step | Green; uses the core set's nitrate colour reagent | **In scope now.** Firmware only, on the core set. It would also let nitrate be reported without the small bias that native nitrite adds |
| **Silicate** | Molybdenum blue, with oxalic acid to suppress phosphate | 880 nm; about two lines | **In scope** as part of another reagent set |
| **Potassium** | Turbidity with tetraphenylborate | 880 nm; about one line | **In scope** as part of another reagent set. Turbidity methods are less precise than the colour and titration methods |
| **Ammonia** | Indophenol blue (salicylate method) | Best near 650–700 nm; 615 nm reads it on its shoulder; about two lines, which are hard to keep stable | **Possible.** Better with an LED variant near 660 nm. Reagent stability needs bench work |
| **Boron** | Azomethine-H colour | About 415 nm; about two lines | **Possible with an LED variant** |
| **Iodine** | Catalytic colour methods | About 590 nm or 420 nm, depending on the method | **Not in scope.** These methods can reach reef levels (about 0.06 ppm), but their rate changes strongly with temperature |
| **Strontium** | No selective colour test at reef precision. Strontium is titrated together with calcium, but at about 8 ppm against about 420 ppm calcium it is under 1 % of the titrated amount, smaller than the calcium uncertainty | Laboratory methods (ICP-OES) | **Not in scope** for Wavie's measuring principle |
| **Trace metals** (iron, manganese, zinc, molybdenum, barium, lithium and others) | ICP-OES or ICP-MS in a laboratory | Microgram-per-litre detection | **Not in scope.** Far below what the photometer can detect |

As an illustration only, an extended set could cover silicate, potassium and nitrite on the standard LED array, with boron or ammonia added on an LED variant. No set has been designed.

Elements that Wavie cannot measure, such as strontium and the trace metals, could still be supported in software: for example, by importing results from a laboratory ICP test into the app alongside Wavie's own readings. That is also undecided.

See also: [Reagents](Reagents), [Optics](Optics), [Fluid path](Fluid-path), [Expansion](Expansion), and the [chemistry methods](https://github.com/reefmetrics/wavie-hardware/tree/main/chemistry).
