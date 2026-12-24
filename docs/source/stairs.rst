Stairs
======

Turns ramps of the base mesh into steps. Model a **sloped face that starts at the ground**, in front of a door for example, and the stairs appear on it.

.. image:: images/tools/stairs.gif
   :class: feature-gif
   :alt: Stairs


``Enable``
  Turns the stairs on. When off, the ramp is treated like any other slope, and can receive a roof.

``Step Height``
  Target height of one step. The ramp is divided into whole steps of about this height.

``Min Slope`` / ``Max Slope``
  Faces flatter than the first stay ramps or floors. Faces steeper than the second are not stairs.

``Ground Tolerance``
  How close the bottom of the ramp must be to the lowest point of the building. Raise it when a ramp starts a little higher.

``UV Scale``
  Texture size on the steps. They use the material of the **Flat** roof.

.. tip::
   For stairs with a railing, or stairs away from a building, use :doc:`auto-platform`.
