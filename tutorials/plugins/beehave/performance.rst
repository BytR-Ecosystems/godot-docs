.. _doc_beehave_performance:

Performance optimization
========================

This guide explains how to monitor and optimize the performance of your
Beehave behavior trees.

Monitoring performance
----------------------

Beehave integrates with Godot's built-in performance monitoring system. To
track Beehave's efficiency:

1. Navigate to the **Debugger** at the bottom of the Godot editor.
2. Click on the **Monitors** tab.
3. Look for Beehave-specific metrics.

Available metrics
-----------------

Three key performance indicators are tracked:

Tree processing time
~~~~~~~~~~~~~~~~~~~~

Measures how long each behavior tree takes to execute per frame. High values
indicate trees that may need optimization.

Total tree count
~~~~~~~~~~~~~~~~

Shows the number of Beehave nodes present in your scene. Useful for
understanding the scale of your AI system.

Active trees
~~~~~~~~~~~~

Indicates which behavior trees are currently enabled and running. Trees that
are disabled don't consume processing time.

Selective monitoring
--------------------

Scenes with numerous behavior trees can overwhelm the monitoring system. To
manage this, you can selectively enable custom monitoring on specific trees
rather than tracking all of them simultaneously.

To enable monitoring on a specific tree:

.. code-block:: gdscript

    @onready var beehave_tree = $BeehaveTree

    func _ready():
        beehave_tree.custom_monitor = true

This targeted approach prevents performance data overload while still allowing
you to inspect individual tree efficiency when needed.

Optimization strategies
-----------------------

Use appropriate composite variants
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Choose the right composite node variant for your needs:

- Use ``SequenceStarComposite`` and ``SelectorStarComposite`` when you don't
  need to re-evaluate completed nodes. This avoids unnecessary processing.
- Use reactive variants (``SequenceReactiveComposite``, ``SelectorReactiveComposite``)
  only when you need to respond to changing conditions.

.. code-block:: text

    # More efficient for static sequences
    SequenceStarComposite
    ├── FindTarget      # Only runs once until it succeeds
    ├── MoveToTarget    # Runs until complete
    └── AttackTarget    # Runs until complete

Reduce condition complexity
~~~~~~~~~~~~~~~~~~~~~~~~~~~

Keep condition nodes simple and fast:

.. code-block:: gdscript

    # Good - simple distance check
    extends ConditionLeaf

    func tick(actor: Node, blackboard: Blackboard) -> int:
        var target = blackboard.get_value("target")
        if target == null:
            return FAILURE
        var distance = actor.global_position.distance_squared_to(target.global_position)
        if distance < 10000:  # Use squared distance to avoid sqrt
            return SUCCESS
        return FAILURE

    # Avoid - complex calculations every tick
    extends ConditionLeaf

    func tick(actor: Node, blackboard: Blackboard) -> int:
        # Don't do expensive raycasts or pathfinding every tick
        var path = calculate_full_path()  # Expensive!
        if path.size() > 0:
            return SUCCESS
        return FAILURE

Cache expensive calculations
~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Store results of expensive operations in the blackboard:

.. code-block:: gdscript

    extends ActionLeaf
    class_name UpdatePathPeriodically

    @export var update_interval: float = 0.5
    var time_since_update: float = 0.0

    func tick(actor: Node, blackboard: Blackboard) -> int:
        time_since_update += get_process_delta_time()

        if time_since_update >= update_interval:
            time_since_update = 0.0
            var path = calculate_expensive_path()
            blackboard.set_value("cached_path", path)

        return SUCCESS

Disable inactive trees
~~~~~~~~~~~~~~~~~~~~~~

Disable behavior trees for entities that don't need AI processing:

.. code-block:: gdscript

    extends CharacterBody2D

    @onready var beehave_tree = $BeehaveTree
    @export var activation_distance: float = 500.0

    func _process(delta):
        var player = get_tree().get_first_node_in_group("player")
        if player:
            var distance = global_position.distance_to(player.global_position)
            beehave_tree.enabled = distance < activation_distance

Use appropriate tick rates
~~~~~~~~~~~~~~~~~~~~~~~~~~

Not all AI needs to run every frame. Use manual tick mode for less frequent
updates:

.. code-block:: gdscript

    extends Node

    @onready var beehave_tree = $BeehaveTree
    @export var ticks_per_second: float = 10.0

    var tick_accumulator: float = 0.0

    func _ready():
        beehave_tree.process_mode = BeehaveTree.ProcessMode.MANUAL

    func _process(delta):
        tick_accumulator += delta
        var tick_interval = 1.0 / ticks_per_second

        if tick_accumulator >= tick_interval:
            tick_accumulator -= tick_interval
            beehave_tree.tick()

Limit parallel complexity
~~~~~~~~~~~~~~~~~~~~~~~~~

Avoid deeply nested SimpleParallel nodes. Each parallel layer adds complexity:

.. code-block:: text

    # Avoid deep parallel nesting
    SimpleParallel
    ├── SimpleParallel         # Adds complexity
    │   ├── SimpleParallel     # Even more complexity
    │   │   └── ...
    │   └── ...
    └── ...

    # Better - flatten where possible
    SimpleParallel
    ├── MainBehavior
    └── SequenceComposite
        ├── SecondaryAction1
        └── SecondaryAction2

Profiling tips
--------------

1. **Isolate problematic trees**: Disable trees one by one to identify which
   ones cause performance issues.

2. **Check tick counts**: Log how many ticks each tree processes per second.

3. **Monitor memory**: Watch for blackboard values that grow unbounded.

4. **Test at scale**: Performance issues often only appear with many active
   AI entities.

5. **Profile in release builds**: Debug builds can be significantly slower
   than release builds.
