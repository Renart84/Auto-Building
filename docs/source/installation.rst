Installation
============

.. _installation:

Add-on
------

Auto-Building is a Blender **extension** (a ``.zip`` file). **Requires Blender 5.0 or newer.**

1. Open **Edit › Preferences › Get Extensions**.
2. Click the **⌄** menu in the top-right corner and choose **Install from Disk…**
3. Pick the Auto-Building ``.zip``. The add-on is enabled right away.

.. tip::
   You can also **drag and drop** the ``.zip`` into the Blender window.

A new **Auto-Building** tab appears in the 3D Viewport sidebar (``N``). It shows the settings of the selected building.

.. image:: images/panel_overview.png
   :alt: The Auto-Building tab in the sidebar

.. note::
   Auto-Building runs entirely on Geometry Nodes. The add-on is the interface: it adds the panels, the assignment buttons and the export tools. A building opened without the add-on still works through its modifier.


Updating
--------

1. Install the new ``.zip`` the same way; it replaces the old version.
2. In a file made with an older version, select a building and click **Update All Buildings** in the **Setup** panel (also in **Config**). Every building in the file is switched to the new node tree, with its settings.

**Coming from 1.x:** the system was rebuilt, so save a copy of the file first and check each building after the update.

- **Walls, windows and trims** keep their collections.
- **Roof tiles** can disappear: pick a **Roof Style** again.
- **Gutters** can appear on the wrong edges: set **Limit to Trim**, or turn the gutter off.
- **Auto-Base** can get taller: set **Building Height** again.

.. warning::
   Blender 5.2 can crash while opening a file made with Auto-Building 1.3. Open it in Blender 5.1, click **Update All Buildings**, save, then open the new file in 5.2.


Asset Browser presets
---------------------

Ready-made buildings, their parts, and styled versions of the :doc:`auto-tools` come in the **Auto-Building Presets** ``.blend`` file. They are marked as assets, so you can drag them into any scene.

1. Copy the Presets file into a folder of your choice, with everything that comes with it.
2. Click **Setup › Preset Library** and pick that folder.
3. In an **Asset Browser** editor, pick the new library.

The catalogs on the left sort the assets: **Buildings** by style, **Parts** by kind (walls, trims, roof…), and **Structures** for platforms, fences, pipes and cables.

.. image:: images/AssetBrowser.jpg
   :alt: Presets in the Asset Browser

Drop a preset in the scene and edit it, or use it as a reference for your own style.

.. tip::
   To add the library by hand instead, use **Edit › Preferences › File Paths › Asset Libraries** and set its import method to **Append**. With Link or Pack, the buildings can't be edited.

After dragging in several presets, click **Setup › Merge Duplicates** if it appears: the buildings then share the same parts again.
