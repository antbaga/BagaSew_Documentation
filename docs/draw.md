# Draw pieces

Four tools make new pieces: **Draw Piece**, **Shape**, **Copy Piece** and **Extend** (on [Shape pieces](edit.md#extend-a)). **Place** lays a free piece on the body and **Delete Piece** removes one.

## Draw Piece (D)

<figure class="demo">
  <img class="film" src="assets/gifs/draw.gif" alt="Click points on the body. Double-click closes the piece." loading="lazy" width="480">
  <figcaption>Click points on the body. Double-click closes the piece.</figcaption>
</figure>

Click points on the body, then double-click, press Enter or click the first point again to close the outline. The line from the last point to the mouse lies on the body, like the edge the click will make. The piece appears on the body and flat on the table.

| Key or gesture | Action |
| --- | --- |
| Left click | Add a point |
| Hold the button and drag | Curve the outline through that point; the drag is its handle |
| Double-click / Enter / click the first point | Close the piece |
| Type a number, then Enter | The next point goes at that distance (cm), towards the mouse |
| Shift (on the table) | Keep the line straight across or up |
| Ctrl | No snapping |
| Backspace | Remove the last point |
| Right click | Leave Edit Cloth |

**Snapping and auto sew.** While drawing, points snap to the corners and edges of other pieces. An edge drawn from one corner of another piece to the next takes the line of that edge and is sewn to it as the piece is made. A point snapped inside an edge puts a corner there, so the new piece is sewn to that part of the edge only. Turn **Auto Sew** off in the bar to draw without sewing.

**Symmetry** (bar): draw one half, the other half is drawn with it, mirrored about the middle of the body (on the table, about the first point). A point near the middle goes on it.

**Ease** and **Off the Body** (bar, 3D view only): *Ease* makes the next pieces bigger than the body, cut from the body grown by that much, so they hang loose under Play (0 is skin tight). *Off the Body* is how far from the body a new piece is placed (4 mm by default).

### Drawing on the table

The same tool draws on the table: click points in the UV Editor. The length of the current segment shows next to the mouse. A piece drawn on the table is a **free piece**: it keeps the size you drew, whatever the body. It stands flat in front of the body, even under Play, until you lay it on the body with **Place** or sew it to another piece, which pulls it into place. Use this for pieces with real ease: a skirt panel, a patch pocket, a ruffle.

## Shape (N)

<figure class="demo">
  <img class="film" src="assets/gifs/shape.gif" alt="Drag a rectangle or ellipse on the plane facing you." loading="lazy" width="480">
  <figcaption>Drag a rectangle or ellipse on the plane facing you. Shift: square. Click: bar size.</figcaption>
</figure>

A rectangle or an ellipse, picked in the bar.

- **In the 3D view**, the shape is dragged on a plane that faces the view, placed against the body under the mouse. A grid of 2.5 cm squares shows that plane around the mouse. The new piece stands where it was drawn, moved towards you until it is 3 cm clear of the body and of any cloth behind it.
- **On the table**, the drag is flat.

Drag for a piece of that size (Shift: square or circle), or click for a piece of the **Width** and **Height** set in the bar. **Add** in the bar (or Enter on the table) makes a piece of the bar's size in front of the body. A shape is a free piece: Place it or sew it.

## Copy Piece (K)

<figure class="demo">
  <img class="film" src="assets/gifs/copy.gif" alt="Click a piece: a copy. Mirrored in the bar: left for right." loading="lazy" width="480">
  <figcaption>Click a piece: a copy. Mirrored (bar): left for right.</figcaption>
</figure>

Click a piece to copy it with its holes, lines, fabric and layer. **Mirrored** in the bar makes the mirror image (a left for a right). The copy is free of the body.

## Place (P)

<figure class="demo">
  <img class="film" src="assets/gifs/place.gif" alt="Click a piece, then the body. Left / Right: turn." loading="lazy" width="480">
  <figcaption>Click a piece, then the body. Left / Right: turn.</figcaption>
</figure>

Click a piece, then the body: the piece wraps around the body there. Its outline follows the mouse before the second click; Left / Right arrow turns it. Then press Play. 3D view only.

## Delete Piece (R)

<figure class="demo">
  <img class="film" src="assets/gifs/remove.gif" alt="Click a piece: deleted." loading="lazy" width="480">
  <figcaption>Click a piece to delete it.</figcaption>
</figure>
