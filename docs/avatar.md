# Avatar & garments

## Add an avatar

With nothing to dress, the panel offers **Woman** and **Man**. The avatar is added, selected and taken as the body to dress.

<figure class="still">
  <img src="assets/img/avatars.png" alt="Three avatars with different measurements and arm poses." loading="lazy">
  <figcaption>Three avatars: default woman, a heavier body in a T pose, default man.</figcaption>
</figure>

<figure class="demo">
  <img src="assets/gifs/avatar.gif" alt="Height, weight, arm pose and gender changed in the Body box." loading="lazy" width="560">
  <figcaption>Height, weight, arm pose and gender changed in the Body box.</figcaption>
</figure>

The **Body** box of the panel sets the avatar by its measurements:

| Setting | What it does |
| --- | --- |
| Gender | 0 is a woman, 1 a man; values in between blend the two |
| Height | Full height |
| Bust / Waist / Hips | Girths as a tape measure reads them: chest at its fullest, waist at its narrowest, hips at their fullest |
| Natural Girths | Puts back the bust, waist and hips that go with the height, weight and gender |
| Weight, Muscle, Cup, Underbust, Shoulders, Back Length, Waist to Hip, Arm Length, Leg Length, Upper Arm, Thigh, Calf, Neck | Sliders from -1 to 1 |
| Arms | Angle of the arms from the body: 90 is a T pose, 40 an A pose |
| Legs | Angle of each leg from upright |

The girths are solved on the mesh to about a millimetre. When a girth cannot be reached with the other settings, the girth actually reached is shown next to it with a warning icon.

You can change the measurements at any time, also while Edit Cloth runs: the surface the pieces are drawn on and the body of the simulation follow.

The mesh, its shapes and its skin weights come from MakeHuman / MPFB, released as CC0.

## Garments

The **Garments** box drafts a basic garment in one click, on the avatar or on [your own character](character.md):

| Garment | Pieces |
| --- | --- |
| T-shirt | Front, back, two short sleeves |
| Skirt | Front and back, flared, to the knee |
| Trousers | Two fronts, two backs, straight legs, waist darts |
| Dress | Sleeveless, shaped at the waist, to the knee |
| Hoodie | Loose body, long sleeves, a hood |
| Vest Dress | Fitted and sleeveless, princess seams, tall stand collar, lapels, three buttoned straps across the front, the front open from under them, a full flared skirt, a lacing at the back |

The garment is drafted to the body's measurements: widths from its girths plus ease, lengths from its body levels, sleeve caps as long as the armholes. The flat pieces are placed around the body where they belong (long sleeves rolled around the arms, the trouser crotch folded between the legs) and already sewn. Press **Play** to close the seams.

In the operator panel (bottom left, right after the click):

| Setting | What it does |
| --- | --- |
| Ease | Room around the body, on the whole girth. -1 uses the usual ease of that garment |
| Length | Length of the garment. 0 uses its usual length on this body |

The drafted pieces are ordinary pieces: every tool edits them.

<div class="gifgrid">
<figure class="demo">
  <img src="assets/gifs/garment-tshirt.gif" alt="T-shirt: drafted and sewn, then Play." loading="lazy" width="560">
  <figcaption>T-shirt: drafted and sewn, then Play.</figcaption>
</figure>

<figure class="demo">
  <img src="assets/gifs/garment-skirt.gif" alt="Skirt." loading="lazy" width="560">
  <figcaption>Skirt.</figcaption>
</figure>

<figure class="demo">
  <img src="assets/gifs/garment-trousers.gif" alt="Trousers: the crotch is folded between the legs before Play." loading="lazy" width="560">
  <figcaption>Trousers: the crotch is folded between the legs before Play.</figcaption>
</figure>

<figure class="demo">
  <img src="assets/gifs/garment-dress.gif" alt="Dress." loading="lazy" width="560">
  <figcaption>Dress.</figcaption>
</figure>

<figure class="demo">
  <img src="assets/gifs/garment-hoodie.gif" alt="Hoodie: long sleeves rolled around the arms, hood." loading="lazy" width="560">
  <figcaption>Hoodie: long sleeves rolled around the arms, hood.</figcaption>
</figure>
</div>


### Vest Dress

<figure class="still">
  <img src="assets/img/vest-dress.png" alt="The Vest Dress over leather shorts, front, three-quarter and back." loading="lazy">
  <figcaption>Vest Dress over shorts (Trousers with a short Length, in leather), in Denim dyed black, simulated with Cloth Collision at a Particle Distance of 1.2 cm, then shown in Final Look.</figcaption>
</figure>

A fitted sleeveless dress with more parts than the basic garments:

- **Princess seams** front and back, from the armholes to the hem; the skirt flares out from the waist at every seam, about three quarters of a circle in all. The pieces start in soft waves round the legs, clear of the hands, so the skirt falls into godets.
- A tall **stand collar** with flared ends, in the cloth of the dress. It stands because it has [Hold Shape](simulation.md#hold-shape) at 80 %. A button sits at each front end.
- **Lapels** with pointed tips and a button on each, sewn along the V of the neckline and sewn onto the front along their lower edge.
- Three **straps** cross the front. Each one falls slightly toward the right side and ends in a point on the left, with a button at both ends. Each strap overlaps the one below it ([layers](sew.md#sewing-a-piece-onto-another-patch-pocket)), and both ends are sewn onto the fronts. Below the straps, the front is **open**: an arch at the waist that widens to the hem.
- A **lacing** across the back of the waist, five eyelets a side, tied in a bow.

It comes with its ten [buttons and its lacing](sew.md#trim-b). The pieces stand round the body where they go, the skirt already flared, so Play only has to close the seams. When it goes over another garment (shorts, a top), turn on [Cloth Collision](simulation.md#cloth-collision) before Play.

<div class="note">Draft with the avatar's <b>Arms</b> between 30 and 60 degrees and <b>Legs</b> under 10 degrees. The drafting places the pieces for that pose.</div>

## Your own body mesh

Any mesh can be dressed: select it and click **Add Cloth**. It becomes the **Body** in the Garment box. The mesh itself is never changed. A closed, reasonably clean mesh works best, since the simulation uses it as a collider.
