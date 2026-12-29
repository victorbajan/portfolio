---
title: Roller Screw
context: Side project · 2024
order: 2
summary: A 3D printed roller screw designed as an alternative linear actuator.
stack: [Tag, Tag, Tag]
url: ""
---
I wanted to challenge myself to design a roller screw that can be 3D printed. The idea is a real linear actuator that is fully 3D printed.

<!-- IMAGE: hero photo or render of the finished print
![Finished 3D printed roller screw](/images/roller-screw-hero.jpg)
-->

## Why a roller screw

Linear actuators are everywhere, from simple window openers to CNC machines and industrial automation. I have always been intrigued by them: the function is simple, but the applications range from fast actuation to heavy duty.

The one that has always interested me most is the roller screw. It trades design and manufacturing difficulty for almost no performance compromise, which makes it suitable for high-precision, high-speed, heavy-load, long-life and heavy-use applications.

## How it works

![Transparent view of the assembled roller screw showing the rollers, casing and connector](/images/roller-screw-assembly.png)

<!-- TODO: one or two sentences on how the parts work together. Describe the screw (is it the M12 × 1.5 part?), the roller diameter (about 20 mm from the 12 mm and 52 mm figures?) and why the rollers use double helical gears (synchronisation without axial thrust?). -->

### Rollers

The roller screw has 6 rollers with double helical gears at the top and bottom. The thread is M12 × 1.5.

![Roller with double helical gears](/images/roller-screw-roller.png)

### Casing

The casing is as thin as possible. It has double helical gears that mesh with the rollers and an M52 × 1.5 internal thread.

![Section view of the casing, with its internal thread and double helical gears meshing with the rollers](/images/roller-screw-casing.png)

### Connector

This is the part that makes the roller screw work as one unit. It constrains all the rollers so they move together, and it allows the roller screw to be printed in place, so there is nothing to assemble.

![Connector holding the rollers](/images/roller-screw-connector.png)

<!-- TODO: explain how the connector holds the rollers evenly spaced as they orbit the screw, and how that makes print-in-place possible -->

## Printing it in place

<!-- IMAGE: cross-section or clearance view showing the gaps that let it print assembled
![Print-in-place clearances](/images/roller-screw-clearances.jpg)
-->
