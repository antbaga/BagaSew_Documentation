# Sew & trims

## Sew (S)

<figure class="demo">
  <img class="film" src="assets/gifs/sew.gif" alt="Click an edge, then its pair. Drag: part of an edge. F: flip." loading="lazy" width="480">
  <figcaption>Click an edge, then its pair. Drag: part of an edge. F: flip.</figcaption>
</figure>

Click an edge, then the edge it is sewn to, in the 3D view or on the table. Sewn edges are drawn in matching colours.

| Key or gesture | Action |
| --- | --- |
| Click an edge, then another | Sew them |
| Drag along an edge | Sew only that part: corners are added at the two ends of the part |
| Click an edge, Shift+click others, then Enter | One edge to several: the first edge is divided between them in proportion to their lengths, in the order they lie along it |
| Shift+click an edge that is already sewn | Share it: the edge is divided at a new corner, one part per seam (two pieces sewn on one side of a third) |
| F | Flip the direction of the seam under the mouse |
| X | Remove the seam under the mouse |

**Check** (bar, on by default) marks the seams worth a look: two edges of different lengths (with both lengths and the difference), and a seam that looks twisted. Press F over a twisted seam to flip it.

**Close Gaps Under** (bar, 5 cm by default): two pieces drawn next to each other never touch exactly. When the two edges you sew are closer than this, both pieces grow along the body until they meet half way (overlapping pieces are trimmed back), so the seam closes without stretching the cloth. **Close Gaps Now** does the same for every seam. 0 turns it off.

Two edges of different lengths can be sewn on purpose: the longer one is gathered by the simulation, and the pattern says "GATHER to" with the target length.

### Sewing a piece onto another (patch pocket)

Every piece has a **Layer** (Piece box). 0 is next to the body; a piece of a higher layer stays over the pieces of lower layers. A piece drawn over existing cloth goes one layer up by itself.

With Sew, click an edge and then the **inside** of the piece it lies on: the edge is sewn onto that piece. For a patch pocket, sew three edges and leave the top open. The position is kept in the flat pattern of the piece underneath, drawn on the table and printed on the pattern with the name of the pocket.

This is an ordering of layers, not a full cloth-on-cloth collision (see [Cloth Collision](simulation.md#cloth-collision)).

## Trim (B)

<figure class="demo">
  <img class="film" src="assets/gifs/trim.gif" alt="Pick a trim, click an edge, drag the zip slider to open it." loading="lazy" width="480">
  <figcaption>1 elastic, 2 topstitch, 3 zip, 4 buttons, then click an edge. Drag the zip slider to open it.</figcaption>
</figure>

Click an edge to put a trim on it. Press 1 / 2 / 3 / 4, or pick in the bar, to choose which:

| Trim | Effect | Setting |
| --- | --- | --- |
| 1 Elastic | The cloth gathers along the edge to the length of the elastic, in the simulation too. The pattern gives the length to cut the elastic | Elastic Length (70 % of the edge by default) |
| 2 Topstitch | A visible line of stitches near the edge | From the Edge (6 mm by default) |
| 3 Zip | On a sewn edge, closes its seam | |
| 4 Buttons | On a sewn edge, close its seam. The pattern marks buttons on one piece and buttonholes on the other | Count (5 by default) |

- **O** over a zip or buttons opens or closes them; an open closure leaves the seam open in the simulation. One closure per seam.
- A zip on a seam has a **slider**, a handle drawn on the cloth and on the table. Drag it along the zip to open it as far as you like: the seam is held below the slider only, live while the simulation runs. One pull is one undo step.
- **X** removes the trims from the edge under the mouse.
- The settings in the bar keep changing the trim put on last.

Trims follow the edits of the piece: a corner added on the edge, a cut, a mirror.
