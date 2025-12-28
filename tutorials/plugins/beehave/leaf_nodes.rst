.. _doc_beehave_leaf_nodes:

Leaf nodes
==========

Leaf nodes are the terminal nodes in a behavior tree. They have no children
and represent concrete actions or conditions that can be executed. These
components interact directly with the game world or check game state and
always return one of three statuses: ``SUCCESS``, ``FAILURE``, or ``RUNNING``.

Types of leaf nodes
-------------------

There are two primary types of leaf nodes:

- **Action nodes**: Modify game state by performing tasks.
- **Condition nodes**: Evaluate game state without changing it.

While Beehave provides foundational leaf node options, most implementations
require custom-built nodes tailored to individual game requirements.

Action leaf nodes
-----------------

ActionLeaf nodes represent concrete tasks that game entities execute, such as
gathering resources, attacking, or moving. They perform work and report outcomes.

Return values
~~~~~~~~~~~~~

ActionLeaf nodes should return a value depending on the result of the action:

- ``RUNNING``: The task remains in progress across multiple frames.
- ``SUCCESS``: The action completed as intended.
- ``FAILURE``: The action was interrupted or unsuccessful.

Example: Wood gathering
~~~~~~~~~~~~~~~~~~~~~~~

A character attempts to collect timber from nearby trees:

.. code-block:: gdscript

    extends ActionLeaf
    class_name GatherWood

    @export var gather_time: float = 2.0
    @export var wood_per_gather: int = 1

    var time_gathering: float = 0.0
    var target_tree: Node = null

    func tick(actor: Node, blackboard: Blackboard) -> int:
        # Find a tree if we don't have one
        if target_tree == null:
            target_tree = find_nearest_tree(actor)
            if target_tree == null:
                return FAILURE

        # Check if we're close enough to gather
        var distance = actor.global_position.distance_to(target_tree.global_position)
        if distance > 20.0:
            return FAILURE  # Too far, need to move first

        # Gather wood
        time_gathering += get_process_delta_time()
        if time_gathering >= gather_time:
            var inventory = blackboard.get_value("inventory", {})
            inventory["wood"] = inventory.get("wood", 0) + wood_per_gather
            blackboard.set_value("inventory", inventory)
            time_gathering = 0.0
            return SUCCESS

        return RUNNING

    func find_nearest_tree(actor: Node) -> Node:
        var trees = get_tree().get_nodes_in_group("trees")
        var nearest: Node = null
        var min_dist: float = INF
        for tree in trees:
            var dist = actor.global_position.distance_to(tree.global_position)
            if dist < min_dist:
                min_dist = dist
                nearest = tree
        return nearest

Example: Fishing
~~~~~~~~~~~~~~~~

A character positioned near water attempts to catch fish:

.. code-block:: gdscript

    extends ActionLeaf
    class_name Fish

    @export var catch_chance: float = 0.3
    @export var fishing_time: float = 3.0

    var time_fishing: float = 0.0

    func tick(actor: Node, blackboard: Blackboard) -> int:
        time_fishing += get_process_delta_time()

        if time_fishing >= fishing_time:
            time_fishing = 0.0
            if randf() < catch_chance:
                var fish_count = blackboard.get_value("fish", 0)
                blackboard.set_value("fish", fish_count + 1)
                return SUCCESS
            return FAILURE

        return RUNNING

    func interrupt(actor: Node, blackboard: Blackboard) -> void:
        time_fishing = 0.0

Condition leaf nodes
--------------------

ConditionLeaf nodes evaluate specific conditions without modifying game state.
They return ``SUCCESS`` if the condition is true, and ``FAILURE`` if false.

Unlike action nodes, condition nodes typically don't return ``RUNNING`` since
they evaluate state at a single point in time.

Return values
~~~~~~~~~~~~~

- ``SUCCESS``: The evaluated condition is true.
- ``FAILURE``: The evaluated condition is false.

Example: Health check
~~~~~~~~~~~~~~~~~~~~~

Check if the actor's health is above a threshold:

.. code-block:: gdscript

    extends ConditionLeaf
    class_name IsHealthAboveThreshold

    @export var threshold: float = 0.5

    func tick(actor: Node, blackboard: Blackboard) -> int:
        var current_health = blackboard.get_value("health", 100.0)
        var max_health = blackboard.get_value("max_health", 100.0)

        if current_health / max_health > threshold:
            return SUCCESS
        return FAILURE

Example: Attack range check
~~~~~~~~~~~~~~~~~~~~~~~~~~~

Check if the player is within attack range:

.. code-block:: gdscript

    extends ConditionLeaf
    class_name IsPlayerWithinAttackRange

    @export var attack_range: float = 50.0

    func tick(actor: Node, blackboard: Blackboard) -> int:
        var player = get_tree().get_first_node_in_group("player")
        if player == null:
            return FAILURE

        var distance = actor.global_position.distance_to(player.global_position)
        if distance <= attack_range:
            return SUCCESS
        return FAILURE

Example: Resource availability
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Check if the actor has enough resources:

.. code-block:: gdscript

    extends ConditionLeaf
    class_name HasEnoughResources

    @export var resource_name: String = "gold"
    @export var required_amount: int = 10

    func tick(actor: Node, blackboard: Blackboard) -> int:
        var inventory = blackboard.get_value("inventory", {})
        var current_amount = inventory.get(resource_name, 0)

        if current_amount >= required_amount:
            return SUCCESS
        return FAILURE

Best practices
--------------

Single responsibility
~~~~~~~~~~~~~~~~~~~~~

Keep each leaf node focused on a single task or condition. This makes them
more reusable across different behavior trees.

Use the blackboard
~~~~~~~~~~~~~~~~~~

Store and retrieve shared data through the blackboard rather than direct
references. This keeps nodes decoupled and flexible.

Handle interrupts
~~~~~~~~~~~~~~~~~

Override the ``interrupt()`` method in action nodes that maintain state
across ticks to properly clean up when the node is interrupted:

.. code-block:: gdscript

    func interrupt(actor: Node, blackboard: Blackboard) -> void:
        # Reset any timers or state
        time_elapsed = 0.0
        target = null
