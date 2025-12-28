.. _doc_beehave:

Beehave - Behavior Trees
========================

Beehave is a powerful addon for Godot Engine that enables you to create robust
AI systems using behavior trees. It simplifies designing complex NPC behaviors
and boss battles through adaptive AI systems.

.. note::

    Beehave is a community addon and not part of the official Godot Engine.
    For the latest version and updates, visit the
    `Beehave GitHub repository <https://github.com/bitbrain/beehave>`_.

Key features
------------

- **Node-based architecture**: Build behavior trees directly within your Godot
  scene tree and attach them to any node.
- **Debug view**: A dedicated runtime debugger in the Godot editor helps
  visualize and understand behavior tree execution.
- **Performance monitoring**: Built-in monitors track behavior tree performance
  to maintain optimal framerates.
- **Test coverage**: Comprehensive unit test automation ensures code reliability.

Installation
------------

1. Download the latest release from the
   `Beehave GitHub releases <https://github.com/bitbrain/beehave/releases>`_.
2. Extract the ``beehave`` folder into your project's ``addons/`` directory.
3. Enable it via **Project > Project Settings > Plugins**.

.. toctree::
   :maxdepth: 1
   :name: toc-tutorials-beehave

   behavior_trees_intro
   core_concepts
   first_behavior_tree
   blackboard
   leaf_nodes
   composites
   decorators
   common_patterns
   debugging
   performance
