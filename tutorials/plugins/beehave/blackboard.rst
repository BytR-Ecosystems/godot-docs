.. _doc_beehave_blackboard:

The blackboard system
=====================

The blackboard serves as a centralized data repository in behavior trees,
enabling nodes to store and share data between multiple nodes while maintaining
consistency across game characters and objects.

Core concept
------------

A blackboard is essentially a key-value store that all nodes in a behavior tree
can access. This allows nodes to communicate without being directly connected,
making your behavior trees more modular and maintainable.

Key features
------------

Centralized management
~~~~~~~~~~~~~~~~~~~~~~

Blackboards organize data storage without requiring direct variable passing
between nodes. All nodes can access and modify the same information
consistently.

Synchronization
~~~~~~~~~~~~~~~

The system ensures data remains consistent across all nodes, enabling
coordinated behaviors among multiple game characters or objects.

Basic usage
-----------

Each ``BeehaveTree`` manages its own blackboard by default. You can access it
from any node's ``tick()`` function:

.. code-block:: gdscript

    extends ActionLeaf

    func tick(actor: Node, blackboard: Blackboard) -> int:
        # Read a value
        var target = blackboard.get_value("target_position")

        # Write a value
        blackboard.set_value("last_seen_position", actor.global_position)

        return SUCCESS

Shared blackboards
------------------

You can create shared blackboard instances referenced across multiple trees.
This is useful when multiple AI entities need to share information.

Creating a shared blackboard
~~~~~~~~~~~~~~~~~~~~~~~~~~~~

1. Add a ``Blackboard`` node to your scene.
2. Reference it from multiple ``BeehaveTree`` nodes.

.. code-block:: gdscript

    # In your scene setup script
    @onready var shared_blackboard = $Blackboard

    func _ready():
        $Enemy1/BeehaveTree.blackboard = shared_blackboard
        $Enemy2/BeehaveTree.blackboard = shared_blackboard

Custom blackboard names
~~~~~~~~~~~~~~~~~~~~~~~

You can use custom naming for scope isolation. Changes to custom-named
blackboards only affect trees using that specific identifier:

.. code-block:: gdscript

    blackboard.set_value("patrol_target", position, "squad_alpha")

Initialization approaches
-------------------------

Custom blackboard class
~~~~~~~~~~~~~~~~~~~~~~~

Extend the Blackboard class and set initial values in ``_ready()``:

.. code-block:: gdscript

    extends Blackboard
    class_name EnemyBlackboard

    func _ready():
        set_value("aggression_level", 0.5)
        set_value("patrol_speed", 50.0)
        set_value("chase_speed", 100.0)

Shared blackboard node
~~~~~~~~~~~~~~~~~~~~~~

Create a blackboard in your scene and inject it into scripts:

.. code-block:: gdscript

    # Main scene script
    @onready var enemy_data = $EnemyBlackboard

    func _ready():
        enemy_data.set_value("player_last_known_position", Vector2.ZERO)
        enemy_data.set_value("alert_level", 0)

Editor properties
~~~~~~~~~~~~~~~~~

You can also directly configure values in the Inspector when selecting a
Blackboard node, allowing for quick setup without code.

Practical applications
----------------------

Health tracking
~~~~~~~~~~~~~~~

.. code-block:: gdscript

    extends ConditionLeaf
    class_name IsHealthLow

    @export var health_threshold: float = 0.3

    func tick(actor: Node, blackboard: Blackboard) -> int:
        var current_health = blackboard.get_value("health", 1.0)
        var max_health = blackboard.get_value("max_health", 1.0)

        if current_health / max_health < health_threshold:
            return SUCCESS
        return FAILURE

Target management
~~~~~~~~~~~~~~~~~

.. code-block:: gdscript

    extends ActionLeaf
    class_name FindNearestEnemy

    func tick(actor: Node, blackboard: Blackboard) -> int:
        var enemies = get_tree().get_nodes_in_group("enemies")
        var nearest: Node = null
        var nearest_distance: float = INF

        for enemy in enemies:
            var distance = actor.global_position.distance_to(enemy.global_position)
            if distance < nearest_distance:
                nearest_distance = distance
                nearest = enemy

        if nearest:
            blackboard.set_value("target", nearest)
            blackboard.set_value("target_distance", nearest_distance)
            return SUCCESS

        return FAILURE

Quest progress
~~~~~~~~~~~~~~

Blackboards can track quest states across interconnected game systems:

.. code-block:: gdscript

    # Quest manager sets values
    quest_blackboard.set_value("quest_stage", 2)
    quest_blackboard.set_value("items_collected", 3)
    quest_blackboard.set_value("items_needed", 5)

    # NPC behavior checks quest progress
    extends ConditionLeaf
    class_name IsQuestComplete

    func tick(actor: Node, blackboard: Blackboard) -> int:
        var collected = blackboard.get_value("items_collected", 0)
        var needed = blackboard.get_value("items_needed", 1)

        if collected >= needed:
            return SUCCESS
        return FAILURE
