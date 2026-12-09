# Fit map

The fit map colours the cloth by how it fits, on the body and on the table. Turn it on with the last button of the bar at the bottom of the 3D view, or **T**. Pick the map above the bar, or press **Shift+T** for the next one. Each map shows its colour scale.

<figure class="demo">
  <img src="assets/gifs/fitmap.gif" alt="A dress drafted for the avatar, then the waist made 6 cm larger: Stretch, Pressure and Ease maps." loading="lazy" width="560">
  <figcaption>A dress drafted for the avatar, then the waist made 6 cm larger: Stretch, Pressure and Ease maps.</figcaption>
</figure>

## Maps on a wearer

| Map | Shows | Scale |
| --- | --- | --- |
| Stretch | Red where the cloth is pulled out of its flat shape, blue where it is squeezed | -8 to +8 % |
| Pressure | How hard the cloth presses on the body: yellow is felt, red is tight | 0 to 4 kPa |
| Ease | Room between the cloth and the body: red on the skin, blue loose | 0 to 50 mm |

**Pressure** follows Laplace's law: the tension of the cloth (its stretch times how hard its fabric is to stretch) times the curve of the body under it. The same stretch presses far harder in poplin than in lycra. Clothes are felt from about 2 kPa and feel tight from about 4 kPa.

## Maps on a target shape

When the body is a **Target Shape** ([Inflatables & sails](inflatables.md)), pressure on the skin and ease mean nothing. The maps are then:

| Map | Shows |
| --- | --- |
| Stretch | As above |
| Tension | How hard the cloth is pulled (the larger of its two principal tensions), as a share of the safe load of its fabric (its strength divided by 5). Short lines on the cloth show the direction of the pull: lay the grain along them. A fabric with no known strength is measured against 5 N/cm |
| Deviation | How far the cloth is from the target shape (mm): red outside, blue inside |

## Reading the numbers

The strongest place is labelled in the view. The panel gives one line for the active piece, for example *Stretch up to +6 %, 12% of the piece over 5 %* or *Pressure up to 2.4 kPa, 8% of the piece over 2 kPa*.

These are estimates from a positioning simulation. Use them to compare zones and versions of a pattern, not as laboratory values.
