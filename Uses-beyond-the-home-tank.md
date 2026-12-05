# Uses beyond the home tank

Wavie is being developed for reef aquariums, but the same job, testing reef water often and keeping a record, is needed in places that work to protect and restore coral reefs. This page sets out where Wavie could help and what would need to happen first.

<img src="images/diagram-use-cases.jpg" alt="Where Wavie could help coral reefs: A, coral nurseries for restoration; B, coral aquaculture; C, research; D, teaching" width="900">

> **Status: intended uses only.** Wavie has not been tested in any nursery, farm or laboratory, and its accuracy has not yet been measured (see the [Test plan](Test-plan)). None of the uses below is supported yet.

## Why it matters

Coral reefs are under heavy pressure from ocean heat. Between January 2023 and September 2025, bleaching-level heat stress reached about 84 % of the world's reef area, according to [NOAA Coral Reef Watch](https://coralreefwatch.noaa.gov/satellite/research/coral_bleaching_report.php). Much of the work to protect reefs happens in tanks: growing corals for restoration, holding rescued colonies, farming corals so they are not taken from the wild, and studying how corals respond to a changing ocean. Every one of those tanks needs its water tested.

## Where Wavie could help

| Use | What the water needs | Wavie's intended part |
|---|---|---|
| **Coral nurseries for restoration** | Land-based nurseries grow coral fragments to plant back on damaged reefs, and hold rescued corals during heatwaves and disease outbreaks. Fragments grow best when alkalinity, calcium and magnesium stay steady, and nitrate and phosphate affect their health. | Testing each system on a schedule and flagging drift, so staff spend less time on manual tests. |
| **Coral aquaculture** | Farms run many tanks to the same chemistry targets, which means a daily round of manual tests. Farmed corals supply reef keepers without taking colonies from wild reefs. | One unit per system, with results sent to a phone. |
| **Research** | Studies of heat, ocean acidification and nutrients need frequent, consistent records of seawater chemistry over weeks or months. | A time-stamped record of every test, from an instrument whose design is published, so a lab can see how each number was measured and adapt the hardware. |
| **Teaching** | Students learn more from an instrument they can open than from a sealed box. | One fully documented design covering fluidics, optics, electronics and chemistry, with its [design calculations](Design-calculations) and [safety analysis](Safety-analysis). |

## What would need to happen first

1. **Measured accuracy.** The [Test plan](Test-plan) must be completed, and each test compared against reference methods on seawater standards. Research use in particular depends on known, documented uncertainty.
2. **Fit to the setting.** Nurseries and farms run larger systems than a home aquarium. Reagent volume per refill, waste handling and the number of systems per unit would need to be checked for each case.
3. **Waste handling.** The nitrate test uses hydrazine, and its waste must be treated before disposal (see the [chemistry methods](https://github.com/reefmetrics/wavie-hardware/tree/main/chemistry#waste)). Facilities would need to follow their own chemical-waste rules.

## Licence

The hardware design files are published under CC BY-NC-SA 4.0 (see [Licence](Licence)). Universities, schools and non-profit programmes may build and adapt Wavie for non-commercial use. Commercial use, including commercial coral farms building their own units, needs separate permission from ReefMetrics.

## Get in touch

If you run a coral nursery, restoration programme, coral farm or research tank and Wavie could help, ReefMetrics would like to hear what you would need. Ask on the [ReefMetrics Discord](https://discord.gg/4rHbTdAK5G) or comment on the [OSHWLab project page](https://oshwlab.com/fatguy1216/wavie-v0-2).
