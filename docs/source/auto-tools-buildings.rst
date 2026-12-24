Tools for Buildings
===================

Parts of Auto-Building as separate modifiers, for a mesh that doesn't need the whole system. The settings work as in the matching building panels.


.. _auto-roof:

Auto-Roof
---------

.. image:: images/tools/auto_roof.gif
   :class: feature-gif
   :alt: Auto-Roof


Finds the flat and sloped faces of a mesh and builds a roof on them. The rest of the mesh is hidden unless ``Original Mesh`` is on.

``Detection``
  **Auto-Flat** and **Auto-Slope**, each with its angle. ``Roof Faces Material`` limits the roof to the faces with one material.

``Flat`` / ``Slope`` / ``Roof Beams`` / ``Dressing``
  Same options as in :doc:`roofs`: parapet, tiles, ridge, beams and objects on the roof.


.. _auto-wall:

Auto-Wall
---------

.. image:: images/tools/auto_wall.gif
   :class: feature-gif
   :alt: Auto-Wall


Places an object of your collection on each face that has the ``ID_WallA`` material.

``Object on Wall``
  A **Collection** or a single **Object**, with Auto-Subdivide, Deform, Density, Snapping and offsets as in :doc:`walls`.

``Base Wall``
  Covers the faces with wall panels from a collection.

.. tip::
   Parts with an ``ID_Boolean`` shape cut their hole in the wall here too.


.. _auto-trim:

Auto-Trim
---------

.. image:: images/tools/auto_trim.gif
   :class: feature-gif
   :alt: Auto-Trim


Trims along the edges of any mesh. Called *Auto-Edge* in earlier versions.

``Selection``
  Which edges: **All Edges**, **Creased Edges**, a **Vertex Group** or a **Material**. ``Horizontals`` and ``Verticals`` then filter them by direction.

``Horizontal Edges`` / ``Vertical Edges``
  Mode, pieces, spacing, corner pieces and transform for each direction, as in :doc:`trims`. ``Pieces`` lets you use one **Object** instead of a collection.

``Profile``
  In **Curve Extrude** mode, the moulding presets, or your own curve.

.. tip::
   For mouldings that run around the corners without a gap, turn off ``Options › Corners Split``.


.. _auto-pipe:

Auto-Pipe
---------

.. image:: images/tools/auto_pipe.gif
   :class: feature-gif
   :alt: Auto-Pipe


Routes pipes over the walls of a mesh. Turn on ``Original Mesh`` to keep the walls visible.

``Pipe Count`` / ``Trunks``
  Number of pipe ends, and of down-pipes that reach the ground.

``Tidiness`` / ``Run Spacing``
  1 gives clean horizontal runs; lower values wander.

``Where``
  Start points from a vertex group, on roofs too, or only on one material.

``Pipe`` / ``Brackets`` / ``Ends`` / ``Deco``
  Shape of the pipe and objects added to it. See :doc:`pipes`.


.. _auto-ivy:

Auto-Ivy
--------

.. image:: images/tools/auto_ivy.gif
   :class: feature-gif
   :alt: Auto-Ivy


Grows vines and leaves over a surface.

``Max Height`` / ``Start Vertex Group``
  How high it climbs, and where it starts. Without a group it starts along the ground.

``Vine Count`` / ``Length`` / ``Wander`` / ``Branching``
  Shape of the vines. ``Vine Count`` = 0 gives leaves only.

``Leaf Density`` / ``Leaf Spread`` / ``Leaf Size`` / ``Patchiness``
  Amount and layout of the leaves. Patchiness breaks the cover into patches.

``Leaf Collection`` / ``Vine Material``
  Swap the plant for your own.


.. _auto-destroy:

Auto-Destroy
------------

.. image:: images/tools/auto_destroy.gif
   :class: feature-gif
   :alt: Auto-Destroy


Breaks a hole in a closed mesh, and gives its walls a thickness.

``Main``
  ``Main Wall Selection`` chooses the walls to break, by material slot, material or vertex group. ``Wall Thickness`` is the thickness seen in the hole.

``Boolean``
  Position, rotation and scale of the cutter. ``Boolean Visibility`` shows it. ``Boolean Noise`` makes the border rough.

``Internal Structure``
  Beams inside the walls, with optional diagonals.

``Debris``
  **Collection**, **Brick** or **Plank** pieces that fall below the hole. Brick and Plank also have a **pattern** showing the rows along the break.

``Deform`` / ``Interior``
  Bent, collapsing edges, and optional floors, beams and furniture inside.

.. tip::
   On an Auto-Building, use :doc:`destruction` instead: it does the same inside the building modifier.
