# Fluid path

Wavie moves every liquid through one shared path: a rotary valve, a peristaltic pump and the cell. Six reagents, the tank sample and the waste all connect at the valve.

![Diagram: the shared fluid path](images/diagram-fluid-path.svg)

## Built-in protection: keeping reagent out of the tank

The rotary valve is a **pinch valve**: the eight tubes run through it, and it squeezes every tube shut except the one it is set to. Only **one port is ever open at a time**, so two ports are never connected to each other.

So a reagent bottle and the line that reaches the tank are never open at the same time: reagent cannot flow from a bottle straight into the tank line. Used liquid is emptied from the cell through the waste port into its own bottle.

That part of the protection comes from the shape of the valve, not from software. The pump, the manifold and the cell are shared, though, and the pump runs both ways, so the firmware is designed to add a second layer: used liquid is only pumped out through the waste port, the valve homes before every test, and Wavie refuses to move liquid when it is unsure where the valve is.

![Diagram: the valve leaves one tube open and pinches the other seven shut](images/diagram-valve-one-port.svg)

## The rotary valve

<img src="images/render-valve.jpg" alt="Render of the rotary pinch valve: the clear housing over the eight-armed manifold, and the home switch on the left" width="640">

Eight tubes pass through the valve, one per port. A NEMA 17 stepper motor turns the valve directly, with no gearbox. One revolution of the motor is 200 full steps, and the eight ports sit 45° apart, so each port is exactly 25 steps from the next.

| Ports | Use |
|---|---|
| 6 | Reagents, one per bottle |
| 1 | Tank sample |
| 1 | Waste |

All eight ports are used. There is no spare.

### Finding a port

A limit switch marks the home position. To home, the valve turns toward the switch until it trips, backs off, then approaches again slowly for a precise stop. From home, every port is a fixed number of steps away, and the valve takes the shortest way round in either direction.

Only one number is calibrated for each unit: the offset from the switch to the first port. Because the ports are fixed 45° apart on a rigid part, the rest follow from it.

If the step count and the switch ever disagree, Wavie stops with a fault rather than guess which port it is on.

### Keeping the motor cool

The valve motor only needs power while it turns. Between moves its current is turned right down, which keeps it cool; the valve is re-homed before each test so any drift is caught.

### An early valve

<img src="images/photo-valve-prototype.jpg" alt="An early valve prototype: a stepper motor on a blue printed frame above a clear round valve body with tubes leaving at the sides" width="640">

*An early valve design, with the stepper motor above the valve body and the tubing leaving at the sides.*

## The manifold

<img src="images/photo-manifold-rigid10k.jpg" alt="The valve manifold printed in Formlabs Rigid 10K: a white disc with eight tube connections around its edge and a central port" width="640">

*The manifold, printed in Formlabs Rigid 10K.*

The manifold is the circular part the eight tubes connect to, and every liquid passes through it, so its material matters. It is printed in **Formlabs Rigid 10K** resin, chosen for its chemical compatibility. The pinch valve works on the tubes around it, opening one at a time.

## The pump

<img src="images/render-pump.jpg" alt="Render of the peristaltic pump, exploded: the NEMA 11 motor, the mount, the roller carrier with its rollers, and the clear pump head" width="640">

A peristaltic pump moves every liquid. Rollers on a carrier squeeze a length of tubing against the pump head and push liquid along it. The liquid only ever touches the inside of the tube, never the motor or the rollers.

The pump is driven by a NEMA 11 stepper motor and runs in both directions: forward to fill the cell, backward to empty it.

| | |
|---|---|
| Resolution | About 2,325 motor steps per millilitre, measured by weight on a prototype. One step moves roughly 0.0004 mL |
| Default speed | About 18.6 seconds per millilitre |
| Calibration | Each unit is calibrated by weight, separately in each direction, because the two can differ. The values are stored on the unit |

Full steps are fine enough that the motor's resolution is not what limits accuracy, so the pump does not need microstepping. What one step is worth in dKH and ppm, and what does limit accuracy, is worked through on [Design calculations](Design-calculations#titration-what-one-step-means-in-reef-units).

<img src="images/pump-drops.gif" alt="An early pump prototype pushing a drop out to the end of a tube and drawing it back in, over and over" width="320">

*An early pump prototype pushing a drop out to the end of the tube and drawing it back in, over and over, to show how finely it can meter. [Full clip (MP4)](images/pump-drops.mp4).*

## Tubing

The tubing is **Norprene**. It runs from the bottles and the tank to the manifold, from the manifold through the pump to the cell, and out to the waste bottle. Tubes for the six reagents, the sample and the waste leave the tower at its sides.

Pump tubing is squeezed on every dose, so it wears over time and is replaceable. See [Repair and parts](Repair-and-parts).

## The cell

The cell holds up to **3.5 mL**. The firmware treats that as a hard limit: any step that would overfill the cell is refused before the pump moves. A stirrer under the cell mixes the sample after each addition. The cell sits in the photometer; see [Optics](Optics).

## Safety rules in the firmware

The firmware is being written to these rules. Each one is checked before anything moves:

| Rule | What happens |
|---|---|
| Cell limit | A step that would take the cell past 3.5 mL is refused |
| Unknown cell contents | Only emptying the cell to waste is allowed |
| Unknown valve position | The valve homes first, or the step is refused |
| Homing takes too long | The move stops at a set limit instead of grinding |
| Pump not calibrated | No measured dose is allowed |
| Reagent estimated empty, or waste estimated full | The test does not start. Levels are estimated from what has been pumped; there are no level sensors |
| Motor driver too hot | Motion pauses and Wavie reports it |

Two more checks came out of the [safety analysis](Safety-analysis) and are being added: the valve returns to home and checks the switch before any move that empties the cell, and the motor drivers' stall detection stops a jammed valve.

When Wavie starts up, it empties the cell to waste and homes the valve before it accepts any command. If a test is cancelled at any point, the cell is emptied and rinsed, the valve is homed and the motors are switched off. No path leaves liquid sitting in the cell.
