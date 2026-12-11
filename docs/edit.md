# Shape pieces

All these tools work on the body and on the table, unless noted. After an edit, the piece is remeshed when the mouse is released.

## Edit (E)

<figure class="demo">
  <img class="film" src="assets/gifs/edit.gif" alt="Drag a point to move it, drag an edge to curve it, slide an edge with its arrows." loading="lazy" width="480">
  <figcaption>Drag a point: move. Drag an edge: curve. Edge arrows: slide the edge; a sewn edge takes its pair along.</figcaption>
</figure>

| Key or gesture | Action |
| --- | --- |
| Press and drag a point | Move it |
| Drag an edge | Curve it (grab an existing curve point to move it instead) |
| Double-click an edge | Add a corner |
| Click | Select a point or an edge (Shift: add to the selection) |
| Drag from empty space | Box-select points |
| Drag one of several selected points | Move them all |
| Arrow keys | Nudge the selection 1 cm (Shift: 1 mm) |
| Type a number while dragging | Exact distance |
| X | Delete the point under the mouse, or the selected points |
| Drag a piece (table) | Move it on the table |

**Sliding an edge.** An edge under the mouse shows two small arrows next to its middle. Drag them (or Ctrl+drag the edge) and the edge slides parallel to itself, in whole millimetres, so the piece gets longer or shorter. When the edge is sewn, the edge on the other side of the seam goes along: the seam moves, one piece gains what the other gives, in one undo step. Hold Shift to slide the edge alone.

**The bar** offers what fits the selection:

| Setting | When |
| --- | --- |
| X / Y | One point selected: its position in the piece |
| Align (horizontal / vertical) | Two points or more |
| Smooth | Curves selected |
| Length | An edge selected: typed, the edge grows or shrinks from its first corner, keeping its shape |
| Same Length | Two edges: the second takes the length of the first |
| Lengths | Writes the length of every edge on the table |

<figure class="demo">
  <img class="film" src="assets/gifs/equal.gif" alt="Select two edges: the second takes the length of the first." loading="lazy" width="480">
  <figcaption>Same Length: select two edges (Shift+click), the second takes the length of the first.</figcaption>
</figure>

<figure class="demo">
  <img class="film" src="assets/gifs/smooth.gif" alt="Select a curved edge: its curve is evened out." loading="lazy" width="480">
  <figcaption>Smooth: select a curved edge, its curve is evened out.</figcaption>
</figure>

Pointing at an edge shows its length, with the length of the edge it is sewn to ("gathered 30%" when it is longer: the simulation gathers it, and the pattern says "GATHER to"). While a point is dragged, the lengths that change follow.

## Select (Z)

<figure class="demo">
  <img class="film" src="assets/gifs/select.gif" alt="Click a piece, then use the handles to move, turn or scale it." loading="lazy" width="480">
  <figcaption>Click a piece (Shift: more). Handles: move, turn, scale.</figcaption>
</figure>

| Key or gesture | Action |
| --- | --- |
| Click a piece | Select it (Shift: add) |
| Drag from empty space | Box select |
| Ctrl+A | Select all |
| Drag the selection | Move it (on the body: in the plane of the view) |
| Ctrl + drag | Turn it (table: Shift for 15° steps) |
| Corner handle (table) | Scale (Shift: keep the ratio, the opposite corner stays put) |
| Arrow keys (table) | Nudge 1 cm (Shift: 1 mm) |
| Ctrl+D | Duplicate |
| Ctrl+C / Ctrl+V | Copy / paste |
| X | Delete |

The selection carries a **gizmo** in both views: red, green and blue arrows move it along one axis (X and Y on the table; X, Y and Z of the scene on the body), the white square moves it freely, the yellow ring turns it (Shift: 15° steps), and on the table the white corners of its box scale it. The bar has **Width** and **Height** of the active piece, quarter turns of the fabric, Duplicate, Mirror Copy and Delete. Each gesture is one undo step.

<figure class="demo">
  <img class="film" src="assets/gifs/mirror-copy.gif" alt="Mirror Copy: the selected pieces, left for right." loading="lazy" width="480">
  <figcaption>Mirror Copy: the selected pieces, left for right.</figcaption>
</figure>

## Extend (A)

<figure class="demo">
  <img class="film" src="assets/gifs/extend.gif" alt="Drag an edge out: a new sewn piece grows from it." loading="lazy" width="480">
  <figcaption>Drag an edge out: new sewn piece. Shift+click: several edges.</figcaption>
</figure>

