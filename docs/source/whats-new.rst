What's New in 2.0
=================

Version 2.0 is a rebuild of the whole system. This page lists what was added since **1.3**, with links to the details.

.. list-table::
   :header-rows: 1
   :widths: 46 27 27

   * - At a glance
     - 1.3
     - 2.0
   * - Wall collections
     - 8
     - 10
   * - Base walls
     - 3
     - 4
   * - Trim channels, horizontal and vertical
     - 4
     - 10
   * - Profile presets
     - –
     - 50
   * - Roof tile layouts
     - 5
     - 8
   * - Vertex groups for instancing
     - 2
     - 4
   * - Levels of detail
     - –
     - 4
   * - Standalone Auto Tools
     - –
     - 14


Walls
-----

.. image:: images/features/walls_wall_corner-pieces.gif
   :class: feature-gif
   :alt: Wall Corner Pieces

- **Corner Pieces**: a dedicated object on inner and outer corners, for quoins or modular kits.
- **Auto-Subdivide**: splits large faces into a grid, so several windows fit on one face. The new edges can carry a trim.
- **Combine Co-Planar**: one object over several neighbouring faces.
- **Wall Model** on Base walls: real bricks, planks or panels instead of a flat material, with or without the wall behind.
- **Assign buttons**: select faces and click a letter. In 1.3 the ID materials were assigned by hand.

See :doc:`walls`.


Trims
-----

Called *Crease* in 1.3.

.. image:: images/features/trims_horizontal_corners-split.gif
   :class: feature-gif
   :alt: Corners Split

- **Ten channels** instead of four, set with one click on the selected edges.
- **Corners Split**: cut the trim at each corner, with an adjustable angle and gap, or let it run around with a mitred piece.
- **Corner Pieces**: an object on every corner of a trim.
- **End Pieces** on vertical trims: bases, capitals and middle pieces.
- **Profile presets** picked from thumbnails: mouldings for horizontal trims, columns and corner shapes for vertical ones.
- **Array Stacked** mode, for pieces of different lengths placed one after the other.
- **Noise** on extruded trims, for old and hand-made buildings.
- **Trim Start / End** on vertical trims, **Snap to Surface**, **Ignore Orientation**, and full move and rotation settings.

See :doc:`trims`.


Roofs
-----

- **Quick Profile** and **Quick Distribution**: two much lighter ways to cover a roof. **Slices** and other layouts give eight styles in total.
- **Mask**: remove or vary tiles with noise, waves, a checker or your own image, for damaged roofs.
- **Auto-Slope**, with a threshold for both flat and slope detection.
- **Tile variation**: Stagger Rows, Stretch Tiles, Ignore Incline and Random Flip.
- **Procedural Top-Edge**: a generated ridge cap.
- **Beams**: rafters and purlins under the roof.
- **Parapet profiles**: seventeen presets or your own shape, with a separate material for the cap.
- **Gutter**: a procedural shape, a limit to one trim channel, and **Downspouts** down the walls.
- **Dressing**: place an exact number of objects, with random position, rotation and scale.
- **Modular roof**: one slot per block, a cell size, and **Connect To Walls**.

See :doc:`roofs`.


Facade, supports and foundation
-------------------------------

.. image:: images/features/extra_facade_decals.gif
   :class: feature-gif
   :alt: Decals

- **Decals**: dirt, posters or graffiti projected on the walls, wrapping around corners.
- **Facade Dressing**: distance from the edges, and random position, rotation and scale.
- **Instancing on Vertex**: four groups instead of two, aligned to the nearest wall.
- **Foundation**: separate top and side materials, automatic UVs, and support for overhangs.

See :doc:`facade` and :doc:`foundation`.


New systems
-----------

.. image:: images/features/extra_deformation_noise.gif
   :class: feature-gif
   :alt: Noise displacement

- **Deformation**: bends the whole building with noise, for an old or wonky look. See :doc:`deformation`.
- **Module Grid**: snaps walls and floors to a grid, for modular kits. See :doc:`deformation`.
- **Pipe Network**: pipes that find their way around windows, with brackets, bridges and ends. See :doc:`pipes`.
- **Stairs**: ramps of the base mesh become steps. See :doc:`stairs`.


Destruction and interior
------------------------

- **Debris** that falls and piles up below the hole: your own objects, bricks or planks.
- **Brick and plank patterns** exposed along the break.
- **Deform and Collapse**: bent, sagging walls around the hole.
- **Cutter preview**, cut material, filled rim, diagonal beams, and removal of floating pieces.
- **Process Region Only**: computes only the area around the hole, much faster on big buildings.
- **Interior**: adjustable height of the floors.

See :doc:`destruction` and :doc:`interior`.


Auto-Base
---------

- **Layouts**: L, T, U and Courtyard shapes.
- **Size Variation**: the blocks added by Count each get their own width and length.
- **Rectilinear Grid**: squares up a rough footprint.
- **Wall categories**: choose any Base or Wall for the ground floor, the floors, the gables and the extensions.
- **Trims by kind of edge**: floor lines, corners, inner corners, ridge and hips each get their own channel.
- **Ground Annexes**: small lean-to buildings against the ground floor.

See :doc:`autobase`.


Baking and export
-----------------

- **Baking**: the whole building on one low-poly mesh with its texture maps, in one click. **Keep in Bake Mesh** keeps chosen parts as real geometry.
- **Game Export** for Unreal, Unity and Godot, with shared pieces and game-ready materials.
- **Apply Modifier** now keeps the instances, and a backup of the original. In 1.3 it merged everything into one mesh.

See :doc:`baking` and :doc:`game-engine`.


Performance
-----------

- **LOD**: four levels of detail, switched by the distance to the camera or set by hand. See :doc:`config`.
- **Fast mode**: turns off the heaviest features while you model. See :doc:`Setup`.


Outputs for your materials
--------------------------

1.3 wrote masks for the bottom and the top of the walls. 2.0 adds:

- **Corner Outer** and **Corner Inner**, for worn corners,
- **Walls Top Edges** and **Walls Bottom Edges**, for dirt and moss,
- **Window ID**, a random value per window,
- **Building ID**, a random value per building,
- **Distance to Cut**, for burn marks or dirt around a destroyed area.

**Material Setup** connects several of them to your material in one click. See :doc:`config` and :doc:`piece-tools`.


Tools
-----

- **Auto Tools**: fourteen standalone modifiers for platforms, fences, cables, pipes, nets, cloth, ivy, rubble, leaks and more, on any mesh or curve. See :doc:`auto-tools`.
- **Piece Tools**: cut an image into ready-made windows and doors, extrude without stretching the texture, add boolean shapes. See :doc:`piece-tools`.


Everyday work
-------------

- **Setup buttons** that turn your own mesh into a building, with everything it needs. See :doc:`Setup`.
- **Copy to Selected** gives several buildings the same settings.
- **Merge Duplicates** cleans up after dragging in several presets.
- **Assign Boolean Faces** prepares your windows and doors.
- **Hide Empty Slots** in Walls and Trims.
- **Preset Library** adds the presets to the Asset Browser.


Coming from 1.3
---------------

Install the new version, open your file and click **Update All Buildings**. Your settings are converted, the old buildings are kept hidden, and an **Update Report** lists what to check. See :doc:`installation`.

Some names changed:

.. list-table::
   :header-rows: 1
   :widths: 50 50

   * - 1.3
     - 2.0
   * - Crease panel
     - Trims
   * - Wall Type A–C
     - Base A–C
   * - Vertex Group Bottom / Top
     - Height / Top Edge
   * - Roof Crease
     - A trim on the ridge, or Procedural Top-Edge
