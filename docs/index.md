# BagaSew

Draw the pieces of a garment straight on a 3D body, sew their edges together, press Play and watch the cloth settle. Every piece also lies flat on a table in the UV Editor, and that flat shape is the sewing pattern you print.

**0.1 · early version · Blender 4.2+ (developed on Blender 5.3)**

<figure class="still">
  <img src="assets/img/garments.png" alt="The five basic garments drafted on the avatar, before and after the simulation." loading="lazy">
  <figcaption>The five basic garments, drafted to the avatar (top) and after Play (bottom).</figcaption>
</figure>

## Install

BagaSew is a Blender extension.

1. Drag the BagaSew **ZIP** from your file browser into Blender and confirm. You can also use **Edit > Preferences > Get Extensions > menu (top right) > Install from Disk…**. Do not unzip the file.
2. Enable **BagaSew** if Blender asks.
3. Open the 3D Viewport sidebar with **N** and pick the **BagaSew** tab.

### Simulation libraries

The cloth simulation runs on NVIDIA Warp and Newton. They are too large to ship in the ZIP (about 430 MB), so the panel offers to download them:

1. In **Edit > Preferences > System**, allow **Online Access**.
2. In the BagaSew panel, click **Install Simulation Libraries**. The panel shows the progress; the libraries go into the add-on's own user folder.

Until the libraries are installed, the panel says *Needs NVIDIA Warp + Newton*. Drawing, sewing and exporting patterns work without them; Play needs them.

## Your first garment

1. Select the mesh to dress (for a character in several meshes, select them all: see [Your own character](character.md)). No mesh? Click **Woman** or **Man** in the panel to add an [avatar](avatar.md).
2. Optional: click **BagaSew Workspace**. It gives you a 3D view on the left and a UV Editor on the right. The UV Editor is the table where the flat pieces lie (1 unit = 1 m).
3. Pick a **Fabric**, then click **Add Cloth**. This starts [Edit Cloth](edit-cloth.md), the editing mode, with its toolbar on the left of the view.
4. With **Draw Piece** (D), click points on the body and double-click to close the outline. Draw a second piece next to the first one.
5. With **Sew** (S), click an edge of the first piece, then the matching edge of the second.
6. Press **Space** (or the Play button at the bottom of the view). The seam pulls together and the cloth settles on the body.
7. When the shape is right, export the pattern from the **Pattern** box in the UV Editor's sidebar ([Cutting layout & export](pattern.md)).

<figure class="demo">
  <img class="film" src="assets/gifs/draw.gif" alt="Click points on the body, double-click to close the piece." loading="lazy" width="480">
  <figcaption>Draw Piece: click points on the body, double-click to close the piece.</figcaption>
</figure>

<figure class="demo">
  <img class="film" src="assets/gifs/sew.gif" alt="Click an edge, then its pair." loading="lazy" width="480">
  <figcaption>Sew: click an edge, then its pair.</figcaption>
</figure>

<figure class="demo">
  <img src="assets/gifs/garment-dress.gif" alt="A dress drafted to the avatar, then Play." loading="lazy" width="560">
  <figcaption>A dress drafted to the avatar, then Play.</figcaption>
</figure>

Faster still: the **Garments** box drafts a T-shirt, skirt, trousers, dress or hoodie to the body's measurements in one click, on the avatar ([Avatar & garments](avatar.md)) or on [your own character](character.md).

## What BagaSew does not touch

The body mesh is never modified. Pieces are new mesh objects in the *BagaSew Cloth* collection. Every action inside Edit Cloth can be undone with **Ctrl+Z**.

## Pages

[Avatar & garments](avatar.md) · [Your own character](character.md) · [Edit Cloth](edit-cloth.md) · [Draw pieces](draw.md) · [Shape pieces](edit.md) · [Sew & trims](sew.md) · [Simulation & fabrics](simulation.md) · [Fit map](fit-map.md) · [Cutting layout & export](pattern.md) · [Sizes & prints](sizes-prints.md) · [Inflatables & sails](inflatables.md) · [Shortcuts](shortcuts.md) · [Limits](limits.md)

Each tool page has short films of the tool in use. They are the same films BagaSew plays when the mouse rests on a tool of the toolbar.
