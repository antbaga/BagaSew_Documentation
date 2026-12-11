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

<figure class="demo">
  <img class="film" src="assets/gifs/gap-fill.gif" alt="Two pieces 4 cm apart are sewn: both grow until they meet." loading="lazy" width="480">
  <figcaption>Close Gaps: sew two edges apart by less than this, both pieces grow until they meet.</figcaption>
</figure>

**Close Gaps Under** (bar, 5 cm by default): two pieces drawn next to each other never touch exactly. When the two edges you sew are closer than this, both pieces grow along the body until they meet half way (overlapping pieces are trimmed back), so the seam closes without stretching the cloth. **Close Gaps Now** does the same for every seam. 0 turns it off.

Two edges of different lengths can be sewn on purpose: the longer one is gathered by the simulation, and the pattern says "GATHER to" with the target length.

### Seam finish

How a seam is finished shows in the [Final Look](mesh.md#final-look-and-details). Pick it in the second row of the bar before you sew, or select a seam with **Select** and change it there:

| Finish | What shows |
| --- | --- |
| Plain | The seam line, a slight groove, the allowances pressed open under it |
| Topstitched | One row of stitches beside the seam, on one side (**Stitch**: its distance from the seam, 6 mm by default) |
| Flat-felled | Two rows of stitches on one side, the allowances folded under them (jeans, shirts) |
| French | A clean, narrow seam with no stitches showing |
| Piped | A covered cord standing out of the seam |

**Other Side** (Select) shows the finish on the other piece of the seam.

### Sewing a piece onto another (patch pocket)

Every piece has a **Layer** (Selection box). 0 is next to the body; a piece of a higher layer stays over the pieces of lower layers. A piece drawn over existing cloth goes one layer up by itself.

With Sew, click an edge and then the **inside** of the piece it lies on: the edge is sewn onto that piece. For a patch pocket, sew three edges and leave the top open. The position is kept in the flat pattern of the piece underneath, drawn on the table and printed on the pattern with the name of the pocket.

This is an ordering of layers, not a full cloth-on-cloth collision (see [Cloth Collision](simulation.md#cloth-collision)).

## Trim (B)

<figure class="demo">
  <img class="film" src="assets/gifs/trim.gif" alt="Pick a trim, click an edge, drag the zip slider to open it." loading="lazy" width="480">
  <figcaption>1 elastic, 2 topstitch, 3 zip, 4 buttons, then click an edge. Drag the zip slider to open it. 5 (button) and 6 (lacing) are below.</figcaption>
</figure>

Click an edge to put a trim on it. Press 1 to 9 or 0, or pick in the bar, to choose which:

| Trim | Effect | Setting |
| --- | --- | --- |
| 1 Elastic | The cloth gathers along the edge to the length of the elastic, in the simulation too. The pattern gives the length to cut the elastic | Elastic Length (70 % of the edge by default) |
| 2 Topstitch | A visible line of stitches near the edge | From the Edge (6 mm by default) |
| 3 Zip | On a sewn edge, closes its seam. In the Final Look: metal teeth, tape, slider and pull | |
| 4 Buttons | A row of buttons along the edge. On a sewn edge they close its seam. The pattern marks buttons on one piece and buttonholes on the other. With **Fastens** on, click the edge with the buttonholes next (see [Buttons that fasten](#buttons-that-fasten)) | Count (5 by default), Fastens |
| 5 Button | One button where you click on a piece, anywhere inside it: on a tab, a lapel, a cuff. With **Fastens** on, click where its buttonhole goes next | Size (diameter, 1.8 cm by default), Fastens |
| 6 Lacing | Click an edge, then the edge on the other side: rings along both and one cord through them. The cord pulls the two edges together in the simulation | Eyelets (on each side, 4 by default), Pattern, Gap, Cord, Flat, Ends, Rings (see [Lacing](#lacing)) |
| 7 Hem | A free edge turned under and stitched. The edge is thicker in the Final Look | Width (2.5 cm by default), Turned Twice (the raw edge hidden), Stitch (distance of its row from the edge, 0: a blind hem) |
| 8 Binding | A strip of cloth folded over a free edge, stitched through | Width (8 mm by default) |
| 9 Piping | A covered cord along a free edge, or in the seam when the edge is sewn | Cord (diameter, 3 mm by default) |
| 0 Fur Edge | A strip of fur along the edge: the ruff of a hood, the cuffs of a parka. See [Fur Edge](#fur-edge) | Width (7 cm by default), Roll or Band, Hairs |

<figure class="demo">
  <img class="film" src="assets/gifs/trim-kind-elastic.gif" alt="Click an edge: it gathers on Play." loading="lazy" width="480">
  <figcaption>Elastic: click an edge, it gathers on Play.</figcaption>
</figure>

<figure class="demo">
  <img class="film" src="assets/gifs/trim-kind-buttons.gif" alt="Click an edge: a row of buttons." loading="lazy" width="480">
  <figcaption>Buttons: click an edge, a row of buttons.</figcaption>
</figure>

- **O** over a zip, buttons or a lacing on a seam opens or closes it; an open closure leaves the seam open in the simulation. One closure per seam.
- A zip on a seam has a **slider**, a handle drawn on the cloth and on the table. Drag it along the zip to open it as far as you like: the seam is held below the slider only, live while the simulation runs. One pull is one undo step.
- A **lacing** between two edges sewn to each other is the closure of that seam (a lace-up opening). Between two edges that are not sewn together it pulls them towards each other, like a corset lacing across a back. Esc forgets the first edge.
- **X** removes the trims from the edge under the mouse, or the button under it. Over a row of buttons that fastens, X removes its buttonholes and the buttons become decorative again.
- The settings in the bar keep changing the trim put on last.
- The pattern marks every button and eyelet, and gives the length of cord to cut (the runs through the rings, plus the bow, knots or cord lock).

Trims follow the edits of the piece: a corner added on the edge, a cut, a mirror.

An edge takes one finish: a hem, a binding or a piping. A hem or a binding goes on a free edge only; on a seam, use a [seam finish](#seam-finish). A seam takes one piping.

### Fur Edge

<figure class="demo">
  <img src="assets/img/fur-edge.png" alt="A sleeve with a band of rabbit fur at its cuff." loading="lazy" width="400">
  <figcaption>Fur Edge as a Band, in Rabbit fur, on a cuff (Final Look, Medium).</figcaption>
</figure>

A Fur Edge sews a strip of fur along an edge. Its hairs are the hairs of the fur fabric it is cut in (see [Furs](simulation.md#furs)), so they show in the Final Look only.

| Setting | Effect |
| --- | --- |
| Width | How wide the strip is, from 2 to 20 cm, before the hairs |
| Roll / Band | Roll: a round strip just over the edge, the hairs standing out all round it (a hood ruff). Band: a flat strip on the outside along the edge, the hairs lying across it, away from the piece (a cuff, a hem) |
| Hairs | Out: on the outside only. Front: the outside and the edge. All: all round |
| Fur | Which fur, in the Selection box with the Fur Edge selected (Coyote fur by default). The next Fur Edge takes the same one |

The strip thins to nothing at the ends of the edge, unless the next edge has a Fur Edge too: put one on each edge of a hood opening to go round it without a gap. A Fur Edge goes over a hem, a binding or a piping on the same edge.

### Buttons that fasten

By default buttons are decorative: they show on the cloth and on the pattern, and a row on a sewn edge closes that seam like a zip. Turn on **Fastens** in the bar (Button or Buttons) to make buttons that really hold the cloth with a buttonhole:

- **A row**: click the edge for the buttons, then the edge for the buttonholes (usually the other front). Each buttonhole sits in front of its own button, 1.2 cm in from its edge, so the two edges overlap like a placket once buttoned.
- **One button**: click where the button goes, then where its buttonhole goes, on another piece or further along the same one.
- Press **Esc** (or right-click) instead of the second click to keep the buttons decorative. With Fastens on, clicking a decorative button lets you pick its buttonhole.

In the simulation each button is pulled onto its buttonhole and held there firmly, with the buttonhole side on top. While the simulation plays, the cloth closes on its own.

- **Click a button** (or its buttonhole) to undo it, click again to do it up. One click is one undo step and the simulation doesn't restart.
- **Drag a button** into its buttonhole to do it up, or out of it to undo it. Dropping a single button somewhere else on the cloth moves its buttonhole there.
- In 3D a line joins each button to its buttonhole while they are apart: solid when the button is done up (the simulation is pulling it in), dashed when it's undone.
- **O** over either edge of a row undoes all its buttons, or does them all up.
- In 3D, a button that is done up sits on its buttonhole, on top of the cloth. When it's undone, it goes back to where it is sewn and the buttonhole shows as a slot.
- The pattern marks a drill hole for each button and a line for each buttonhole, with its length (button width + 3 mm).

### Lacing

<figure class="demo">
  <img class="film" src="assets/gifs/trim-kind-lacing.gif" alt="Click an edge, then the other: a lacing. Drag its ring to tighten it." loading="lazy" width="480">
  <figcaption>Lacing: click an edge, then the other. Drag the ring: tighten.</figcaption>
</figure>


A lacing is one cord through two rows of rings. In the simulation the cord slides through the rings: it pulls the two edges together until they are as far apart as the **Gap**, and it goes slack when they are closer. It never pushes them apart.

- **Select a lacing**: with the Trim tool, click its cord or one of its rings (it lights up in yellow). Its settings show in the bar and every change applies to it. A new lacing is selected as soon as it is made.
- **Tighten it**: in the 3D view a pull ring hangs under each lacing, like the two ends of the cord. Drag it down to pull the lacing tighter, up to let it out. The label shows the gap it is laced to and the gap on the cloth right now. While the simulation plays, the cloth follows at once. One pull is one undo step. You can also type the gap in the bar.
- **Shorten it**: the lacing selected shows a handle at each end, on its edge. Drag one along the edge to make the lacing shorter or longer, up to the whole edge. The eyelets close up over the new length and the other edge follows. One drag is one undo step.
- **O** over a lacing unlaces it (the rings stay), **X** removes it.

| Setting | What it does |
| --- | --- |
| Pattern | **Crossed** (corsets, boots, bodices; tied in a bow), **Ladder** (straight bars, the cord runs down under each side), **Zigzag** (one cord back and forth between rings set half a step apart: tensioners, shade sails, covers), **Spiral** (the cord wound round both edges: a sail laced to a mast, a tarp to a frame). Choosing a pattern also sets its usual rings, ends, cord and lace, which you can change afterwards |
| Gap | How far apart the cord holds the two edges once pulled |
| Lace | **Round Cord** (smooth), **Twisted** (a rope of three plies), **Braided** (like a shoelace), **Ribbon** (a flat satin ribbon lying on the cloth, its bow tied with two ears and a band round the middle) |
| Cord | Thickness of a round cord |
| Width | Width of a ribbon |
| Tips | Aglets on the free ends of a cord; on a ribbon, its ends cut in a swallowtail |
| Ends | **Bow**, **Knots** (a stopper knot at each end), **Cord Lock**, **Tucked** (out of sight) |
| Rings | **Eyelets** or bigger **Grommets** |

<figure class="still">
  <img src="assets/img/laces.png" alt="The back lacing of the Vest Dress as a braided lace, a twisted cord and a satin ribbon." loading="lazy">
  <figcaption>Braided, Twisted and Ribbon (Final Look, High).</figcaption>
</figure>

A new lacing between two edges sewn to each other is laced shut. Between two free edges it pulls them to 2 cm apart. Over edges that are sewn to other pieces (a decorative lacing across seams) it holds them where they are until you pull it.

### Buttons, eyelets and laces in 3D

<figure class="still">
  <img src="assets/img/hardware.png" alt="Silver buttons on the straps and lapels of the Vest Dress, and the lacing at its back." loading="lazy">
  <figcaption>Buttons put at points of the straps and lapels, and a lacing across the back (Vest Dress, rendered in Cycles).</figcaption>
</figure>

Buttons, eyelets and laces are not only marks: the object **Trims**, in the cloth collection, holds a domed metal button for each button, a metal ring for each eyelet or grommet, and the cord: taut over the cloth and straight across the gap, each crossing over the run under it, with its bow, knots or cord lock, and free ends that hang down and rest on the cloth and the body. It follows the cloth while the simulation plays, it renders, and it is exported with the [production mesh](mesh.md), sitting on the mesh while the mesh shows. It has the materials *BagaSew Metal*, *BagaSew Lace* and *BagaSew Thread* (the stitches of the Final Look, tinted from the fabric), and *BagaSew Zip* when there is a zip: change them as you like, they are kept. The object goes away by itself when the garment has no buttons or laces left.

### Models and materials

<figure markdown>
  <img src="assets/img/hardware-library.png" alt="The button models and the materials of the hardware library." loading="lazy">
  <figcaption>The hardware library: button and ring models, and their materials (all procedural).</figcaption>
</figure>

Pick a button, a row of buttons, a lacing or a zip in Edit Cloth: the **Selection** box shows its look on top, as two pictures. A click on a picture opens the library, with only what fits what is selected:

| | Models | Materials |
| --- | --- | --- |
| Buttons | Classic, Sewing 4-Hole, Shirt 2-Hole, Coat 4-Hole, Dome Shank, Crest Shank, Jeans Tack, Snap, Toggle | Metals (Polished Brass, Antique Brass, Nickel, Old Silver, Copper, Gunmetal, Matte Black), Dark and Light Horn, Mother of Pearl, Olive Wood, Corozo, Ink, Ivory and Black Resin |
| Lacing rings | Simple Eyelet, Eyelet, Grommet | The metals |
| Zip teeth and slider | Metal Teeth | The metals |

**Model's Own** keeps the material the model comes in. A sewing button gets its thread through the holes, crossed on four holes. **All Alike** (on by default) changes every button that looked like the selected one with it; turn it off to change this one alone.

The materials are made of nodes only, with no image. Each part has its own grain (no two horn buttons are the same), read from the attribute *bs_local* of the Trims object. Each one is a material of its own (*BagaSew Dark Horn*, ...), so you can open it and change it. The models follow the **Quality** of the Final Look: Draft, Medium or High.
