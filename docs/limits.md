# Limits

BagaSew is an early version. These are the known limits.

## Simulation

- The drape is a preview, not a fit study. Loose woven cloth is not reliable with this solver.
- Cloth-on-cloth contact is off by default. When on, it can crumple where many seams meet at one point.
- A piece too small to close around the body pierces it or makes the solver unstable; the cloth is then put back. One single piece cannot go all the way around the body.
- A piece that nothing holds (not sewn, or sewn only to pieces that slide off) falls under Play. It is put back where it was and stays still, with a note in the panel.
- Layers order pieces (a pocket over a front) but are not a full cloth-on-cloth collision.

## Pattern

- Flattening a strongly curved shape in a single piece can leave a spike in the outline at a notch tip. Cut such shapes into gores.
- Non-developable pieces on stiff fabric converge slowly; very noisy surfaces may keep a few flipped triangles.
- No facings. The dart mouth is bridged straight (no folded dart cap).
- Grading is proportional (one width and one length step for the whole garment), not per-point grade rules.

## Fabrics

The fabric values are typical values for each class of cloth, not measurements of a specific bolt. For a cloth you have at hand, measure it and use **My fabric**.

## Inflatables

See [Inflatables & sails](inflatables.md#limits).
