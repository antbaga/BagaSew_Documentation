# Your own character

Any mesh can be the body: a sculpt, a stylised character, a game model. BagaSew never changes it. It reads the character as it is shown (modifiers, shape keys, the pose its armature gives it) and builds what the cloth needs next to it.

## Take a character as the body

1. Select every mesh the character is made of: body, head, hair, anything the cloth should lie on.
2. Open the sidebar (N) > **BagaSew**. The panel names the meshes and the rig it found.
3. Press **Add Cloth**.

The selected meshes are taken together as one body. From there everything works as on the avatar: draw pieces on it, sew, press Play.

What happens behind:

| Your character | What the cloth gets |
| --- | --- |
| Several meshes | One closed skin made from all of them |
| Holes (an open neck, eye sockets, the end of a sleeve) | Filled for the cloth. The open side of a dome or a sail is left open |
| A heavy sculpt | A light, clean skin made from it for the simulation |
| One light closed mesh | Used as it is |

To change what the body is made of later, select the meshes and click the arrow button next to the body name in the **Body** box.

## The Body box

For a character, the **Body** box shows how it was read:

| Line | Meaning |
| --- | --- |
| Height | Full height of the character |
| Bust / Waist / Hips | Girths as a tape measure reads them, measured on the mesh |
| Joints from *rig name* | The joints were read on the armature |
| Joints found on the shape | No usable armature: the joints were found on the mesh itself |
| Rest Pose / Posed | Shows the character in the rest position of its armature, or in its pose (this is the armature's own Rest Position switch) |
| Cloth Follows the Body | On by default, see below |

The armature is read by the names of its bones. Rigify, Mixamo, Unreal, MakeHuman / MPFB, VRM, Daz and Character Creator names are recognised. Without an armature, or with bones named another way, the joints are found on the shape of the mesh. For that the character has to stand upright in an A or a T pose, arms away from the body.

## Landmarks: put a joint right

On a stylised body (a big head, short legs, very wide shoulders) a joint or a level can be read in the wrong place. The **Landmarks** tool shows what was read and lets you move it. It is in the toolbar of Edit Cloth when the body is a character (key **J**), and the **Body** box has an **Adjust Landmarks** button that opens it.

<figure class="demo">
  <img src="assets/gifs/landmark.gif" alt="A shoulder joint is dragged and its twin follows, then the waist ring is dragged up." loading="lazy" width="480">
  <figcaption>A shoulder is dragged, its twin follows. Then the waist level is moved up.</figcaption>
</figure>

| Action | Result |
| --- | --- |
| Drag a joint | It moves in the plane of the view. The same joint on the other side moves the mirror way |
| Ctrl while dragging | Only that side moves |
| Drag a ring | Moves the bust, waist or hips level up or down. The label shows the girth read there |
| X on a joint or a ring | Back to where it was found (with its twin; Ctrl+X: that one only) |
| **All as Found** in the bar | Everything back to where it was found |
| RMB or Esc while dragging | Gives the drag up |

Joints and levels placed by hand are shown in orange, and the Body box says *Joints placed by hand*. The measures of the Body box follow at once. Garments drafted after that go by the new landmarks; garments already drafted are not redrawn.

Landmarks are set for the pose the character stands in when you place them. Place them in the pose you dress it in (the rest pose).

## Garments on a character

Once the character is read, the **Garments** box drafts the basic garments on it exactly as on the avatar: T-shirt, skirt, trousers, dress, hoodie, cut to its own measurements.

<figure class="demo">
  <img src="assets/gifs/character-garments.gif" alt="A rigged character made of two meshes gets a T-shirt and trousers, then Play closes the seams." loading="lazy" width="560">
  <figcaption>A rigged character in two meshes (body and head): T-shirt and trousers drafted to it, then Play.</figcaption>
</figure>

- Draft in the rest pose (A or T pose). With the arms along the body the garments are not drafted: click **Rest Pose** first.
- A character that is turned, or much smaller or larger than a person, gets its garments where it stands and at its size.
- The drafted pieces are ordinary pieces: every tool edits them.

## The cloth rides the rig

When the body moves but keeps the same vertices, the cloth goes along with the skin under it. That covers a pose of the armature, a frame of an animation, a shape key, and the measurements of the avatar.

<figure class="demo">
  <img src="assets/gifs/character-rig.gif" alt="The armature is posed and the garment follows, then comes back with the rest pose." loading="lazy" width="560">
  <figcaption>The armature is posed while the simulation runs: the garment follows, then comes back with the rest pose.</figcaption>
</figure>

- Every piece follows, and so do the place it was drawn at (what **Reset** goes back to) and its pins.
- Back in the first pose, the cloth is back exactly where it was.
- With **Play** on, the cloth settles again in the new pose. The simulation is not rebuilt when the pose changes.
- Turn **Cloth Follows the Body** off to move the body without the cloth.

A typical session: fit the garment in the rest pose, then pose the character or scrub the timeline and let Play settle the cloth.

## Limits

- The joints found on the shape are an estimate. Very unusual proportions can fool it; an armature with standard bone names is read exactly, and the Landmarks tool puts a wrong joint right.
- The basic garments are drafted for a body with two arms and two legs standing upright.
- When the mesh itself is edited (vertices added or removed), the cloth does not follow that change.
