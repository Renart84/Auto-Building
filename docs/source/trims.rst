Trims
=====

Trims decorate the **edges** of the building: ledges, cornices, sills, beams, corner stones… anything that runs along an edge.

There are **ten Trim channels, A to J** (turn on **Hide Empty Slots** to list only the ones in use). Each channel has a **Horizontal** and a **Vertical** part, detected automatically, so the horizontal Trim A can be completely different from the vertical Trim A.


Assigning edges
---------------

In **Edit Mode**, select the edges (``Alt+click`` selects a whole edge loop) and click a **Trim** button: the trim appears on them. The **Clear** button removes it.

.. image:: images/features/trims_assign.gif
   :class: feature-gif
   :alt: Assigning Trim A to edges

.. tip::
   **Trims › Settings** shows the crease value and channel of the selected edges, and the **H/V Threshold**: the angle that decides whether an edge is horizontal or vertical.

   *Bonus:* each channel is a range of crease values, shown at the top of its panel. The Trim buttons set it for you; you only need this to set it by hand (``Shift+E``).
   A 0–0.1 · B 0.1–0.2 · C 0.2–0.3 · D 0.3–0.4 · E 0.4–0.5 · F 0.5–0.6 · G 0.6–0.7 · H 0.7–0.8 · I 0.8–0.9 · J 0.9–1.0


Horizontal
----------

``Mode``
  How the trim is built along the edge:

  - **Array Spacing** – objects repeated along the edge with a spacing.
  - **Array Stacked** – objects placed one after the other; Spacing becomes the gap between them.
  - **Array Deformed** – objects bent to follow the edge.
  - **Edge Center** – one object in the middle of each edge.
  - **Curve Extrude** – a profile shape swept along the edge, chosen from a preset menu or your own profile object (see below).

.. image:: images/features/trims_horizontal_mode.gif
   :class: feature-gif
   :alt: Trim modes

Curve Extrude
~~~~~~~~~~~~~

In this mode a profile shape is swept along every edge of the channel. Perfect for continuous cornices, ledges, mouldings and frames.

Profile presets
^^^^^^^^^^^^^^^

Click the large thumbnail next to **Profile** to open the preset menu, then pick a shape. The building updates right away.

.. image:: images/features/trims_curve-extrude_presets_horizontal.png
   :alt: Horizontal profile presets

.. image:: images/features/trims_curve-extrude_presets_horizontal.gif
   :class: feature-gif
   :alt: Picking a horizontal profile preset

- **Custom** – uses your own **Profile Object** (the field only appears with Custom).
- **Square** – a simple box, the former *Procedural Profile*.
- **Mouldings** – Cyma Recta, Cyma Reversa, Cove, Ovolo, Torus, Half Round, Quarter Round, Astragal, Stepped Fascia, Bullnose, Bevel, Cornice, Architrave, Chair Rail, Baseboard, L-Angle, Scotia and Sill Drip.

In each thumbnail the dark strip on the left is the wall: the flat back of the profile sits against it and the shape projects outward.

``Width`` / ``Height``
  Size of Square and of every preset: **Width** is how far it projects from the wall, **Height** its vertical size.

.. tip::
   The presets are built procedurally: nothing is added to your scene, and switching presets never creates duplicate objects.

Custom profile
^^^^^^^^^^^^^^

.. image:: images/curve_extrude_profile.png
   :alt: Profile object example and result

- Draw the profile **flat in Top view** (XY plane): **Y+** is up, **X+** points away from the wall.
- The **origin** of the object is the point that sits on the edge.

.. image:: images/features/trims_curve-extrude_profile.gif
   :class: feature-gif
   :alt: Curve Extrude profile

``Radius``
  Scales the profile.

.. tip::
   In Curve Extrude mode, the **Transform** panel only shows Radius, Noise and Subdivide Curves.

.. image:: images/features/trims_curve-extrude_noise.gif
   :class: feature-gif
   :alt: Curve Extrude noise

``Noise Intensity`` / ``Noise Scale`` / ``Noise Offset``
  Wobbles the trim for old or hand-made buildings: strength, size of the waves, and another variation.

``Subdivide Curves``
  Adds points along the curve. The noise needs them: with a low value it is hardly visible.

Collection modes
~~~~~~~~~~~~~~~~

``Collection``
  Objects placed along the edges (all modes except Curve Extrude).

.. image:: images/features/trims_horizontal_collection.gif
   :class: feature-gif
   :alt: Trim collection

``Random`` / ``Seed``
  Picks objects from the collection at random instead of in order (shown in the Vertical GIF below).

``Fit`` / ``Spacing``
  Fit scales the pieces so they fill the edge without gaps. Spacing sets the distance between pieces.

.. image:: images/features/trims_horizontal_spacing.gif
   :class: feature-gif
   :alt: Spacing

Options
~~~~~~~

