# Planetary gearbox

A hand-cranked planetary gearbox that stands on a desk, designed in [SolidCraft](https://solidcraft.io) for 3D printing. Four turns of the crank move the planets round once, which also turns a dial on the back.

![The gearbox turning](optimized-for-printing/turning.gif)

## Files

- `optimized-for-printing/`: the version to print. It has wider tooth gaps, stronger pins and crank, and parts that guide themselves together.
- The top-level design and `print/`: the first version, kept for reference.

Open the `.sc` files in SolidCraft, or the `.step` files in other CAD apps.

## Printing

No supports needed. Suggested settings: PLA, 0.4 mm nozzle, 0.2 mm layers, 4 walls, 20% infill.

In `optimized-for-printing/print/`:

- `prusa-xl-fit-test-sun-and-crank.3mf`: print this first. The crank should push firmly onto the sun gear.
- `prusa-xl-all-parts.3mf`: everything, laid out for a Prusa XL. Toolheads: 1 housing; 2 carrier, cap and dial; 3 planets; 4 sun; 5 crank.
- `0-all-parts-one-plate.3mf`: everything in 180 × 180 mm, for other printers.
- `1-` to `7-`: single parts. Print the planet gear three times.

This hasn't been test-printed yet. If the fits are off, change these parameters in SolidCraft and export the parts again:

- `press`: push-together joints. Raise it if they are too tight.
- `fit`: turning parts. Raise it if they are stiff.

## Assembly

1. Push the dial through the back of the housing and into the carrier (the disc with pins).
2. Slide on the sun gear and the three planets.
3. Press on the three-armed cap, then the crank. If any of the dial, cap or crank is loose, add a drop of glue, but keep it off the gears.
