# Build history

How Wavie got from a plywood board to the tower it is today. Dates are approximate, and earlier designs shown here were replaced; the rest of this wiki describes the current design.

## The beginning: proof of concept

The idea was first proven on a plywood board. Eight servo-driven pinch valves squeezed silicone tubes into a shared manifold, a pump moved the liquid, and an Arduino ran it all, with commercial test reagents in the loop.

<img src="images/history-poc-bench.jpg" alt="The proof-of-concept bench: eight servo pinch valves around a central manifold on a plywood board, with a pump and an Arduino" width="480">

*The proof-of-concept bench.*

<img src="images/history-poc-testing.jpg" alt="The proof-of-concept rig running a test with reagent bottles beside it" width="480">

*Running a live test on the proof of concept.*

<img src="images/history-poc-pinch-valve.jpg" alt="The very first single pinch valve, held in a hand" width="480">

*The very first pinch valve. This form was scrapped.*

## 2025: the first CAD and the tower shape

The design moved into CAD, and the instrument took on its tower form.

<img src="images/history-2025-07-tower-cad.jpg" alt="An early CAD model of the tower" width="320">

*An early tower in CAD, July 2025.*

An early prototype was shown at a trade show in August 2025. The project has changed a great deal since.

<img src="images/history-2025-08-trade-show.jpg" alt="An early Wavie booth at a trade show" width="480">

## Late 2025: one valve instead of eight

The biggest change: eight separate pinch valves became **one motor-driven rotary pinch valve** working on a circular eight-tube manifold. That one change is what made a small tower possible.

<img src="images/history-2025-10-manifold.jpg" alt="A clear printed eight-tube manifold with tubes leaving in every direction" width="480">

*A printed eight-tube manifold, October 2025.*

<img src="images/history-2025-10-valve-parts.jpg" alt="Printed valve parts held in a hand, with the manifold behind" width="480">

*Valve parts, October 2025.*

<img src="images/photo-valve-prototype.jpg" alt="The rotary valve on its blue test frame, driven by a stepper motor" width="480">

*The rotary valve on its blue test frame.*

<img src="images/history-2025-11-cuvette.jpg" alt="A printed clear cuvette held in front of a CAD screen" width="320">

*The first printed cuvette, November 2025.*

## Early 2026: real hardware

The printed chassis came together, and the first custom boards came back from the factory.

<img src="images/history-2026-02-chassis.jpg" alt="The first assembled printed chassis with tubing" width="480">

*The first assembled chassis, February 2026.*

<img src="images/history-2026-03-board.jpg" alt="The first fabricated main board held in a hand" width="480">

*The first fabricated main board, March 2026.*

<img src="images/history-2026-03-power-on.jpg" alt="The main board powered on, with a green LED lit" width="480">

*First power-on.*

<img src="images/history-2026-03-rgb-ring.jpg" alt="The RGB ring lit on the bench" width="480">

*The RGB ring lit for the first time. This test is what showed the LEDs needed a level shifter, which the RGB board now carries.*

## Spring 2026: fluidics and optics on the bench

<img src="images/history-2026-04-optics-test.jpg" alt="An optical bench test with real cuvettes" width="480">

*An optical bench test with real cuvettes, April 2026.*

<img src="images/pump-drops.gif" alt="An early pump prototype pushing a drop out to the end of a tube and drawing it back in, over and over" width="320">

*An early pump prototype pushing a drop out and drawing it back in, over and over, to show how finely it can meter, April 2026.*

<img src="images/history-2026-04-manifold-print.jpg" alt="A printed manifold on a cutting mat" width="480">

*An early manifold print in chemically resistant resin, April 2026.*

<img src="images/photo-manifold-rigid10k.jpg" alt="The manifold printed in Formlabs Rigid 10K" width="480">

*The manifold printed in Formlabs Rigid 10K.*

<img src="images/history-2026-04-assembly.jpg" alt="The chassis assembled on the bench with the pump and valve in place" width="480">

*The chassis assembled on the bench, April 2026.*

<img src="images/photo-mainboard.jpg" alt="An earlier main board design with its four BNC probe sockets" width="480">

*The first main board, V0.1, whose functions have been validated on the bench. Bare boards for the revised V0.2 design have been made but are not yet assembled.*

## Now

The first main board (V0.1) did its job: bench testing validated its functions and showed what needed to change, including an I²C address conflict between the probe converters that V0.2 fixes. The revised V0.2 boards are designed and published, and bare boards and a solder stencil have been made. They are not yet assembled.

Wavie is in development, and the Wavie Beta Kit is open for [pre-order](https://www.reef-metrics.com/#beta-kit). Progress is posted on [Discord](https://discord.gg/4rHbTdAK5G).

<img src="images/render-installed.jpg" alt="Wavie today, in its tray beside a nano reef with the reagent bottles either side" width="640">
