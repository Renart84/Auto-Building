Auto Tools
==========

Fourteen standalone generators, for everything around the building and for meshes that are not buildings: platforms, fences, cables, ivy, leaks… Each one is a **single modifier** that works on any mesh or curve, with or without Auto-Building.

.. image:: images/panel_tools_auto.png
   :alt: Auto Tools panel
   :width: 420px

You find them in **Tools › Auto Tools**.


Adding a tool
-------------

- **With objects selected**, a click adds the tool to all of them as a modifier.
- **With nothing selected**, it adds a ready-made example at the 3D cursor, a good way to discover a tool.

The settings are in the **Modifiers** tab of the Properties editor. Your mesh stays editable: move a vertex and the result follows.

.. note::
   Auto-Roof and Auto-Wall bring the **ID materials** they need. On a plain mesh Auto-Wall uses the vertical faces; on a mesh that already has materials, assign ``ID_WallA`` to the faces you want.


The tools
---------

.. list-table::
   :header-rows: 1
   :widths: 24 22 54

   * - Tool
     - Works on
     - Makes
   * - :ref:`Auto-Roof <auto-roof>`
     - Mesh
     - Flat and slope roofs, with tiles, parapet, ridge and beams
   * - :ref:`Auto-Wall <auto-wall>`
     - Mesh
     - Windows, doors or panels on faces
   * - :ref:`Auto-Trim <auto-trim>`
     - Mesh edges
     - Trims, mouldings and corner pieces
   * - :ref:`Auto-Pipe <auto-pipe>`
     - Mesh
     - Pipes routed over the walls
   * - :ref:`Auto-Ivy <auto-ivy>`
     - Mesh
     - Climbing vines and leaves
   * - :ref:`Auto-Destroy <auto-destroy>`
     - Closed mesh
     - A broken hole, with structure and debris
   * - :doc:`Auto-Platform <auto-platform>`
     - Mesh
     - Decks, stairs, bridges, with railings and supports
   * - :ref:`Auto-Fence <auto-fence>`
     - Curve or mesh edges
     - Fences, railings, walls with posts
   * - :ref:`Auto-Cable <auto-cable>`
     - Curve or mesh edges
     - Hanging cables and ropes, with poles
   * - :ref:`Auto-Pipe_Curve <auto-pipe-curve>`
     - Curve or mesh edges
     - Large pipes with joints and flanges
   * - :ref:`Auto-Net <auto-net>`
     - Mesh
     - Rope nets
   * - :ref:`Auto-Fabric <auto-fabric>`
     - Mesh faces
     - Awnings, tarps, market stalls
   * - :ref:`Auto-Scatter <auto-scatter>`
     - Mesh faces
     - Rubble and other pieces on a surface
   * - :ref:`Auto-Leak <auto-leak>`
     - Mesh or building
     - Dirt and rust stains running down from edges


.. _auto-tools-pieces:

Using your own pieces
---------------------

Platform, Fence, Pipe_Curve, Net and Scatter come with simple grey **default pieces**, so you see a result right away. They are added to the scene in the **Auto-Tools Parts** collection, laid out next to your object. The collection does not render.

Two ways to change the look:

- **Edit the default piece.** Model on it directly; every copy placed by the tool updates.
- **Swap the collection.** Put your own objects in a collection and pick it in the modifier. With several objects, one is picked at random.

.. tip::
   Looking at how a default piece is built, its size, origin and direction, is the quickest way to model your own.


Presets
-------

The Presets file has styled versions of these tools, ready to drag from the Asset Browser: see the **Structures** catalog. They use the same modifiers, so you can edit their mesh and settings, or take only their pieces.

.. image:: images/tools/presets_fences.jpg
   :alt: Fence presets


.. _auto-tools-remove:

Removing a tool
---------------

Select the objects and click **Remove** below the grid. With several tools on the object you get one button for each, plus **Remove All Auto Tools**.

It takes away the modifier **and what the tool brought in**: materials and slots, UV map, collections, node groups, textures, and the ready-made example itself.

These are kept:

- anything another object or tool still uses,
- your own objects and collections,
- default pieces whose shape you edited,
- an example whose mesh you edited.