Drag an edge outwards: a new piece grows from it, sewn to that edge. Type a number while dragging for the exact width; a plain click on an edge uses the **Width** of the bar. Shift+click picks more edges; drag one of them and they all grow by the same width. Edges that follow each other grow **one band** that turns their corners, sewn to each of them; separate edges grow one band each. Esc forgets the picked edges.

## Cut (C)

<figure class="demo">
  <img class="film" src="assets/gifs/cut.gif" alt="Click the outline, points across, then the outline again." loading="lazy" width="480">
  <figcaption>Click outline, across, outline again. Double-click inside: slit.</figcaption>
</figure>

Click the outline of a piece, points across it, then the outline again: two pieces. A double-click inside the piece ends the cut there and makes a **slit**, whose two lips can be sewn (a dart). Backspace removes the last point.

## Loop Cut (L)

<figure class="demo">
  <img class="film" src="assets/gifs/loop.gif" alt="Hover an edge, click: the piece is cut across." loading="lazy" width="480">
  <figcaption>Hover an edge, click: the piece is cut across.</figcaption>
</figure>

Hover an edge: the cut across the piece is previewed. Click to cut the piece in two, from that edge to the one it faces. Seams on the edges cut through are kept (the edges they are sewn to are divided at the same place). Shift+click only adds a corner on the edge.

**Sew the Cut** (bar of Cut and Loop Cut, on by default) sews the two new edges to each other, and sews the lips of a slit.

## Hole (H)

<figure class="demo">
  <img class="film" src="assets/gifs/hole.gif" alt="Click the outline of the hole, double-click to cut it." loading="lazy" width="480">
  <figcaption>Click the outline of the hole. Double-click cuts it. X removes.</figcaption>
</figure>

Click the outline of a hole on a piece, double-click to cut it. X over a hole removes it. Backspace removes the last point.

## Dart (V)

<figure class="demo">
  <img class="film" src="assets/gifs/dart.gif" alt="Click an edge, then the tip. Left / Right: width." loading="lazy" width="480">
  <figcaption>Click an edge, then the tip. Left / Right: width.</figcaption>
</figure>

Click an edge, then where the dart ends inside the piece. Left / Right arrow changes its width (also **Width** in the bar); its size is written next to the mouse. The two legs are sewn, and a seam on the edge is kept on both sides. The printed pattern does not cut the dart out: it draws its legs and marks its point.

## Line (I)

<figure class="demo">
  <img class="film" src="assets/gifs/line.gif" alt="Click points, double-click ends. 1 fold, 2 topstitch, 3 guide." loading="lazy" width="480">
  <figcaption>Click points, double-click ends. 1 fold, 2 topstitch, 3 guide.</figcaption>
</figure>

A line inside a piece, clicked point by point. A click on an edge starts or ends the line on the outline; Enter or double-click finishes it. Press 1, 2 or 3 (or pick in the bar) for its kind:

| Kind | Effect |
| --- | --- |
| 1 Fold | The cloth bends freely along it: a crease, a lapel roll line, a pleat |
| 2 Topstitch | The cloth is stiffer along it |
| 3 Guide | A mark for the sewer (pocket placement, button line); no effect on the cloth |

All three are printed on the pattern, each with its own dashes. Drag a point of a line to move it, press 1 / 2 / 3 over a line to change its kind, X to remove it. Lines follow the piece when it is edited, turned, mirrored or unfolded.

## Measure (M)

<figure class="demo">
  <img class="film" src="assets/gifs/measure.gif" alt="Click two points: the length. Shift+click on the body: round it." loading="lazy" width="480">
  <figcaption>Click two points: the length. Shift+click on the body: round it.</figcaption>
</figure>

Two clicks on a piece give the length of cloth between them (and its current length when it is stretched). On the body, two clicks give the length along its surface; on the table, the straight distance. **Shift+click** on the body measures around it (chest, waist, hips) in the plane picked in the bar: *Level*, *Side* or *Front*. Measures stay shown until X or **Clear**.

## Mirror, Unfold, Tighter / Looser

In the **Piece** box, for the last piece clicked:

- **Mirror Piece** makes its mirrored twin on the other side of the body. The two stay symmetric: move, add or delete a point on one and the other follows. Seams to pieces that have a twin are mirrored, and an edge on the middle of the body is sewn to its mirror. Cutting one of them, or the unlink button, ends the link.
- **Unfold** (for a piece with an edge on the fold): the whole piece, both halves.
- **Tighter / Looser**: the piece 2 % smaller or bigger all round. The same buttons in the Garment box act on the whole garment.
