---
title: Connected Spiral Infill
context: Side project · 2026
order: 4
summary: A slicer toolpath that prints each solid 3D-print layer as one continuous spiral, with fewer starts and retractions.
stack: [Python, OrcaSlicer, OSQP, G-code]
url: ""
---
Solid top and bottom layers of a 3D print are usually filled with many separate lines or loops. Each one needs a start, a stop and often a retraction, and those are where blobs, seams and stringing come from. I wanted to see if the whole area could be printed as **one continuous spiral** that starts in the middle and winds out to the walls, with as few stops as possible.

The idea is adapted from Zhao et al. (2016), *Connected Fermat Spirals for Layered Fabrication*. The paper builds the spiral from contours, but its sharp turns and tight concentration points cause blobs on real prints, so I changed the approach for solid infill:

- **A smooth main spiral** from the centre to the wall, with every ring joined by a gentle ramp and all ramps aligned in one zone, like a CNC pocket-finishing toolpath.
- **Fermat-style detours** for side pockets and holes, costing only two turnarounds each.
- **Variable line width**, optimised across the whole layer, so each bead presses against its neighbours and the walls while the width can only change gradually.
- **A turning-radius rule**, so the bead never folds over itself on a tight corner.

![Layer 3 of the coaster: Orca's default lines on the left, the continuous spiral on the right, coloured from the centre (printed first) to the wall (printed last)](/images/toolpath-layer-3.png)

The program works as a post-processor on Orca Slicer's G-code. It finds each solid region in an existing slice, replaces it with the spiral, and leaves everything else untouched. A safety check skips any block that would need more retractions than Orca's own version.

On my test coaster (PETG-CF, 0.6 mm nozzle, Bambu Lab A1 mini), the gain is modest for simple parts. On the top surface of the coaster, Orca made four starts and four retractions where the spiral makes one start and three retractions. On a real export from a larger part, starts in replaced solid infill dropped from 266 to 200 and retractions from 370 to 149.

It is still a prototype. The next step is to print parts side by side and compare the surface, the stringing and the print time. Slicing is also slower than Orca's default, mostly because of the width optimisation, though I have brought a single layer down from about 48 seconds to about 15.
