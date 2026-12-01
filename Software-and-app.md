# Software and app

The software is still being built. This page covers what has been decided about how it will work; features are added here as they are finished.

## Firmware

The firmware on the main board will:

- run tests on a schedule you choose;
- read the probes continuously;
- guide calibration of the pump, the photometer and each probe;
- check the instrument at start-up, empty the cell and home the valve before accepting any command;
- refuse any action that could overfill the cell or move liquid with the valve in an unknown position (see [Fluid path](Fluid-path#safety-rules-in-the-firmware));
- update over Wi-Fi, and go back to the previous version if an update fails its checks.

## The ReefMetrics app

One app for the ReefMetrics ecosystem, planned for iOS, Android and the web:

- current readings and history for all ten parameters;
- alerts when a reading leaves the range you set;
- test schedules;
- calibration walkthroughs;
- lighting controls;
- reagent and waste levels.

## Setup

The app finds a new Wavie over Bluetooth and hands it your Wi-Fi details. After that, Wavie talks to the app over the internet.

## Independent by design

Wavie is structured to work independently. ReefMetrics will likely support devices through its own backend server, but that is not meant to be the only option for owners who want to run Wavie on their own.

## Source

The firmware and the app are still in development and not public yet. We plan to publish the source of as much of the firmware as possible, under PolyForm Noncommercial 1.0.0: free to read, use and modify for non-commercial purposes.
