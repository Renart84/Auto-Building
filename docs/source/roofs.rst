Roofs
=====

Roofs appear automatically on the top faces of the building: flat faces become **Flat** roofs, slanted faces become **Slope** roofs. You can force the type on any face with the **Flat** and **Slope** buttons (they assign ``ID_RoofFlat`` / ``ID_RoofSlope``).


Flat
----

``Material``
  Material of the flat roof surface, next to the **Flat** button.

.. image:: images/features/roof_flat_material.gif
   :class: feature-gif
   :alt: Flat roof material

``Auto-Flat Roof`` / ``Height``
  Detects flat roofs automatically, and moves the roof surface up or down.

``Auto-UV`` / ``UV Scale``
  Automatic UVs on the roof and their size.

Parapet
~~~~~~~

A low wall around the flat roof.

.. image:: images/features/roof_flat_parapet.gif
   :class: feature-gif
   :alt: Parapet

Profile presets
^^^^^^^^^^^^^^^

Click the thumbnail next to **Profile** to choose the shape of the top of the building.

.. image:: images/features/roof_flat_parapet_presets.png
   :alt: Parapet profile presets

.. image:: images/features/roof_flat_parapet_presets.gif
   :class: feature-gif
   :alt: Picking a parapet preset

- **Custom** – your own **Profile Object** (the field only appears with Custom). Left empty, you get the plain parapet.
- **Square** – the plain parapet.
- **Copings** – Flat, Weathered, Saddleback, Half-Round, Stepped and Bullnose Coping; Coping and Band; Corbelled Coping; Overhang Block.
- **Metal** – Metal Capping and Ribbed Metal Fascia.
- **Classical** – Classical Cornice and Double Band.
- **Other shapes** – Round Rail, Inclined Parapet, Tapered Parapet and Chamfered Top.

In each thumbnail the roof is on the left and the street on the right; the grey part is the wall and the blue part is the **capping**.

``Height`` / ``Thickness``
  Size of the parapet. Every preset follows them: caps and cornices overhang in proportion to the thickness.

``Inset``
  Moves it in or out across the roof border.

``Offset``
  Raises or lowers it.

``Material`` / ``UV Scale``
  Material and UV size of the parapet.

``Separate Cap Material`` / ``Material Cap``
  Gives the capping (copings, metal caps, cornices, bands, rails) its own material, for example stone or metal on a brick wall. The capping uses the same UVs and UV Scale as the parapet. Off: the whole parapet uses one material.

.. image:: images/features/roof_flat_parapet_cap-material.gif
   :class: feature-gif
   :alt: Separate cap material

.. tip::
   The presets are built procedurally: nothing is added to the scene. Buildings made with earlier versions keep their parapet exactly as it was.

Slope
-----

``Material`` / ``Auto-UV`` / ``UV Scale``
  Material of the roof surface under the tiles.

``Auto-Slope`` / ``Threshold``
  Detects slope roofs automatically, from this angle.

``Keep Original Face``
  Keeps the roof surface under the tiles.

``Extension`` / ``Extension Angle`` / ``Extension Normal/Flat``
  Extends the roof past the walls (eaves), with its angle and direction.

.. image:: images/features/roof_slope_extension.gif
   :class: feature-gif
   :alt: Roof extension

``Z Offset`` / ``Subdivide Roof`` / ``Include Wall Booleans``
  Raises the roof, adds resolution, and lets wall boolean shapes cut it.

Roof Style
~~~~~~~~~~

How the tiles are laid on the slope.

.. image:: images/features/roof_slope_style.gif
   :class: feature-gif
   :alt: Roof styles

``Roof Style``
  **Quick Profile**, **Quick Distribution**, **Random**, **UV (Auto)**, **UV (Manual)**, **Slices**, **Subdivision** or **Precise**. The two *Quick* styles are the fastest; the others give more control on irregular roofs.

``Roof Tile``
  Collection of tile objects.

``Randomize`` / ``Seed`` / ``Amount``
  Random tile choice, and Amount below 100% removes some tiles.

``Density``
  Number of tiles across and along the slope.

``Ignore Incline`` / ``Stagger Rows`` / ``Stretch Tiles``
  Keeps tiles level, offsets every other row, or stretches tiles to fill gaps.

``Random Translation`` / ``Random Rotation`` / ``Random Scale`` / ``Random Flip X/Y/Z``
  Random variation per tile, for an older, irregular look.

