.. _doc_beehave_common_patterns:

Common patterns
===============

This page covers advanced patterns for implementing sophisticated AI behaviors
through behavior trees. These patterns can be combined to create complex,
believable artificial intelligence.

Guard pattern
-------------

A guard pattern uses a condition to protect the execution of a subtree,
ensuring it only runs when appropriate.

.. code-block:: text

    SequenceComposite
    ├── HasEnoughMana  # Guard condition
    └── CastSpell      # Protected action

The action only executes if the guard condition passes. This prevents wasted
processing and ensures prerequisites are met.

Memory pattern
--------------

Uses the blackboard to store information between ticks, preventing AI from
forgetting important details like player positions.

.. code-block:: gdscript

    extends ActionLeaf
    class_name RememberPlayerPosition

    func tick(actor: Node, blackboard: Blackboard) -> int:
        var player = get_tree().get_first_node_in_group("player")
        if player:
            blackboard.set_value("last_known_player_pos", player.global_position)
            blackboard.set_value("player_seen_time", Time.get_ticks_msec())
            return SUCCESS
        return FAILURE

.. code-block:: gdscript

    extends ActionLeaf
    class_name GoToLastKnownPosition

    func tick(actor: Node, blackboard: Blackboard) -> int:
        var last_pos = blackboard.get_value("last_known_player_pos")
        if last_pos == null:
            return FAILURE

        var seen_time = blackboard.get_value("player_seen_time", 0)
        var current_time = Time.get_ticks_msec()

        # Memory fades after 10 seconds
        if current_time - seen_time > 10000:
            blackboard.erase_value("last_known_player_pos")
            return FAILURE

        # Move to remembered position
        # ... movement logic ...
        return RUNNING

Cooldown pattern
----------------

Implements action delays using a Cooldown decorator to prevent ability spam
and create combat rhythm.

.. code-block:: text

    SelectorComposite
    ├── SequenceComposite
    │   ├── IsSpecialReady
    │   └── Cooldown (wait_time: 10.0)
    │       └── UseSpecialAttack
    └── Cooldown (wait_time: 1.0)
        └── UseBasicAttack

Parallel activity pattern
-------------------------

Employs SimpleParallel to enable background tasks simultaneously with primary
objectives, making NPC behavior feel more natural.

.. code-block:: text

    SimpleParallel
    ├── WalkToDestination (Primary)
    └── SelectorComposite (Secondary)
        ├── SequenceComposite
        │   ├── SeesFriend
        │   └── WaveAtFriend
        └── LookAround

The NPC walks while optionally waving at friends or looking around.

Random selection pattern
------------------------

Uses SelectorRandomComposite to randomly choose between valid options,
increasing unpredictability and preventing mechanical repetition.

.. code-block:: text

    SelectorRandomComposite
    ├── TauntPlayer
    ├── CirclePlayer
    ├── FakeAttack
    └── RealAttack

Limited retry pattern
---------------------

Restricts operation attempts to prevent infinite loops.

.. code-block:: text

    SequenceComposite
    ├── Limiter (limit: 3)
    │   └── TryOpenDoor
    └── Succeeder
        └── AlertPlayer  # Alert even if door couldn't be opened

Time-limited pattern
--------------------

Restricts action duration to prevent endless pursuits or searches.

.. code-block:: text

    SequenceComposite
    ├── SpotIntruder
    └── TimeLimiter (wait_time: 30.0)
        └── ChaseIntruder  # Give up after 30 seconds

State machine pattern
---------------------

Implements distinct behavioral modes through Selectors with blackboard state
tracking.

.. code-block:: gdscript

    extends ActionLeaf
    class_name SetState

    @export var state_name: String = "idle"

    func tick(actor: Node, blackboard: Blackboard) -> int:
        blackboard.set_value("current_state", state_name)
        return SUCCESS

.. code-block:: text

    SelectorComposite
    ├── SequenceComposite (Combat State)
    │   ├── IsState("combat")
    │   └── CombatBehavior
    ├── SequenceComposite (Patrol State)
    │   ├── IsState("patrol")
    │   └── PatrolBehavior
    └── SequenceComposite (Idle State)
        ├── IsState("idle")
        └── IdleBehavior

UntilFail loop pattern
----------------------

Repeats behaviors until failure occurs, useful for continuous tasks like
resource gathering.

.. code-block:: text

    SequenceComposite
    ├── UntilFail
    │   └── SequenceComposite
    │       ├── FindNearbyResource
    │       ├── MoveToResource
    │       └── GatherResource
    └── ReturnToBase  # When no more resources

Complex scenario examples
-------------------------

Stealth enemy AI
~~~~~~~~~~~~~~~~

.. code-block:: text

    SelectorReactiveComposite
    ├── SequenceComposite (Alert Phase)
    │   ├── IsAlertLevel("high")
    │   ├── Cooldown (wait_time: 0.5)
    │   │   └── CallForBackup
    │   └── AggressivePursuit
    ├── SequenceComposite (Suspicious Phase)
    │   ├── IsAlertLevel("medium")
    │   ├── TimeLimiter (wait_time: 15.0)
    │   │   └── InvestigateDisturbance
    │   └── SetState("patrol")
    └── SequenceComposite (Patrol Phase)
        ├── IsAlertLevel("low")
        └── SimpleParallel
            ├── PatrolRoute (Primary)
            └── ScanForThreats (Secondary)

Team coordination
~~~~~~~~~~~~~~~~~

Using shared blackboards for team behavior:

.. code-block:: text

    SequenceComposite
    ├── Inverter
    │   └── IsTeammateAttacking  # Check shared blackboard
    ├── SetBlackboardValue("is_attacking", true)
    ├── AttackPlayer
    └── SetBlackboardValue("is_attacking", false)

Delayed reactions
~~~~~~~~~~~~~~~~~

Creating more realistic AI that doesn't react instantly:

.. code-block:: text

    SequenceComposite
    ├── SpotPlayer
    ├── Delayer (wait_time: 0.5)  # Recognition delay
    │   └── SetAlertState
    └── ReactToPlayer

Fallback chains
~~~~~~~~~~~~~~~

Multiple fallback options for robust behavior:

.. code-block:: text

    SelectorComposite
    ├── SequenceComposite
    │   ├── HasRangedWeapon
    │   ├── HasAmmo
    │   └── RangedAttack
    ├── SequenceComposite
    │   ├── HasMeleeWeapon
    │   └── MeleeAttack
    ├── SequenceComposite
    │   ├── CanPickUpWeapon
    │   └── PickUpNearbyWeapon
    └── FleeFromCombat

Interrupt systems
~~~~~~~~~~~~~~~~~

High-priority interrupts for responsive AI:

.. code-block:: text

    SelectorReactiveComposite
    ├── SequenceComposite (Critical interrupt)
    │   ├── IsHealthCritical
    │   └── EmergencyHeal
    ├── SequenceComposite (Pain interrupt)
    │   ├── WasJustHit
    │   └── Delayer (wait_time: 0.3)
    │       └── PainReaction
    └── NormalBehavior
