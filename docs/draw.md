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

<figure class="demo">
  <img class="film" src="assets/gifs/auto-sew.gif" alt="A piece drawn against another is sewn to it." loading="lazy" width="480">
  <figcaption>Auto Sew: a piece drawn against another is sewn to it.</figcaption>
</figure>

**Snapping and auto sew.** While drawing, points snap to the corners and edges of other pieces. An edge drawn from one corner of another piece to the next takes the line of that edge and is sewn to it as the piece is made. A point snapped inside an edge puts a corner there, so the new piece is sewn to that part of the edge only. Turn **Auto Sew** off in the bar to draw without sewing.

<figure class="demo">
  <img class="film" src="assets/gifs/draw-symmetry.gif" alt="Draw one half: the other follows, mirrored." loading="lazy" width="480">
  <figcaption>Symmetry: draw one half, the other follows. Enter makes the piece.</figcaption>
</figure>

**Symmetry** (bar): draw one half, the other half is drawn with it, mirrored about the middle of the body (on the table, about the first point). A point near the middle goes on it. Enter or a double-click makes the whole piece.

<figure class="demo">
  <img class="film" src="assets/gifs/draw-two.gif" alt="Draw one piece: its mirror twin is made with it." loading="lazy" width="480">
  <figcaption>Two Pieces: the outline drawn is one piece, its mirror is a second piece, linked to it.</figcaption>
</figure>

**Two Pieces** (bar, with Symmetry): the outline you draw is one piece and its mirror is a second piece, its twin, linked to it (a left and a right). Off, both halves are one piece.

<figure class="demo">
  <img class="film" src="assets/gifs/ease.gif" alt="Ease 4 cm: the piece is cut bigger than the body and starts off it." loading="lazy" width="480">
  <figcaption>Ease: the next pieces are cut bigger than the body and start that far off it.</figcaption>
</figure>

<figure class="demo">
  <img class="film" src="assets/gifs/gap.gif" alt="Off the Body 3 cm: the piece stands off the body, at the size of the body." loading="lazy" width="480">
  <figcaption>Off the Body: the next pieces stand that far off the body, at the size of the body.</figcaption>
</figure>

**Ease** and **Off the Body** (bar, 3D view only): *Ease* makes the next pieces bigger than the body, cut from the body grown by that much, so they hang loose under Play (0 is skin tight). *Off the Body* is how far from the body a new piece is placed (4 mm by default).

### Drawing on the table

The same tool draws on the table: click points in the UV Editor. The length of the current segment shows next to the mouse. A piece drawn on the table is a **free piece**: it keeps the size you drew, whatever the body. It stands flat in front of the body, even under Play, until you lay it on the body with **Place** or sew it to another piece, which pulls it into place. Use this for pieces with real ease: a skirt panel, a patch pocket, a ruffle.

## Shape (N)

<figure class="demo">
  <img class="film" src="assets/gifs/shape.gif" alt="Drag a rectangle or ellipse on the plane facing you." loading="lazy" width="480">
  <figcaption>Drag a rectangle or ellipse on the plane facing you. Shift: square. Click: bar size.</figcaption>
</figure>

A rectangle, an ellipse or a shell, picked in the bar.

<figure class="demo">
  <img class="film" src="assets/gifs/shape-kind-circle.gif" alt="Drag an ellipse on the plane facing you. Shift: a circle." loading="lazy" width="480">
  <figcaption>Ellipse: drag on the plane facing you. Shift: a circle.</figcaption>
</figure>


- **In the 3D view**, the shape is dragged on a plane that faces the view, placed against the body under the mouse. A grid of 2.5 cm squares shows that plane around the mouse. The new piece stands where it was drawn, moved towards you until it is 3 cm clear of the body and of any cloth behind it.
- **On the table**, the drag is flat.

Drag for a piece of that size (Shift: square or circle), or click for a piece of the **Width** and **Height** set in the bar. **Add** in the bar (or Enter on the table) makes a piece of the bar's size in front of the body. A rectangle or an ellipse is a free piece: Place it or sew it.

### Shell

<figure class="demo">
  <img class="film" src="assets/gifs/shape-kind-shell.gif" alt="Four clicks: the axis, where the arc starts, where it ends. A half cylinder stands round the front of the body." loading="lazy" width="480">
  <figcaption>Shell: click the two ends of the axis (on the body; Ctrl: off it), where the arc starts, where it ends.</figcaption>
</figure>

A part of a cylinder that stands off the body: an arch over an arm, a puffed sleeve head, a brim, a hoop. Four clicks in the 3D view:

1. **The start of the axis**, on the surface of the body under the mouse. Hold Ctrl (or click beside the body) to put it on the plane facing the view instead.
2. **The end of the axis**, the same way. The length shows next to the mouse.
3. **Where the arc starts.** The radius goes from the end of the axis to the mouse, across the axis; a circle shows at both ends of the axis.
4. **Where the arc ends.** The shell sweeps round the axis after the mouse, along the circle at the end of the axis, either way, up to a full turn. Shift: steps of 15°.

| Key or gesture | Action |
| --- | --- |
| Type a number before a click | The length of the axis (cm), then the radius (cm), then the angle (degrees) |
| Enter | Use the typed number |
| Backspace / Ctrl+Z | One click back |
| Right click | Drop the shell (again: leave Edit Cloth) |

While the arc is swept, the shell turns red when it would come within 5 mm of the body. A cylinder lies flat without stretching, so the piece is an exact rectangle: as wide as the arc is long, as high as the axis, the grain along the axis. It **holds its shape** in the simulation (see [Hold Shape](simulation.md#hold-shape)). On the table, Shell drags a plain rectangle.

## Copy Piece (K)

<figure class="demo">
  <img class="film" src="assets/gifs/copy.gif" alt="Click a piece: a copy. Mirrored in the bar: left for right." loading="lazy" width="480">
  <figcaption>Click a piece: a copy. Mirrored (bar): left for right.</figcaption>
</figure>

<figure class="demo">
  <img class="film" src="assets/gifs/copy-mirror.gif" alt="Mirrored: the copy is the mirror of the piece." loading="lazy" width="480">
  <figcaption>Mirrored: the copy is the mirror, a left for a right.</figcaption>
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
