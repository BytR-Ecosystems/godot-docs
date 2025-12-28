.. _doc_beehave_first_behavior_tree:

Your first behavior tree
========================

This tutorial walks you through building a behavior tree for an enemy AI that
switches between attacking and patrolling based on player visibility.

Goal
----

The tree will make the enemy:

1. First try to attack the player if they're visible.
2. If the player isn't visible, fall back to patrolling behavior.

Setting up the scene
--------------------

Before creating the behavior tree, ensure you have:

1. An enemy scene with a CharacterBody2D or CharacterBody3D.
2. A player scene that the enemy will detect and chase.
3. The Beehave addon installed and enabled.

Creating the tree structure
---------------------------

Add a ``BeehaveTree`` node as a child of your enemy node. Then build the
following structure:

.. code-block:: text

    BeehaveTree
    └── SelectorComposite
        ├── SequenceComposite (Attack Branch)
        │   ├── IsPlayerVisible (Condition)
        │   ├── ChasePlayer (Action)
        │   └── AttackPlayer (Action)
        └── SequenceComposite (Patrol Branch)
            ├── MoveToPatrolPoint (Action)
            └── WaitAtPatrolPoint (Action)

The selector will first try the attack branch. If the player isn't visible,
the condition fails and the selector moves to the patrol branch.

Creating the condition node
---------------------------

Create a new script that extends ``ConditionLeaf``:

.. code-block:: gdscript

    extends ConditionLeaf
    class_name IsPlayerVisible

    @export var detection_range: float = 200.0
    @export var vision_angle: float = 45.0

    func tick(actor: Node, blackboard: Blackboard) -> int:
        var player = get_tree().get_first_node_in_group("player")
        if player == null:
            return FAILURE

        var distance = actor.global_position.distance_to(player.global_position)
        if distance > detection_range:
            return FAILURE

        var direction_to_player = (player.global_position - actor.global_position).normalized()
        var forward = Vector2.RIGHT.rotated(actor.rotation)
        var angle = forward.angle_to(direction_to_player)

        if abs(rad_to_deg(angle)) > vision_angle:
            return FAILURE

        # Store player position for other nodes to use
        blackboard.set_value("player_position", player.global_position)
        return SUCCESS

Creating action nodes
---------------------

Chase player action
~~~~~~~~~~~~~~~~~~~

.. code-block:: gdscript

    extends ActionLeaf
    class_name ChasePlayer

    @export var move_speed: float = 100.0
    @export var attack_range: float = 50.0

    func tick(actor: Node, blackboard: Blackboard) -> int:
        var player_pos = blackboard.get_value("player_position")
        if player_pos == null:
            return FAILURE

        var distance = actor.global_position.distance_to(player_pos)
        if distance <= attack_range:
            return SUCCESS

        var direction = (player_pos - actor.global_position).normalized()
        actor.velocity = direction * move_speed
        actor.move_and_slide()

        return RUNNING

Attack player action
~~~~~~~~~~~~~~~~~~~~

.. code-block:: gdscript

    extends ActionLeaf
    class_name AttackPlayer

    @export var attack_cooldown: float = 1.0
    var cooldown_timer: float = 0.0

    func tick(actor: Node, blackboard: Blackboard) -> int:
        if cooldown_timer > 0:
            cooldown_timer -= get_process_delta_time()
            return RUNNING

        # Perform attack
        print("Enemy attacks!")
        cooldown_timer = attack_cooldown
        return SUCCESS

Patrol behavior
~~~~~~~~~~~~~~~

.. code-block:: gdscript

    extends ActionLeaf
    class_name MoveToPatrolPoint

    @export var patrol_points: Array[Vector2] = []
    @export var move_speed: float = 50.0
    var current_point: int = 0

    func tick(actor: Node, blackboard: Blackboard) -> int:
        if patrol_points.is_empty():
            return FAILURE

        var target = patrol_points[current_point]
        var distance = actor.global_position.distance_to(target)

        if distance < 5.0:
            current_point = (current_point + 1) % patrol_points.size()
            return SUCCESS

        var direction = (target - actor.global_position).normalized()
        actor.velocity = direction * move_speed
        actor.move_and_slide()

        return RUNNING

Connecting to the enemy
-----------------------

In your enemy script, add the player to a group so the condition can find it:

.. code-block:: gdscript

    # In your player script's _ready() function
    func _ready():
        add_to_group("player")

Testing and debugging
---------------------

Run your game and observe the enemy behavior. Use Beehave's built-in debugger
(see :ref:`doc_beehave_debugging`) to visualize the tree execution in real-time.

Next steps
----------

Once functional, you can:

- Add more sophisticated conditions and actions.
- Experiment with decorators to modify behavior.
- Use the blackboard for more complex data sharing.
- Implement additional behavioral patterns from :ref:`doc_beehave_common_patterns`.
