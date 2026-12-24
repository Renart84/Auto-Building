Config
======

Global settings of the selected building, plus maintenance tools. You rarely need this panel, but it is the first place to look when something doesn't behave.

.. image:: images/panel_config.png
   :alt: Config panel
   :width: 420px


Tools and global switches
-------------------------

``Update All Buildings``
  Updates **every** Auto-Building modifier in the file to the version of the installed add-on. Settings are kept. To merge duplicated parts and ID materials, use **Setup › Merge Duplicates**.

``Master Seed``
  One seed added to all the other seeds: a new random version of the whole building in one click.

``Realize Instances``
  Turns every instance into real geometry. Needed before a classic **Apply** of the modifier (see :doc:`baking`). Leave it off while working: instances are much lighter.


Attributes
----------

The vertex groups the building reads, and the attributes it writes for your shaders (with an **Attribute** node) or other modifiers. :doc:`piece-tools` can plug them into your materials for you.

.. image:: images/panel_config_attributes.png
   :alt: Attributes
   :width: 420px

``Input Vertex Groups``
  The groups used by :doc:`facade` › Instancing on Vertex, :doc:`supports` and :doc:`pipes`. Pick any group of the mesh. **Add Missing Vertex Groups** creates the ones that don't exist yet.

``UV Map``
  Name of the UV map generated on the walls and roofs.

``Height`` / ``Top Edge``
  Height of each point, and a mask of the top edges of the walls (for dirt or moss on top).

``Corner Outer`` / ``Corner Inner``
  Masks of the outer and inner corners (for worn corners).

``Walls Top Edges`` / ``Walls Bottom Edges``
  Masks along the top and bottom edges of the walls.

``Window ID``
  A random value per window instance, to vary lit windows or curtains.

``Building ID`` / ``Building ID Seed``
  A random value (0–1), stable and unique per building. Plug it in a Color Ramp to vary colours from one building to the next. Change the seed, or the Master Seed, to reshuffle it. **Tools › Material Setup › Randomize Building IDs** does it for many buildings at once.

``Distance to Cut``
  Distance to the hole made by :doc:`destruction`.


Material System
---------------

The list of **ID materials** the system reads: ``ID_Boolean``, ``ID_BaseA``–``D``, ``ID_WallA``–``J``, ``ID_RoofFlat``, ``ID_RoofSlope``, ``ID_Decals`` and ``ID_None``. See :doc:`id-materials`.

.. warning::
   The faces of your building, and the boolean shapes of your parts, must use **these exact materials**. A copy such as ``ID_WallA.001`` is ignored and nothing appears. Click **Setup › Merge Duplicates**, or pick the right material here.


LOD
---

A built-in level of detail system, for game engines and big scenes.

``LOD Enable``
  Turns the LOD system on.

``LOD Mode``
  **Auto** picks the level from the distance between the building and the **scene camera**, also while rendering an animation. **LOD 0** to **LOD 3** force one level: 0 is full detail, 3 the lightest.

``LOD Distance 1`` / ``2`` / ``3``
  Distances where the building switches to the next level in Auto mode.

.. note::
   Auto needs the add-on enabled and a camera in the scene. Without a camera, buildings keep full detail.

.. tip::
   For a game export, force each LOD level, export, and name the files ``_LOD0``, ``_LOD1``… for the engine. See :doc:`game-engine`.


Trim settings
-------------

The angle that decides whether an edge is a **horizontal** or a **vertical** trim lives in **Trims › Settings › H/V Threshold** (see :doc:`trims`).