Quick Profile
~~~~~~~~~~~~~

Builds the roof covering from a profile instead of individual tiles. Very light, ideal for background buildings.

.. image:: images/features/roof_slope_quick-profile.gif
   :class: feature-gif
   :alt: Quick Profile

``Roof Profile`` / ``Thickness`` / ``Tile Width`` / ``Tile Height``
  Optional custom profile, or the size of the procedural one.

Mask
~~~~

Removes or varies tiles with a pattern (**Noise**, **Y Wave**, **Checker** or an **Image**), for damaged or patched roofs.

Procedural Top-Edge
~~~~~~~~~~~~~~~~~~~

A ridge cap generated along the top edge of the slope: material, radius, thickness, height and extension past the ends.


Dressing
--------

Scatters objects on the roof: chimneys, vents, antennas, AC units…

.. image:: images/features/roof_dressing.gif
   :class: feature-gif
   :alt: Roof dressing

``Collection`` / ``Mode``
  Objects to scatter, by **Number of Points** or by **Density**.

``Distance From Edges`` / ``Seed``
  Keeps objects away from the roof borders, and changes the layout.

``Include Slope`` / ``Include Top Facing Walls``
  Also scatters on slope roofs and on other top-facing faces.

``Random Translate / Rotation / Scale``
  Random variation per object, each with its own seed.


Modular
-------

Builds the roof from four blocks, like Lego. The blocks are placed on a grid of **Cell Size** and picked automatically to follow the outline of the roof.

.. image:: images/modular_roof_pieces.png
   :alt: The four modular blocks and how they assemble

.. note::
   The modular roof appears on **up-facing horizontal faces** that have the ``ID_RoofSlope`` material (the **Slope** button).

``Middle`` / ``Side`` / ``Corner Out`` / ``Corner In``
  The four block objects. Model them all on the same cube size; check the example objects to see how they are built.

``Cell Size`` / ``Scale`` / ``Offset``
  Size of one grid cell (should match your blocks), overall scale and height.

Edit the building and the roof follows: move a wall or extrude a part, and the right blocks fill the new shape.

.. image:: images/features/roof_modular.gif
   :class: feature-gif
   :alt: Modular roof following mesh edits

``Connect To Walls``
  When a roof sits against a taller wall, the sides touching that wall are joined to it instead of sloping down.

.. image:: images/features/roof_modular_connect-walls.gif
   :class: feature-gif
   :alt: Connect To Walls


Gutter
------

Gutters along the eaves, with optional downspouts down the walls. Use your own pieces, or the **Procedural** gutter.

.. image:: images/features/roof_gutter.gif
   :class: feature-gif
   :alt: Gutter

``Collection`` / ``Spacing`` / ``Fit`` / ``Deform``
  Gutter pieces and how they are laid along the eaves.

``Trim`` / ``Offset Z`` / ``Extend``
  Shortens the gutter at both ends, moves it up or down, and extends it past the corners.

``Only Horizontals``
  Skips the sloped sides of the roof.

``Limit to Trim``
  Only places gutters on the edges of one trim channel, for example the main roof but not the porch. **All** = every eave.

Procedural gutter
~~~~~~~~~~~~~~~~~

A generated gutter, no model needed.

.. image:: images/tools/gutter_procedural.gif
   :class: feature-gif
   :alt: Procedural gutter

``Procedural``
  Uses the generated shape instead of the collection.

``Shape``
  **Half Round** or **Box**.

``Width`` / ``Depth`` / ``Thickness``
  Size of the gutter.

``Material`` / ``UV Scale``
  Its material and texture size.

Downspouts
~~~~~~~~~~

``Downspouts``
  Pipes from the gutter down to the ground. Unfold it to set radius, elbow radius, wall gap, spacing, brackets and material.


Beams
-----

Wooden beams under the roof.

.. image:: images/features/roof_beams_verticals.gif
   :class: feature-gif
   :alt: Roof beams

``Horizontal``
  Rafters running from the eaves up to the ridge.

``Vertical``
  Purlins running level along the roof (slope roofs only).

``Include Flat Roof`` / ``Include Slope Roof``
  Which roofs get beams.

``Density`` / ``Extension`` / ``Random Extension``
  Number of beams and how far they stick out past the roof.

``Width`` / ``Height`` / ``Offset`` / ``Translate Z`` / ``Material`` / ``UV Scale``
  Size, position and material of the beams.
