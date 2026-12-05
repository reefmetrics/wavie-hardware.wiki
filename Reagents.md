# Reagents

Six reagents cover five tests: alkalinity, calcium, magnesium, nitrate and phosphate. Each reagent reacts with a tank sample to produce a colour that Wavie's [photometer](Optics) can measure.

## Where the chemistry stands

**The reagent chemistry is designed on paper and has not yet been bench-tested.** It is the largest piece of work still ahead. It is designed for Wavie's own photometer and its three LEDs (green, 615 nm and 880 nm).

The methods are published in the repository: the reaction for each test, the reagent lines, the volumes, the wavelengths and the expected accuracy, in [chemistry/README.md](https://github.com/reefmetrics/wavie-hardware/blob/main/chemistry/README.md). More tests, such as strontium, potassium or silicate, may be added later; [Possible future tests](Possible-future-tests) shows which ones the current hardware could support. A [design review](https://github.com/reefmetrics/wavie-hardware/blob/main/chemistry/REVIEW.md) lists what must be resolved or measured before the first batch is made.

## Bottles

The Beta Kit ships with six reagent bottles. They are 5 oz (150 mL) natural HDPE wide-mouth oblong bottles with 38/400 caps, and they stand in a tray either side of Wavie. Each bottle feeds one port of the [rotary valve](Fluid-path). Test waste goes to its own separate bottle, never back to the tank.

A refill is designed to last 82 full sets of tests, and bottles are replaced after 82 sets or 28 days, whichever comes first. To use each refill within that 28-day life, Wavie runs at least three full sets of tests a day (one every 8 hours) while reagents are installed. These are design figures; they will be confirmed by the [test plan](Test-plan).

Wavie has no level sensors in the bottles. It keeps a running estimate of each bottle and the waste bottle from what it has pumped, and you can correct the estimate whenever you refill or empty one.

## The reagent subscription

Reagents for Wavie are made by ReefMetrics and will be offered as a subscription. Its price and terms will be published before it goes on sale. Reagent sales are what keep Wavie, the app and its updates running.

## Launch offer: a free year for the first 50

The first 50 Beta Kit pre-orders receive **12 months of the standard reagent subscription free**.

- **It applies only if Beta Kits ship and the reagent subscription goes on sale.** If the project is cancelled, or Beta Kits do not ship, the offer does not apply.
- Pre-orders are counted in the order their payment completed. An order that is refunded, reversed or charged back drops out, and the next order takes its place.
- The free 12 months start when your Beta Kit ships or when the subscription goes on sale, whichever is later.
- It belongs to the Beta Kit it was ordered with and has no cash value.

The [Pre-order Terms](https://www.reef-metrics.com/terms) are the full statement of the offer.

## Will the formulations be published?

Yes. The methods are published now; the exact formulations will be published once the chemistry has been tested. No make-your-own guide is planned, since several of the chemicals are hard to source. ReefMetrics will sell ready-made reagents as a subscription, which is what funds the project, but Wavie is not meant to be locked to it. No date is set.
