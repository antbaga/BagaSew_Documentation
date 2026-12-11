# Edit Cloth

Edit Cloth is the one editing mode of BagaSew. Every tool lives in it. Start it with **Add Cloth** (first time, with the mesh to dress selected) or **Edit Cloth** in the panel. **Right click** leaves the mode.

## The two editors

The 3D view shows the cloth on the body. The UV Editor is the **table**: every piece lies there flat, as it will be cut (1 unit = 1 m, grid of 5 mm). **BagaSew Workspace** in the panel sets up both side by side, with the 3D view taking the left two thirds of the window.

Most tools work in both editors: draw, edit, sew or cut on the body or on the table, and the other view follows. Each editor's toolbar only shows the tools that work there: **Arrange** is only on the table, **Pull Cloth** and **Place** only in the 3D view.

The sidebar and the other editors keep working while the mode runs.

## Toolbar and tool cards

The toolbar sits on the left of each editor. Click a tool or press its key (see [Shortcuts](shortcuts.md)). Rest the mouse on a tool to read what it does; after a moment a card opens and plays a short film of the tool.

## The tool bar

The bar at the top of the view shows the tool in hand, its settings and, under them, what the mouse and keys do.

<figure class="still">
  <img src="assets/img/tool-bar.png" alt="The bar of Draw Piece, Trim and Arrange." loading="lazy">
  <figcaption>The bar for Draw Piece, Trim and Arrange.</figcaption>
</figure>

To change a number in the bar, drag it sideways (Shift: finer, Ctrl: round steps), or click it, type a value (centimetres or percent) and press Enter.

## Play, fit map and assembly

The buttons at the bottom of the 3D view:

| Button | Key | Action |
| --- | --- | --- |
| Play / Stop | Space | Run or stop the [simulation](simulation.md) |
| Reset | | Put every piece back where it was drawn |
| Fit map | T | Colour the cloth by how it fits ([Fit map](fit-map.md)); Shift+T shows the next map |
| Assembly | | Plays the assembly: flat pieces to sewn garment |
| Assets | Shift+A | Open the [asset shelf](assets.md): drag fabrics, buttons, trims, garments and studio lights onto the cloth |
| Assembly slider | | Drag from 0 % (every piece flat, apart from the body, with the threads of its seams) to 100 % (the garment as it is) |

<figure class="demo">
  <img src="assets/gifs/assembly.gif" alt="Assembly from 0 to 100 %: each flat piece travels to its place, threads show the seams." loading="lazy" width="560">
  <figcaption>Assembly from 0 to 100 %: each flat piece travels to its place, threads show the seams.</figcaption>
</figure>

<figure class="still">
  <img src="assets/img/assembly.png" alt="The assembly slider at 0 % and at 50 %." loading="lazy">
  <figcaption>The assembly button and slider at the bottom of the 3D view.</figcaption>
</figure>

The assembly is only a picture. The cloth is hidden while it shows and nothing changes in the cloth or the simulation. A click in the view, Play or leaving Edit Cloth ends it.

## Pulling the cloth with any tool

In the 3D view, **Alt + drag** on the cloth pulls it with whatever tool is in hand (except Pull Cloth itself, which does this without Alt). See [Pull Cloth](simulation.md#pull-cloth-and-pins).

## Undo

**Ctrl+Z** and **Ctrl+Shift+Z** undo and redo every action while the mode runs, including changes made in the sidebar. During a gesture (drawing an outline, for example), Ctrl+Z takes back the last point.

## The panel

The panel keeps Edit Cloth and the state of the garment (pieces, seams, messages) at the top. The rest is in boxes that open on a click of their name, closed to start with:

| Box | Contents |
| --- | --- |
| Avatar, Garments | Only with an avatar as the body ([Avatar & garments](avatar.md)) |
| Garment | Body, Wearer or Target Shape, Fabric, Particle Distance, Cloth Collision, Ease, Tighter / Looser, cloth colour |
| Selection | What is selected. A piece (the last one clicked): its fabric as a picture on top, then name, layer, chamber, print, Tighter / Looser, Mirror Piece, Unfold. A button, a row of buttons, a lacing or a zip picked in Edit Cloth: its Model and Material from the [hardware library](sew.md#models-and-materials), then its own settings |
| Print | An image printed on the cloth ([Sizes & prints](sizes-prints.md)) |
| Sizes | Proportional grading ([Sizes & prints](sizes-prints.md)) |
| Cutting Layout | UV Editor only ([Cutting layout & export](pattern.md)) |
| Pattern | UV Editor only: names, allowances, preview and export |

**Particle Distance** is the size of the cloth triangles (2 cm by default): smaller is finer and slower. The cloth colour is *One Colour* (with a colour swatch) or *Per Piece*.

At the bottom: **Unsew All** and **Delete All Pieces**.
