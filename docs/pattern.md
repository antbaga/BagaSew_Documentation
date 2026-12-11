# Cutting layout & export

These boxes are in the BagaSew panel of the **UV Editor**. The table is the fabric: its width runs along X from 0, its length along Y, with the grain along Y.

## Arrange (G)

<figure class="demo">
  <img class="film" src="assets/gifs/arrange.gif" alt="Drag pieces on the fabric. Left / Right: turn 90." loading="lazy" width="480">
  <figcaption>Drag pieces on the fabric. Left / Right: turn 90°.</figcaption>
</figure>

Table only. Drag a piece, or one of its copies, on the fabric.

| Key or gesture | Action |
| --- | --- |
| Drag a piece | Move it on the fabric |
| Left / Right arrow | Turn it a quarter (Shift: 5°). The grain of the piece changes; the cloth on the body does not move |
| F on a straight free edge | Put the piece **on the fold**: drawn open on the fabric, no allowance on that edge |

## How each piece is cut

Click a piece, then in the **Cutting Layout** box:

| Setting | What it does |
| --- | --- |
| Name | Printed on the piece (Selection box) |
| Cut | How many times the piece is cut |
| Mirrored Pairs | Every other copy is cut mirrored: a left and a right |
| Note | Printed on the piece: interfacing, lining, a reminder |
| Turn Left / Turn Right | Quarter turn on the fabric |

## Pack on Fabric

<figure class="still">
  <img src="assets/img/cutting-layout.png" alt="Pieces packed on a 140 cm fabric, 65 % used." loading="lazy">
  <figcaption>Pieces and their copies on a 140 cm fabric.</figcaption>
</figure>

<figure class="demo">
  <img class="film" src="assets/gifs/pack.gif" alt="Pack on Fabric: all pieces laid on the fabric in the shortest length." loading="lazy" width="480">
  <figcaption>Pack on Fabric: all pieces laid on the fabric, in the shortest length it finds.</figcaption>
</figure>

**Pack on Fabric** nests every copy inside **Fabric Width**, at least **Gap** apart, with the grain kept: pieces are only moved, or turned upside down unless **With Nap** is on. It uses the real outlines, so a curve fits into another curve and a small piece goes into the hollow of a bigger one.

The search runs for **Search Time** (12 s by default) with a progress bar, and the best layout so far is drawn in yellow on the table. **Esc** stops it and keeps that layout. The length of fabric needed and the share of fabric used are shown on the table, in the panel and in the export, next to the length of the plain layout in rows it started from.

**Show Fabric** draws the fabric on the table with every copy to cut.

## Pattern preview

**Preview in UV Editor** (Pattern box) shows, in place of the table, the pattern exactly as it will be exported: cut lines with their allowances, sewing lines, notches, grain lines, names, and for a tiled PDF the sheets with their page numbers (a sheet with nothing printed on it is grey). The table is not edited while the preview shows. **Back to the Table** ends it.

<figure class="still">
  <img src="assets/img/pattern-preview.png" alt="Pattern preview tiled on A4 sheets." loading="lazy" style="max-width:640px">
  <figcaption>The preview of a tiled A4 PDF: 12 sheets, with cover and cutting plan.</figcaption>
</figure>

While the preview shows, the UV Editor header has Export, the sheet, Tiled and the page size.

## Export Pattern

| Setting | What it does |
| --- | --- |
| Pattern / Size | Printed on every piece |
| Seam Allowance | Added outside sewn edges (1 cm by default) |
| Hem Allowance | Added outside free edges (2 cm by default) |
| Sheet | *Pattern Pieces*: every piece once, packed to save paper. *Cutting Layout*: every copy where it lies on the fabric, to plot at full size. *Graded Nest*: every piece once with the cut line of every size ([Sizes](sizes-prints.md#sizes)) |
| Tile for Home Printing | Splits the pattern over pages, with Page (A4, US Letter, A3, A0), Tile Overlap and Page Margin |

Formats: **SVG**, or **PDF** at true scale. The PDF ends with a cutting plan: list of pieces, fabric width and length needed, and a small drawing of the layout.

<figure class="still">
  <img src="assets/img/pattern-sheet.png" alt="Exported pattern pieces with allowances, grain lines and notches." loading="lazy">
  <figcaption>Exported pieces: cut line, dashed sewing line, grain line, notches, name and size.</figcaption>
</figure>

What is on each piece:

- Its number, name, "Cut 2 (mirrored pair)" or "Cut 1 on fold", fabric, size and note. A fold edge gets the bracket with two arrows.
- Sewn edges get the seam allowance, matching notches and a letter per seam. Notches sit at the same place on both sides of a seam, placed so pieces cannot be sewn upside down.
- Free edges get the hem allowance; holes are cut lines.
- Darts are drawn with their legs and point; fold lines, topstitches and guides with their own dashes; pocket placements with the pocket's name; elastic lengths and button marks.
- Edges sewn to a shorter edge say "GATHER to" with the length.