``Use Wall Booleans``
  The ``ID_Boolean`` shapes of the wall objects also cut the trims, so a ledge never crosses a window.

``Snap to Surface``
  For "floating" edges that don't belong to a face (loose edges): the trim is snapped onto the nearest face.

``Ignore Orientation``
  Keeps the pieces upright instead of following the face they sit on.

.. image:: images/features/trims_horizontal_ignore-orientation.gif
   :class: feature-gif
   :alt: Ignore Orientation

``Corners Split`` / ``Trim`` / ``Threshold``
  On: the trim is cut at each corner, and **Trim** shortens it there. Off: the trim runs around the corner (in Array Spacing / Stacked, with a mitred corner piece). **Threshold** is the angle that counts as a corner.

.. image:: images/features/trims_horizontal_corners-split.gif
   :class: feature-gif
   :alt: Corners Split

``Keep in Bake Mesh``
  Includes the trim when baking the building to a mesh (see :doc:`baking`).

Transform
~~~~~~~~~

``Translate`` / ``Rotation`` / ``Scale``
  Moves, rotates and scales every piece.

.. image:: images/features/trims_horizontal_transform.gif
   :class: feature-gif
   :alt: Transform

``Random Translate`` / ``Random Rotation`` / ``Random Scale`` / ``Seed Transform``
  Adds random variation per piece. Great for old buildings.

.. image:: images/features/trims_horizontal_random-transform.gif
   :class: feature-gif
   :alt: Random transform


Corner Pieces
~~~~~~~~~~~~~

A dedicated object on the corners, on top of the trim.

.. image:: images/features/trims_horizontal_corner-pieces.gif
   :class: feature-gif
   :alt: Trim Corner Pieces

``Collection``
  The corner object(s).

``Corner Angle`` / ``Corner Angle Threshold``
  Only corners close to this angle get a piece; the threshold sets how far from it still counts.

``Translation``
  Moves the corner pieces.

``Rotate By`` / ``Ignore Rotation``
  Extra rotation of every corner piece. With Ignore Rotation on, all pieces keep the same orientation; off, they turn with each corner.

.. image:: images/features/trims_horizontal_corner-pieces_rotation.gif
   :class: feature-gif
   :alt: Corner piece rotation

``Bottom Ends`` / ``Top Ends``
  Also places pieces on the free ends of detached edges. (Vertical trims use **End Pieces** instead, see below.)


Vertical
--------

The vertical part has the same settings as the horizontal one (collection, random, spacing, fit…), plus two of its own:

``Trim Start`` / ``Trim End``
  Shortens the vertical edges at the bottom or at the top.

.. image:: images/features/trims_vertical.gif
   :class: feature-gif
   :alt: Vertical trims

Curve Extrude (vertical presets)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Vertical trims have their **own preset list**, made for building corners, posts and columns. It works exactly like the horizontal one: click the thumbnail next to **Profile** and pick a shape.

.. image:: images/features/trims_curve-extrude_presets_vertical.png
   :alt: Vertical profile presets

.. image:: images/features/trims_curve-extrude_presets_vertical.gif
   :class: feature-gif
   :alt: Picking a vertical profile preset

The thumbnails are seen **from above**: the dark square is the building, so you can see how each shape sits on the corner.

- **Columns** (centred on the edge) – Round Column, Fluted Column, Octagonal Column, Chamfered Post, Reeded Column, H-Beam, Notched Pier and Quatrefoil Column. On an outside corner the building hides one quarter, so a Round Column reads as an engaged corner column.
- **Corner pieces** (wrapping both walls) – Corner Bead, Corner Angle, Corner Chamfer, Stepped Corner and Rounded Corner. They are drawn for square (90°) corners.

``Width`` / ``Height``
  Size of the shape: **Width** runs along one wall, **Height** along the other.

End Pieces
~~~~~~~~~~

On vertical trims the corner-piece panel is called **End Pieces** and has three parts, from bottom to top:

.. image:: images/features/trims_vertical_end-pieces.gif
   :class: feature-gif
   :alt: Bottom and Top end pieces


``Bottom Pieces``
  An object at the **lowest end** of every vertical trim: the base of a pilaster, the plinth of a post…

``Middle``
  The regular corner pieces (see *Corner Pieces* above), on the points **between** the two ends.

``Top Pieces``
  An object at the **highest end** of every vertical trim: a capital, a post cap…

Bottom and Top each have their own ``Collection``, ``Translation``, ``Rotate By`` and ``Ignore Rotation``. They work on wall corners and on free-standing posts alike.

.. tip::
   Model end pieces like a vertical profile: **Z+** up and **X+** pointing out from the wall. They then line up with the trim. With ``Ignore Rotation`` on, every piece keeps the same world orientation instead.

.. note::
   Files made with earlier versions are converted when you update the modifier: vertical corner pieces that sat on the ends become Bottom and Top pieces with the same settings.
