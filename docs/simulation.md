# Simulation & fabrics

## Play

Press **Space** or the Play button at the bottom of the 3D view. Sewn edges pull together and the cloth settles on the body. Editing goes on while it plays.

- Gravity is real: cloth that nothing holds falls, loose cloth hangs. A piece that is not sewn to anything and has nothing to rest on falls off; it is then put back where it was and stays still, with a note in the panel.
- **Reset** puts every piece back where it was drawn.
- The simulation is only rebuilt (about a second) when the cloth itself changes: an outline, a seam, a fabric. Moving a piece on the table, a pin, a print, Reset, or Ctrl+Z back to the same cloth let it run on.

The live simulation is a positioning aid, not a fit study. To run in real time, its cloth is softer in stretch and stiffer in bending than the real fabric; the differences between fabrics are kept. The [fit maps](fit-map.md) use the real stiffness.

Play needs the simulation libraries ([Install](index.md#simulation-libraries)).

## Pull Cloth and pins

<figure class="demo">
  <img class="film" src="assets/gifs/pull.gif" alt="Drag the cloth: it follows. Shift+click: pin. Click a pin: remove." loading="lazy" width="480">
  <figcaption>Drag the cloth: it follows. Shift+click: pin. Click a pin: remove.</figcaption>
</figure>

**Pull Cloth (Q)**, 3D view only. Drag the cloth and it follows the mouse while the simulation runs (Play starts by itself). When the mouse is over the body or over another piece, the cloth you hold slides on that surface, just above it. Hold **Ctrl** to drag freely, in a plane facing the view. Over empty space it also moves in that plane, at the depth where it left the surface.

| Key or gesture | Action |
| --- | --- |
| Drag the cloth | Pull it, along the surface under the mouse |
| Ctrl while dragging | Drag freely, without following the surface |
| Shift when you let go, or Shift+click the cloth | Leave a pin: the cloth stays held there |
| Drag a pin | Move it |
| Click a pin | Remove it |
| X / Remove Pins (bar) | Remove every pin |

A pin is drawn as a ring around a red dot, with a thread to the cloth it holds. Pins are saved in the file and follow Ctrl+Z. Neither a pull nor a pin restarts the simulation. With any other tool, **Alt + drag** on the cloth pulls it too.

## Fabrics

The **Fabric** list (Garment box) is a library of 33 cloths, each with its weight, its stretch across and along the grain, its shear and bending rigidity. The values are typical ones from the published Kawabata (KES-F) ranges, not measurements of one bolt of cloth. The panel shows the numbers of the chosen fabric.

| Group | Fabrics |
| --- | --- |
| Generic | Woven, Stretch woven, Knit jersey, Knit spandex, Non-stretch sheet |
| Wovens | Cotton lawn / voile, Cotton poplin, Muslin / calico, Linen, Denim 12 oz, Stretch denim, Canvas, Wool suiting, Wool coating / melton, Silk chiffon, Silk satin / charmeuse, Crepe de chine, Lining (taffeta), Organza, Tulle, Velvet |
| Knits | Cotton jersey, Interlock, Rib knit, Sweatshirt fleece, Lycra / swim jersey |
| Sheets | Garment leather, Felt |
| Technical | Ripstop nylon (coated), Ripstop polyester (kite), Dacron sailcloth, TPU-coated nylon, PVC-coated polyester |

The fabric sets how heavy, stretchy and stiff the cloth is in the simulation, and how the pattern is flattened: a knit is cut with negative ease.

### My fabric (measured)

Pick **My fabric** to enter a cloth you have at hand:

| Setting | How to measure |
| --- | --- |
| Family | Woven, Stretch Woven, Knit, 4-Way Stretch or Sheet: how the pattern is flattened |
| Weight (g/m²) | Weigh a 10 × 10 cm square in grams and multiply by 100 |
| Stretch Across / Along (%) | How much a strip gets longer under a firm pull (about 500 g per cm of width) |
| Overhang Across / Along | Slide a strip over a table edge until its tip hangs 41.5° below the table: the length that hangs over. Bending rigidity is computed from it (cantilever test) |
| Shear Rigidity | Resistance to trellising, N/m per radian: about 15 for a fluid cloth, 60 for shirting, 200 for denim |

### A fabric per piece

**Fabric** in the Selection box cuts that piece in another cloth (a lining, a contrast, an interfaced piece). It is printed on the piece.

## Fabric Direction (W)

<figure class="demo">
  <img class="film" src="assets/gifs/grain.gif" alt="Drag on a piece: its fabric turns, the cloth stays." loading="lazy" width="480">
  <figcaption>Drag on a piece: its fabric turns, the cloth stays. Ctrl: 15° steps.</figcaption>
</figure>

Drag on a piece in the 3D view to turn its fabric: the grain arrow and the print turn on the cloth as the mouse goes round, the cloth itself does not move. On the table the piece turns the other way, as a pattern piece turned on the fabric.

| Key or gesture | Action |
| --- | --- |
| Drag on a piece | Turn its fabric |
| Ctrl | Steps of 15° |
| Type a number | Angle in degrees |
| Left / Right arrow | Quarter turn (Shift: 5°) |

On every flat piece, the lengthwise grain points up the table (+Y).

## Ease, Off the Body, Tighter / Looser

- **Ease** (Garment box and Draw Piece bar, 0 by default): room between the body and the pieces drawn next. They are cut from the body grown by this much, so they are bigger than the body, start that far off it, and hang loose under Play.
- **Off the Body** (Draw Piece bar): how far from the body a new piece is placed.
- **Tighter / Looser**: the whole garment (Garment box) or one piece (Selection box) 2 % smaller or bigger all round.

## Hold Shape

**Hold Shape** (Selection box, 3D view): the piece keeps the shape it was drawn in while the cloth is simulated, like a piece that is interfaced, boned or moulded. Each point of its cloth is pulled back to where it was drawn, and that place moves with the body when the body moves (a pose, a frame of the animation). It is on for a [Shell](draw.md#shell) and works on any piece: a collar that stands, a cuff, a brim, a basket. Other pieces can be sewn to it and hang from it.

**Firmness** sets how much the piece gives under its own weight:

| Firmness | The piece gives |
| --- | --- |
| 100 % | about 0.2 mm |
| 60 % (default) | about 1.5 mm |
| 30 % | about 7 mm |

What is sewn to it pulls it out of shape about as much more as it weighs more. Changing Firmness does not restart the simulation; turning Hold Shape on or off does. Ctrl+Z keeps it, and pieces cut from a piece that holds its shape hold theirs too.

## Cloth Collision

**Cloth Collision** (Garment box, off by default): the cloth does not go through itself, so folds and layers lie on each other. The simulation runs about half as slow again.
