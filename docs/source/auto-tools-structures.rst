Tools for Structures
====================

Fences, cables, pipes, nets, cloth, rubble and leaks.

.. image:: images/tools/presets_others.jpg
   :alt: Presets of the structure tools


.. _auto-fence:

Auto-Fence
----------

.. image:: images/tools/auto_fence.gif
   :class: feature-gif
   :alt: Auto-Fence


Fences, railings, or whole walls with towers, along a curve or the edges of a mesh. On a mesh it follows loose and border edges; turn on ``All Edges`` for the others.

``Fence › Collection`` / ``Spacing`` / ``Height`` / ``Fit``
  The pieces, the distance between them, and Fit to fill each side exactly.

``Deform`` / ``Deform on Slopes`` / ``Keep Vertical``
  Bends the pieces along the line and up slopes, with uprights kept straight. Rails are mitred at sharp corners.

``Posts``
  Post collection, on every corner sharper than ``Min Angle`` and along curves at ``Min Spacing``.

``Transform``
  Random movement, rotation and scale. Turn off Deform to see it on each piece.


.. _auto-cable:

Auto-Cable
----------

.. image:: images/tools/auto_cable.gif
   :class: feature-gif
   :alt: Auto-Cable


Hangs cables between the points of a curve. Each point is a pole or an anchor.

``Count`` / ``Width`` / ``Sag`` / ``Sag Variation``
  Number of cables, how far apart they are, and how low they hang.

``Follow Curve``
  Keeps the shape you drew instead of hanging straight between the points, for ropes on the ground or coils.

``Loose Cables``
  Thinner extra cables placed at random.

``Poles and Ends``
  A collection placed on every point, or ``Only on Ends``: poles, hooks, knots.

``Movement``
  ``Wind`` swings the cables while the timeline plays.


.. _auto-pipe-curve:

Auto-Pipe_Curve
---------------

.. image:: images/tools/auto_pipe_curve.gif
   :class: feature-gif
   :alt: Auto-Pipe_Curve


One large pipe along the path you draw. For many pipes placed automatically on walls, use :ref:`Auto-Pipe <auto-pipe>`.

``Radius`` / ``Bend Radius``
  Thickness, and roundness of the corners.

``Joints``
  A joint before and after each bend, and along straight parts with ``Joint Spacing``. Pick your own joint, or leave the collection empty for the **Built-in Flange** with bolts.

``Ends`` / ``Piece Radius``
  Pieces on both ends. Piece Radius is the pipe radius your pieces were modeled for: they are resized from it.


.. _auto-net:

Auto-Net
--------

.. image:: images/tools/auto_net.gif
   :class: feature-gif
   :alt: Auto-Net


A rope on every edge of a mesh, with a knot on each crossing. Shape the mesh as the net should hang.

``Subdivision`` / ``Smooth``
  Smaller squares, and a rounder shape.

``Radius`` / ``Knots``
  Thickness of the rope, and the knot pieces.


.. _auto-fabric:

Auto-Fabric
-----------

.. image:: images/tools/auto_fabric.gif
   :class: feature-gif
   :alt: Auto-Fabric


Hangs cloth from flat faces, without a simulation. The corners of each face are the fixing points.

``Sag`` / ``Edge Sag``
  How low the middle and the edges hang.

``Folds`` / ``Fold Count`` / ``Wrinkles``
  Tension folds around the corners, and small waves.

``Side Flap`` / ``Flap Wave``
  The strip hanging down along the edges.


.. _auto-scatter:

Auto-Scatter
------------

.. image:: images/tools/auto_scatter.gif
   :class: feature-gif
   :alt: Auto-Scatter


Spreads pieces over a surface: rubble, leaves, props.

``Density`` / ``Min Distance``
  How many pieces, and the space kept between them.

``Clumping`` / ``Clump Size``
  Gathers the pieces in groups.

``Max Slope`` / ``Edge Margin``
  Skips steep faces and keeps away from the borders.

``Avoid Collection``
  Keeps pieces away from these objects. With ``Only Near`` it does the opposite, for debris around a wall.


.. _auto-leak:

Auto-Leak
---------

.. image:: images/tools/auto_leak.gif
   :class: feature-gif
   :alt: Auto-Leak


Dirt and rust stains that start under sharp edges and run down, plus dirt rising from the ground. It also works on an Auto-Building.

The stains are added **inside the materials** of the object, in front of their Principled BSDF. Your textures stay as they are.

``Leak Length`` / ``Ground Height`` / ``Strength``
  Length of the stains, height of the ground dirt, and overall amount.

``Edge Angle``
  Edges sharper than this start a leak.

``Update Leak Materials``
  In the Auto Tools panel. Click it after assigning **new materials** to the object, so they get the stains too.

.. note::
   Removing Auto-Leak also takes the stains out of the materials, unless another object with Auto-Leak still uses them.
