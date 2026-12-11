# Inflatables & sails

The same flow makes inflatables, air beams, domes and the cells of a kite or a paraglider: draw the pieces on a shape, sew them, give the chambers a pressure and press Play. The air pushes the cloth out and the fit map shows where the cloth is pulled hardest.

<figure class="demo">
  <img src="assets/gifs/inflate.gif" alt="An air beam: ten pieces drawn on a capsule, one chamber at 30 kPa, the Tension map while the pressure rises. The tube is pulled harder than its round ends (p·R against p·R/2)." loading="lazy" width="560">
  <figcaption>An air beam: ten pieces drawn on a capsule, one chamber at 30 kPa, the Tension map while the pressure rises. The tube is pulled harder than its round ends (p·R against p·R/2).</figcaption>
</figure>

## Wearer or Target Shape

In the **Garment** box, under **Body**:

| Body | Behaviour |
| --- | --- |
| Wearer | The body is dressed: the cloth lies on it and cannot go through it |
| Target Shape | The body is the shape the cloth should become. Pieces are drawn right on it (no gap, no ease), it shows as a wire ghost, and the cloth does not touch it, so the air can push the cloth where it wants |

With a target shape, the [fit map](fit-map.md#maps-on-a-target-shape) offers **Stretch**, **Tension** and **Deviation**.

## Chambers

| Action | Where |
| --- | --- |
| Add Chamber | Garment box. A chamber of air with its **Pressure**, in kPa over the outside air. The first chamber takes every piece as its wall |
| Pressure | Per chamber. Negative pressure pulls in. A sail is a chamber whose pressure is the push of the wind |
| Remove Chamber | The X next to a chamber |
| Chamber | Selection box: which chamber the piece is a wall of. The air pushes it outwards |
| Inside | Selection box: the piece stands inside its chamber (a rib, a baffle, a diagonal). No push; it holds the walls by its tension |

When Play starts, the pressure rises over half a second, then follows the slider while it runs. The panel shows the volume of each chamber while playing. Around a target shape, the cloth of a chamber weighs nothing: its shape is the work of the air.

## Accuracy

The live simulation runs the cloth softer than it is. The pressure is scaled down by the same factor, piece by piece, so the cloth stretches as the real one would, and the Tension map reads the real tension.

This was checked against Laplace's law on an air beam (around the tube p·R, along it p·R/2, both within 1 %) and against the exact shape of two discs sewn together and inflated (the Mylar balloon, within 2 %).

## Fabrics for air

The fabric list includes coated ripstop nylon (paragliders, kites), kite ripstop polyester, Dacron sailcloth, TPU-coated nylon (weldable, air beams) and PVC-coated polyester (bouncy castles), with their strength. These are typical values for the class of cloth: check the data sheet of yours.

## Limits

- One pressure per chamber, the same everywhere in it.
- A piece is the wall of one chamber; a wall between two chambers of different pressures is not supported yet.
- The shape of a kite or paraglider in flight depends on how the wind presses on it, which is not computed: the shape shown is an approximation, not a flight.
- The Tension map helps to pick a fabric and to see where to reinforce. It does not certify a structure.
- A dome or cap drawn in one piece can leave a spike in the pattern outline. Cut such shapes into gores.
