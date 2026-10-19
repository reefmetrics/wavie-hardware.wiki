# Wavie Dose

> **In development.** Wavie Dose is not for sale and has no release date or price. Its design is not settled, so this page will grow as it is.

Wavie Dose is a dosing pump for reef supplements. It is planned to connect to Wavie over the [CAN bus](Expansion), so that what it doses can follow Wavie's test results rather than a fixed guess.

## The idea

- **Peristaltic heads**, like the pump inside Wavie: liquid only touches the tubing. See [Fluid path](Fluid-path#the-pump).
- **More than one head per unit**, so several supplements can be dosed from one device.
- **Dosing on a schedule**, adjusted from Wavie's readings of alkalinity, calcium and magnesium.
- **Powered and controlled over the CAN cable**, which carries 24 V as well as data.

Like Wavie Power, it is planned around an STM32 microcontroller on the CAN bus.

See also [Wavie Power](Wavie-Power) and [Expansion](Expansion).
