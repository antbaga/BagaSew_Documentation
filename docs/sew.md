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
  <figcaption>1 elastic, 2 topstitch, 3 zip, 4 buttons, then click an edge. Drag the zip slider to open it. 5 (button) and 6 (lacing) are below.</figcaption>
</figure>

Click an edge to put a trim on it. Press 1 to 6, or pick in the bar, to choose which:

| Trim | Effect | Setting |
| --- | --- | --- |
| 1 Elastic | The cloth gathers along the edge to the length of the elastic, in the simulation too. The pattern gives the length to cut the elastic | Elastic Length (70 % of the edge by default) |
| 2 Topstitch | A visible line of stitches near the edge | From the Edge (6 mm by default) |
| 3 Zip | On a sewn edge, closes its seam | |
| 4 Buttons | A row of buttons along the edge. On a sewn edge they close its seam. The pattern marks buttons on one piece and buttonholes on the other | Count (5 by default) |
| 5 Button | One button where you click on a piece, anywhere inside it: on a tab, a lapel, a cuff | Size (diameter, 1.8 cm by default) |
| 6 Lacing | Click an edge, then the edge on the other side: eyelets along both, the lace crossed from one side to the other and tied in a bow at the lower end | Eyelets (on each side, 4 by default) |

- **O** over a zip, buttons or a lacing on a seam opens or closes it; an open closure leaves the seam open in the simulation. One closure per seam.
- A zip on a seam has a **slider**, a handle drawn on the cloth and on the table. Drag it along the zip to open it as far as you like: the seam is held below the slider only, live while the simulation runs. One pull is one undo step.
- A **lacing** between two edges sewn to each other is the closure of that seam (a lace-up opening). Between two edges that are not sewn together it is laid over the cloth, like a corset lacing across a back. Esc forgets the first edge.
- **X** removes the trims from the edge under the mouse, or the button under it.
- The settings in the bar keep changing the trim put on last.
- The pattern marks every button and eyelet, and gives the length of lace to cut (the crossings, the bow and its two ends).

Trims follow the edits of the piece: a corner added on the edge, a cut, a mirror.

### Buttons, eyelets and laces in 3D

<figure class="still">
  <img src="assets/img/hardware.png" alt="Silver buttons on the straps and lapels of the Vest Dress, and the lacing at its back." loading="lazy">
  <figcaption>Buttons put at points of the straps and lapels, and a lacing across the back (Vest Dress, rendered in Cycles).</figcaption>
</figure>

Buttons, eyelets and laces are not only marks: the object **Trims**, in the cloth collection, holds a domed metal button for each button, a metal ring for each eyelet, and the lace as a flat ribbon lying on the cloth, with its bow and two hanging ends. It follows the cloth while the simulation plays, it renders, and it is exported with the [production mesh](mesh.md), sitting on the mesh while the mesh shows. It has two materials, *BagaSew Metal* and *BagaSew Lace*: change them as you like, they are kept. The object goes away by itself when the garment has no buttons or laces left.
