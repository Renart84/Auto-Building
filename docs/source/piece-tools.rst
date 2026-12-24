Piece Tools
===========

Three panels in **Tools** that help you make the windows, doors and materials your buildings use.

.. image:: images/panel_tools_pieces.png
   :alt: Atlas to Pieces, Piece Modeling and Material Setup
   :width: 420px


Atlas to Pieces
---------------

Cuts every window, door or ornament of one image into its own mesh, with thickness, clean UVs and a boolean shape. The result is a collection ready for a wall slot.

.. image:: images/tools/atlas_to_pieces.gif
   :class: feature-gif
   :alt: Atlas to Pieces


1. Open the image in the panel, or select a plane that uses it.
2. Click **Create Pieces**.
3. Adjust the values in the **Adjust Last Operation** panel (bottom left of the viewport). The pieces are rebuilt each time.
4. Pick the new collection in **Walls › Wall A**. Sort windows and doors into separate collections if you want to place them separately.

``Cut By`` / ``Background`` / ``Tolerance``
  How the background is recognised: by transparency, by colour, or **Auto**.

``Volume``
  Thickness, recessed openings and boolean shape. Off gives flat planes.

``Grid Topology``
  Cuts the faces along a grid that follows the frame and the opening, for clean modelling afterwards.

More settings in Adjust Last Operation:

``Tallest Piece`` / ``Thickness``
  Real size of the pieces. The others keep their proportions.

``Find Openings`` / ``Opening Recess``
  Pushes back the door or shutter found inside a lighter frame.

``Find Glass`` / ``Glass Recess``
  Areas painted in one flat colour become glass, with their own material.

``Simplify Outline`` / ``Ignore Smaller Than``
  Fewer points on the outlines, and small bits skipped.

.. tip::
   For an **arched** window, check the hole in the wall. If it shows around the arch, select the front faces of the piece in Edit Mode and use **Add Boolean Shape** with the **Outline** shape.


Piece Modeling
--------------

``Extrude`` / ``Recess``
  In Edit Mode, pushes the selected faces out or in by ``Depth`` **without stretching the texture**: the new sides reuse the strip of texture beside the edge.

``Add Boolean Shape``
  Adds the ``ID_Boolean`` volume that cuts the hole in the wall. In Edit Mode it follows the outline of the selected faces, or a simple box. In Object Mode it puts a box in every selected piece.

``Assign Boolean Faces``
  In Edit Mode, gives the selected faces the ``ID_Boolean`` material. See :ref:`part-booleans`.


Material Setup
--------------

Adds a node group to your material that reads the attributes of the building, so walls get dirt and wear where they should.

.. image:: images/tools/material_setup.gif
   :class: feature-gif
   :alt: Material Setup


Pick the material, or select an object that uses it, then click:

``Walls``
  Ground dirt, stains under the top edges, worn corners and a tint per building.

``Windows / Doors``
  A different tint per window and per building.

``✕``
  Removes the setup and reconnects the original colour.

``Randomize Building IDs``
  Gives every building its own ID, so each one gets another tint. Works on the selected buildings, or on all of them when none is selected.

The amounts and colours are on the node group itself, in the Shader Editor.
