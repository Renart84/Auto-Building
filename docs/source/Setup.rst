Setup Panel
===========

The **Setup** panel sits at the top of the Auto-Building tab. It creates new buildings and holds the everyday switches.

.. image:: images/panel_setup.png
   :alt: Setup panel
   :width: 420px


The buttons change with the selection, so you only see what is useful. The picture shows two buildings selected.


Creating a building
-------------------

``Create Auto-Building`` / ``Add Auto-Building``
  With nothing selected, creates a cube ready to edit. With meshes selected, adds the Auto-Building modifier, all the ``ID_`` material slots and the needed vertex groups to them, and puts their origin at the bottom.

``Create Auto-Base`` / ``Add Auto-Base``
  Same for :doc:`autobase`. With nothing selected, it creates a single-face plane that grows into a whole building base.

``?``
  Opens this documentation.

A button is greyed out when every selected mesh already has that system.

.. tip::
   Any mesh can become a building: select your own blockout and click **Add Auto-Building**. You can also start from a preset of the Asset Browser (see :doc:`installation`).


Everyday switches
-----------------

These appear once a building is selected.

``Fast mode``
  Turns off the heaviest features for a fast viewport while you model. It turns red when on, so you don't forget it before rendering.

``Apply Modifier``
  Turns the building into real objects **without losing the instancing**: the shell becomes a mesh, and every placed piece becomes a child object sharing its mesh with the identical pieces. A hidden backup of the original is kept in the ``AB_APPLY_BACKUP`` collection. See :doc:`baking`.


Several buildings
-----------------

These appear when the scene has more than one building.

``Fast Mode All``
  Turns Fast mode on or off for every building in the scene.

``Copy to Selected``
  Copies all the settings of the active building to the other selected ones. Their shape and assigned faces don't change. With **Keep Their Seed** (in Adjust Last Operation), each one keeps its own random variation.


Helpers
-------

These only appear when they are needed.

``Add Missing ID Materials``
  Adds the ID materials the building has no slot for. Existing slots and faces don't change.

``Merge Duplicates``
  Dragging in several presets brings a new copy of their parts each time (``Door.001``, ``Door.002``…). This makes all buildings share one copy again: collections, materials, ID materials, textures and node groups. Only identical copies are merged; anything you edited is kept.

``Update All Buildings``
  Appears when buildings in the file were made with an older version. See :doc:`installation`.

``Preset Library``
  Adds the folder of the Presets file to the Asset Browser. See :doc:`installation`.


Assign Boolean Faces
--------------------

For your own parts (windows, doors…): the faces that should **cut a hole** in the wall need the ``ID_Boolean`` material.

Select the part (an object **without** the Auto-Building modifier), enter **Edit Mode** in face select mode, select the faces and click **Assign Boolean Faces**. The material slot is added if needed.

.. image:: images/panel_setup_boolean.png
   :alt: Assign Boolean Faces in Edit Mode
   :width: 420px

See :ref:`part-booleans` for how to model the cutting shape.
