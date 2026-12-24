Auto-Platform
=============

Turns a few faces into a platform: walkways, docks, balconies, bridges, scaffolding, grand staircases…

.. image:: images/tools/auto_platform.gif
   :class: feature-gif
   :alt: Auto-Platform


How to model the mesh
---------------------

- **Flat faces** become the deck.
- **Sloped faces** become stairs.
- **Outer edges** get the railing.
- **Corners** get pillars down to the ground, or to the deck below.

.. tip::
   Don't want a railing somewhere? **Crease** the edge (``Shift+E``) and the railing leaves it open.


Styles
------

The same tool with four sets of pieces, all in the Presets file.

.. image:: images/tools/presets_platforms.jpg
   :alt: Platform presets


Floor and border
----------------

``Floor › Collection`` / ``Density`` / ``Tile Size``
  Floor pieces and how many cover the deck. Without a collection you get a plain floor.

``Overhang``
  Extends the floor past the border and the pillars.

``Border › Profile``
  Shape swept around the deck and along the stairs: the same moulding presets as :doc:`trims`, or your own curve with **Custom Object**. ``Profile Width``, ``Profile Height`` and ``Profile Raise`` set its size and position.

``Follow Stairs``
  Keeps the profile upright along the stairs.


Stairs
------

``Step Height``
  Height of each step. The number of steps adapts to the slope.

``Slope Threshold``
  Faces flatter than this stay floors.

``Collection``
  Your own step. Leave it empty to use the **Built-in Steps**, with their thickness, depth and material.


Railing
-------

``Collection`` / ``Stairs Collection``
  Railing pieces. The stairs can use their own.

``Fit`` / ``Even Pieces``
  Stretch the pieces a little to fill each side exactly, or so that a whole number fits on every side.

``Deform``
  Bends the pieces along the line. At sharp corners the rail is cut and mitred. ``Split at Corners`` starts a new piece at every corner instead.

``Creased Edges Remove Railing`` / ``Open Stair Ends``
  Leaves creased edges open, and the bottom of the stairs free to walk in. Open Stair Ends needs Creased Edges Remove Railing to be on.

``Railing Posts``
  Post collection. A post stands on every corner sharper than ``Min Angle``, and along curves at ``Min Spacing``.


Supports, base and pillars
--------------------------

``Support Pieces``
  Fills the open space between a raised floor and the ground: beams, arches, panels. With ``Include Walls`` the walls of your mesh are replaced too.

``Base``
  A moulding along the foot of plain walls.

``Pillars › Collection`` / ``Upper Collection``
  Pillars on the ground, and different ones standing on another deck.

``Stop at Level Below``
  Pillars end on the deck under them. Turn it off to run them down to the ground.

``Use Vertex Group``
  Pillars only on the vertices of this group.


Unique pieces
-------------

``Vertex Groups A–D``
  Places an object of your choice on the vertices of a group: a ladder, a sign, an electric box. In Edit Mode, select a vertex, add it to the group, and pick a collection in the modifier.

``Edge Objects``
  Extra objects repeated along the outer edges, with random rotation and scale.

.. note::
   Turn on ``Settings › Realize Instances`` only when you need real geometry, to edit or bake. It is slower.
