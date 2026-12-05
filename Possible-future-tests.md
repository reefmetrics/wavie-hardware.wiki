# Possible future tests

Wavie's five reagent tests and four probes are the tests it is being developed for. More tests may be added and supported later. This page records which ones the current hardware could support.

> **Status: not planned.** None of these tests is planned or funded, and there is no timeline. Wavie's first five reagent tests have not yet been bench-tested.

More tests may be added later, for example for strontium, potassium, silicate and other major and trace elements. None of them is planned or funded yet. This section records which ones the current hardware could support, so that the hardware does not rule them out by accident.

Three things limit what can be added:

- **Wavelengths.** The photometer has three LEDs: green, 615 nm and 880 nm. The LED driver on the LED array has 16 outputs and uses 3, so a later LED array could add wavelengths without a main board change.
- **Valve ports.** All eight ports are in use (six reagents, sample, waste), so any test that needs its own reagent needs more ports. That would mean either an expansion module on the CAN connector or a valve with more ports. Neither is designed.
- **Concentration.** A 10.5 mm photometer can read parts per million. It cannot read the microgram-per-litre levels of most trace elements.

| Test | Typical method | What it needs | In scope for the current hardware? |
|---|---|---|---|
| **Nitrite** | Griess colour, the nitrate test without the reduction step | The existing nitrate colour reagent, read at the green LED | **Yes.** Firmware only. Measuring nitrite would also let nitrate be reported without the small bias that native nitrite adds |
| **Silicate** | Molybdenum blue, with oxalic acid to suppress phosphate | 880 nm; one or two new reagents | **Optics and cell: yes. Ports: no.** Needs added ports |
| **Potassium** | Turbidity with tetraphenylborate | 880 nm; one new reagent | **Optics and cell: yes. Ports: no.** Needs added ports. Turbidity methods are less precise than the colour and titration methods |
| **Ammonia** | Indophenol blue (salicylate method) | Best read at about 650–700 nm; 615 nm reads it on its shoulder; two new reagents, which are hard to keep stable | **Marginal.** Needs added ports and bench work |
| **Boron** | Azomethine-H colour | About 415 nm; one or two new reagents | **No.** Needs a new LED wavelength and added ports |
| **Iodine** | Catalytic colour methods | About 590 nm or 420 nm, depending on the method | **No.** Catalytic methods can reach reef levels (about 0.06 ppm), but their rate changes strongly with temperature, and Wavie's cell has no temperature control |
| **Strontium** | No selective colour test at reef precision. Strontium is titrated together with calcium, but at about 8 ppm against about 420 ppm calcium it is under 1 % of the titrated amount, smaller than the calcium uncertainty | Laboratory methods (ICP-OES) | **No.** Not measurable on Wavie's principle at a useful precision |
| **Trace metals** (iron, manganese, zinc, molybdenum, barium, lithium and others) | ICP-OES or ICP-MS in a laboratory | Microgram-per-litre detection | **No.** Far below what the photometer can detect |

Elements that Wavie cannot measure, such as strontium and the trace metals, could still be supported in software: for example, by importing results from a laboratory ICP test into the app alongside Wavie's own readings. That is also undecided.

See also: [Reagents](Reagents), [Optics](Optics), [Fluid path](Fluid-path), [Expansion](Expansion), and the [chemistry methods](https://github.com/reefmetrics/wavie-hardware/tree/main/chemistry).
