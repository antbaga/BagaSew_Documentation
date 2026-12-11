# Mesh for production

The cloth you simulate is made of small triangles: good for the simulation, not for a character artist. The **Mesh** box turns the garment into one clean mesh, ready for texturing, baking, rigging or a game engine. It is in the BagaSew panel of the **3D view**.

<figure class="still">
  <img src="assets/img/mesh-low-high.png" alt="The hoodie as a quad mesh, and its smooth high-poly." loading="lazy">
  <figcaption>The hoodie as a mesh (left) and its high-poly for baking (right).</figcaption>
</figure>

## Make Mesh

1. Press Play until the seams are closed, then stop.
2. Open the **Mesh** box and click **Make Mesh**.

The mesh is a new object in the **BagaSew Mesh** collection. It shows in place of the cloth; the same button, now **Back to the Cloth**, brings the cloth back. The cloth and the body are never changed, and starting Edit Cloth or Play goes back to the cloth by itself.

| Setting | What it does |
| --- | --- |
| Quad Size | Size of the quads. Smaller: a denser mesh |
| From Fabric | Each piece as thick as its fabric (on by default): about 0.2 mm for a satin, 0.75 mm for a denim, 2.4 mm for a wool coating. A hem or a binding makes its edge thicker |
| Thickness | With From Fabric off: one thickness for the whole garment, a Solidify modifier that grows outwards from the body. 0: a single sheet |
| High-Poly for Baking | Adds a second, smooth and dense object: `<name>_high` next to `<name>_low` |
| Subdivisions | Levels of the Subdivision modifier of the high-poly |

The name is the **Pattern** name of the Pattern box, or *Garment*. The box shows the number of quads and triangles and how many seams were welded.

While the mesh shows, changing a setting makes it again. **Update** makes it again from the cloth as it is now, after an edit or more simulation, in the same object: your materials, modifiers and anything else you put on the object are kept.

## What the mesh is made of

<figure class="still">
  <img src="assets/img/mesh-quads.png" alt="The six pieces of the hoodie, flat, as quads." loading="lazy">
  <figcaption>Each piece is meshed from its flat pattern. The few triangles are in red.</figcaption>
</figure>

