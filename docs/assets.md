# Asset shelf

The asset shelf is a band across the bottom of the view while [Edit Cloth](edit-cloth.md) runs. It holds every fabric, button, trim, garment and studio light of BagaSew, as pictures. Drag one onto the cloth and BagaSew does the whole job, not just the assignment: a fabric re-cuts the piece in that fabric and the cloth settles again with its weight and stiffness.

Open or close it with **Shift+A**, or with the shelf button at the right of the play bar. The play bar and the progress bar move up above it while it is open.

<figure class="still">
  <img src="assets/img/shelf-fabric.png" alt="The shelf at the bottom of the 3D view. A tartan dragged over the front of a skirt: the piece lights up, the card lists what changes." loading="lazy">
  <figcaption>A fabric dragged over a piece: the piece lights up and the card says what changes.</figcaption>
</figure>

## Tabs

| Tab | What it holds | Where |
| --- | --- | --- |
| Fabrics | Every fabric of the library, your own ones included | 3D view and UV Editor |
| Hardware | Button and ring models, and their materials | 3D view and UV Editor |
| Trims | Edge finishes (hem, binding, piping, topstitch, elastic, Fur Edge), zip, lacing and seam finishes | 3D view and UV Editor |
| Garments | The base garments of the [library](avatar.md) | 3D view only |
| Studio | The [studio lights](mesh.md#studio-light) | 3D view only |

The chips under the tabs filter the tab (for fabrics: Woven, Knit, Pile & Fur, Leather, Lace & Net, Technical, Mine, In Scene). Click the search field and type to find a fabric by name. **In Scene** shows what the scene already uses.

The slider at the right sets the size of the pictures (or **Ctrl + mouse wheel** over the shelf). The mouse wheel scrolls the row.

## Drag and drop

Press on a picture and move the mouse out of the shelf. While you drag, the part that would receive it lights up in the view, and a card next to the mouse says what will happen. If the drop is not possible there, the card says why. Let go to apply it. **Esc** or a **right click** cancels.

One drop is one step of **Ctrl+Z**.

### Fabrics

| Drop | Result |
| --- | --- |
| On a piece | The piece is cut in that fabric: its look, weight, stretch and stiffness. The card lists what changes (heavier, stiffer...). The cloth settles again |
| Shift | Every selected piece |
| Ctrl | The whole garment: it becomes the garment fabric and no piece keeps its own |
| Alt | The look only: the piece looks like this fabric but keeps the physics it had |
| A fur on a Fur Edge | The fur of that edge |

Changing the fabric of the piece afterwards (Selection box) gives it back the look of its new fabric.

### Hardware

| Drop | Result |
| --- | --- |
| A button model on a free edge | A row of buttons along it, about one every 7 cm. **Mouse wheel while you hold**: more or fewer |
| Shift | One button, where you let go |
| On a button or on a row | Changes its model (the whole row) |
| A ring model on a lacing | The rings (eyelets) of the lacing |
| A material on a button, a row, a zip or a lacing | Its material |

<figure class="still">
  <img src="assets/img/shelf-buttons.png" alt="A button model dragged over the hem of a skirt: the places of nine buttons show along the edge." loading="lazy">
  <figcaption>A button model over an edge: where each button of the row will go.</figcaption>
</figure>

A new row of buttons does not fasten anything yet: set the buttonholes with the [Trim tool](sew.md#buttons-that-fasten) (**Fastens**).

### Trims

| Drop | Result |
| --- | --- |
| Hem, binding, piping, topstitch, elastic, Fur Edge | On a free edge. A hem or a binding is refused on a sewn edge |
| Zip | On a seam: the zip closes it |
| Lacing | On a seam: laced shut. On a free edge: then click the edge it laces to |
| Seam finish | On a seam: plain, topstitched, flat-felled or French |

The settings of the trim (width, spacing...) are the ones of the Trim tool bar. Change them afterwards with the [Trim tool](sew.md#trim-b).

### Garments and studio

A garment dropped in the 3D view is drafted to the measures of the body. Over a garment already there, it goes one layer above, then settles.

A studio light changes the light of the scene as soon as it leaves the shelf. While you hold it, move the mouse left and right to turn the light around the body; let go to keep it, Esc to go back.

## Click instead of drag

A click on a fabric applies it to the selected pieces (or to the active piece). A click on a studio light or a garment applies it too. Hardware and trims need a place, so they are dragged.
