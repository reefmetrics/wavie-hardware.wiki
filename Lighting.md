# Lighting

Wavie has two lit areas, controlled separately.

<img src="images/render-ring.jpg" alt="Render of the RGB board lit, behind its diffuser" width="640">

| Zone | Hardware |
|---|---|
| The ring | Addressable RGB LEDs on a board at the base of the tower, behind a white diffuser |
| The logo | The crescent on the front, lit evenly from behind by a thin RGB backlight panel: one RGB LED in a diffusing acrylic panel, so the whole logo glows in one colour |

<img src="images/render-closed.jpg" alt="Wavie closed, with the ring lit at the base and the crescent logo lit on the front" width="480">

## How they are driven

- **The ring** is a chain of addressable LEDs driven from one data line, through a level shifter so the 3.3 V processor drives the 5 V LEDs reliably. Its total current is limited in software, so it is never driven full white at full brightness.
- **The logo** is a single RGB LED with three channels driven directly by the main board. Its red channel has a different resistor from green and blue, so the firmware balances the three to make white look white.

## What the lights are for

Wavie is meant to be left alone. The lights are how it shows what it is doing without opening the app. The plan:

- **Idle:** a colour and brightness you choose, for each zone.
- **Working:** a visible change while a test is running.
- **Needs attention:** a distinct state when something needs you, such as low reagent or a fault.

The exact colours and patterns have not been chosen yet.