- **Square quads along the grain** inside each piece.
- **One row of quads along the outline**: a clean loop along every seam and hem, with one quad in each corner.
- A narrow band between the two, where the few triangles are.
- **Seams are welded**: the two edges of a seam get the same number of quads, so the garment is one mesh. A seam the simulation has not closed yet, or an open zip, keeps its two edges; the box tells you how many are still open.
- Buttons, eyelets, laces, zips and the threads of the stitches ([Trim](sew.md#trim-b)) are in their own object, *Trims*. While the mesh shows they sit on its surface, and **Export** writes them with the mesh.
- Fold lines and topstitches drawn with **Line** run along edges of the mesh. They are marked by the edge attributes `fold` and `topstitch`, so you can select them or lay stitches along them. Fold lines are already creased.

## UV maps

<figure class="still">
  <img src="assets/img/mesh-uv.png" alt="The pieces of the hoodie packed in the UV square." loading="lazy" style="max-width:520px">
  <figcaption>UVMap: the pieces upright along the grain, all at the same scale.</figcaption>
</figure>

The UVs are the flat pattern itself, so they are not stretched and they are upright along the grain.

| UV map | What it is for |
| --- | --- |
| UVMap | The pieces packed in the 0–1 square, all at the same scale (one texel density on the whole garment). For baking and painting |
| Fabric (1 m) | The table of the UV Editor in metres: 1 unit is 1 m. For fabric textures that tile at their real size |
| Print | Only when the garment has a [print](sizes-prints.md) |

The outlines of the pieces are UV seams. Each fabric has its own material slot, and the face attribute `piece` tells the pieces apart.

## A character with a rig

When the [body](character.md) has an armature, the mesh is skinned to it: it takes the skin weights of the body where it is nearest (four bones per vertex at most), gets an Armature modifier on the same rig and becomes a child of it. The box then says *skinned to* and the name of the rig.

You can make the mesh on a posed character: it is taken back to the rest pose of the rig, so that in the current pose it sits exactly where the cloth is.

## Export

**Export** writes the mesh, and its high-poly when there is one, with thickness and subdivision applied.

| Format | Notes |
| --- | --- |
| glTF (.glb) | Game engines and the web. A skinned mesh is exported with its rig |
| FBX (.fbx) | Game engines and other 3D software. A skinned mesh is exported with its rig |
| OBJ (.obj) | Sculpting and texturing software |
| USD (.usdc) | Pipelines built on USD. The hairs of furs go too, as curves |

The mesh is a normal Blender object, so you can also export it with Blender's own exporters.

## Final Look and details

<figure class="still">
  <img src="assets/img/details-before-after.png" alt="The Vest Dress before and after: seams, topstitches, hems, bindings, piping and a zip." loading="lazy">
  <figcaption>Top: the Final Look without details. Bottom: with its details (High).</figcaption>
</figure>

**Final Look** (Display box) shows the garment as this mesh, with its fabrics and its trims. **Quality** sets how much detail it gets:

| Quality | What shows |
| --- | --- |
| Draft | The mesh and its thickness only. Fast |
| Medium | The details below, a stitch about 3 mm long |
| High | Finer details, rounder threads and hardware |

The details are made from the flat pattern, so they sit exactly where the pattern says:

- **Seams**: the seam line, a slight groove, the allowances pressed under the cloth, a little puckering along the stitches. Each [seam finish](sew.md#seam-finish) has its own look.
- **Stitches**: every topstitch, hem stitch and stitch line is a row of real threads in the *Trims* object, sunk into small holes in the cloth.
- **Hems, bindings, piping** ([Trim](sew.md#trim-b)): the turned edge, its band and its stitch; the strip over the edge; the covered cord.
- **Zips**: two rows of metal teeth hooked into each other, the tape, the slider where you left it, its pull, the stops.
- **Furs**: the hairs of a [fur fabric](simulation.md#furs) and of a [Fur Edge](sew.md#fur-edge), as curves: none in the viewport at Draft, one in five at Medium, all at High. A render always has them all.

<figure class="still">
  <img src="assets/img/zip.png" alt="A metal zip on the fly of the shorts, its slider and pull." loading="lazy" width="480">
  <figcaption>A zip in the Final Look (High).</figcaption>
</figure>
- **Fold lines**: a sharp crease.

The mesh gets a *Subdivision* and a *Displace* modifier (the relief of seams and hems, image *BagaSew Relief*) before its thickness, and the fabric material reads a finer image, *BagaSew Detail*, for the stitches. Both images are packed in the .blend. They are made again only when the pattern, the seams or the trims change. **Export** writes the mesh without them.

### Fine Settle

**Fine Settle** (under Final Look) simulates the cloth again with smaller triangles, then shows the Final Look. Smaller triangles bend like the real fabric, so the folds and wrinkles come out finer. The cloth keeps its place; it runs 90 frames, and the status line shows how far it is. **Particle Distance** goes down to 10 mm (Medium) or 7 mm (High) and stays there: set it back for fast editing. The difference is clear on soft fabrics and small on stiff ones (a wool coating).

### Studio Light

<figure class="still">
  <img src="assets/img/studio-lights.png" alt="The ten studio lights, each on a draped satin with a mirror ball showing where the lights are." loading="lazy">
  <figcaption>The ten studio lights. The mirror ball shows where the lights are.</figcaption>
</figure>

**Studio Light** (Display box) lights the scene with a real photo studio: click the picture to pick one of ten. They are HDRIs from [Poly Haven](https://polyhaven.com) (CC0), shipped with the add-on, so they work offline.

- Picking one makes the World *BagaSew Studio* the scene's World. Your own World is kept: **Own World** gives it back.
- **Material Preview** and **Rendered** then use the scene's World instead of Blender's studio lights (the *World* option of the shading popover is turned on for you). Solid shading does not show it.
- **Strength** sets how bright it is, **Turn** turns the studio around the garment.
- Nothing in your scene is changed but the World. The images are 2K.

## Good to know

- The mesh keeps 3 mm off the body: points that are in the body are lifted off it, by 8 mm at most. Where the cloth is deeper in the body than that, or squeezed under an arm, fix it on the cloth (more ease, a few more seconds of Play) and click **Update**.
- With thickness, the inside of the cloth shares the UVs of the outside.
- A very narrow piece may get no row of quads along its outline.
