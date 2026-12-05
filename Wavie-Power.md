# Wavie Power

> **In development.** Wavie Power is not for sale and has no release date or price. This page describes the current board design, which will change before anything ships.

Wavie Power is a switched power strip for the equipment around a reef tank. It connects to Wavie over the [CAN bus](Expansion), so the outlets can act on what Wavie measures.

<img src="images/render-wavie-power-board.jpg" alt="Render of the Wavie Power board: eight US outlets in two rows, a relay beside each, the mains inlet at the top right, six CAN connectors down the right edge, and the microcontroller and headers along the bottom" width="800">

*The current Wavie Power board design (render).*

## What the board does

| | |
|---|---|
| Outlets | 8 standard US three-prong outlets, each switched on its own |
| Switching | One relay per outlet (Omron G5LE, 5 V coil), driven through a ULN2803A eight-channel driver |
| Mains in | IEC C14 inlet, for a detachable power cord |
| Processor | STM32G0 microcontroller |
| Network | CAN bus, through an SN65HVD230 transceiver |
| CAN ports | 6, each with its own resettable fuse on the 24 V line |
| Low-voltage power | 24 V regulated on the board to 5 V and 3.3 V, the same arrangement as Wavie's main board |
| Indicators | Status LEDs, and a header for an addressable RGB light strip |
| Service | Reset button and a programming header |

### Outlets and relays

Each outlet has its own relay, so any combination can be on or off. Each relay switches the power to its outlet; the microcontroller drives their coils through the ULN2803A, which also protects it from the coils' switching spikes.

### A hub for other devices

The six CAN connectors let Wavie Power act as a hub: Wavie and other ReefMetrics devices can plug into it rather than being chained one behind another. Each connector's 24 V line has its own resettable fuse, so a fault on one cable cannot take down the others.

## What it is for

The plan is for Wavie Power to switch equipment on a schedule and in response to readings, for example:

- on a timer, such as lights or a refugium;
- on temperature, such as a heater or a fan;
- on pH;
- for top-off (ATO);
- a feed mode that pauses pumps for a set time.

These features are planned and have not been built.

## Design files

The schematic and the board layout are in the EasyEDA project on [OSHWLab](https://oshwlab.com/fatguy1216/wavie-v0-2), as the fourth board ("Wavie Power") alongside Wavie's three boards. The layout is **unfinished**: the parts are placed, but most connections are not yet routed. It is shared so the design can be followed as it develops, not built from.

See also [Wavie Dose](Wavie-Dose) and [Expansion](Expansion).
