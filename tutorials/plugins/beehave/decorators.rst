.. _doc_beehave_decorators:

Decorator nodes
===============

Decorators are specialized nodes that modify the behavior of their single
child node. They offer flexibility and control within behavior trees without
requiring changes to the underlying action or condition nodes.

Available decorators
--------------------

Failer
~~~~~~

A Failer node always returns a ``FAILURE`` status code, regardless of the
result of its child node. This forces branches to fail when needed.

Use case: Force a branch to fail for testing or to prevent certain behaviors
from reporting success.

.. code-block:: text

    Failer
    └── AttackPlayer  # Always reports FAILURE regardless of attack result

Succeeder
~~~~~~~~~

A Succeeder node always returns a ``SUCCESS`` status code, no matter the
outcome of its child node. This ensures branches succeed regardless of actual
outcomes.

Use case: Make optional actions that shouldn't cause the parent sequence
to fail.

.. code-block:: text

    SequenceComposite
    ├── MoveToTarget
    ├── Succeeder
    │   └── PlayTauntAnimation  # Won't fail the sequence if animation fails
    └── AttackTarget

Inverter
~~~~~~~~

An Inverter node reverses the outcome of its child node. It flips ``SUCCESS``
to ``FAILURE`` and vice versa. This eliminates the need for duplicate opposing
conditions.

Use case: Instead of creating both ``IsPlayerVisible`` and ``IsPlayerNotVisible``
conditions, create one and invert it when needed.

.. code-block:: text

    SequenceComposite
    ├── Inverter
    │   └── IsPlayerVisible  # Proceed if player is NOT visible
    └── Patrol

Limiter
~~~~~~~

A Limiter restricts execution by failing after a specified number of ticks.
The limiter resets its counter after its child returns either ``SUCCESS`` or
``FAILURE``.

Use case: Limit the number of attempts for an action before giving up.

.. code-block:: gdscript

    # In the editor, set the Limiter's "limit" property to 3
    # The child will only be ticked 3 times before the Limiter returns FAILURE

TimeLimiter
~~~~~~~~~~~

The TimeLimiter node only gives its ``RUNNING`` child a set amount of time to
finish. It interrupts when time expires and returns failure.

Use case: Prevent long-running actions from blocking the behavior tree
indefinitely.

.. code-block:: text

    TimeLimiter (wait_time: 5.0)
    └── SearchForPlayer  # Gives up after 5 seconds if not found

Delayer
~~~~~~~

A Delayer pauses execution for a set duration before running its child, then
resets after completion.

Use case: Add delays before actions, such as waiting before attacking again.

.. code-block:: text

    Delayer (wait_time: 2.0)
    └── AttackPlayer  # Wait 2 seconds before attacking

Cooldown
~~~~~~~~

A Cooldown allows child execution, then enforces a waiting period before the
next execution cycle begins.

Use case: Implement ability cooldowns or prevent action spam.

.. code-block:: text

    Cooldown (wait_time: 3.0)
    └── UseSpecialAbility  # Can only use every 3 seconds

UntilFail
~~~~~~~~~

The UntilFail node executes its child and returns ``RUNNING`` as long as it
returns either ``RUNNING`` or ``SUCCESS``. It succeeds when the child fails.

Use case: Repeat an action until it can no longer be performed.

.. code-block:: text

    UntilFail
    └── CollectNearbyResource  # Keep collecting until no resources remain

Repeater
~~~~~~~~

A Repeater executes its child a specified number of times.

Use case: Perform an action multiple times, such as attacking three times
in a combo.

.. code-block:: text

    Repeater (times: 3)
    └── SwingWeapon  # Swing weapon 3 times

Combining decorators
--------------------

Decorators can be nested to create complex behavior modifications:

.. code-block:: text

    Cooldown (wait_time: 5.0)
    └── TimeLimiter (wait_time: 3.0)
        └── Repeater (times: 3)
            └── ShootProjectile

This combination:

1. Only allows the shooting sequence every 5 seconds (Cooldown)
2. Limits the total time to 3 seconds (TimeLimiter)
3. Attempts to shoot 3 projectiles (Repeater)

Practical examples
------------------

Interruptible patrol
~~~~~~~~~~~~~~~~~~~~

.. code-block:: text

    SelectorComposite
    ├── SequenceComposite (React to player)
    │   ├── IsPlayerVisible
    │   └── ChasePlayer
    └── UntilFail
        └── PatrolRoute  # Keep patrolling until a higher priority interrupts

Limited retry combat
~~~~~~~~~~~~~~~~~~~~

.. code-block:: text

    SequenceComposite
    ├── Limiter (limit: 5)
    │   └── TryToHitPlayer  # Give up after 5 misses
    └── Inverter
        └── IsPlayerDefeated  # Continue if player is NOT defeated
            # (will fail the sequence if player IS defeated)

Timed investigation
~~~~~~~~~~~~~~~~~~~

.. code-block:: text

    SequenceComposite
    ├── HeardNoise
    ├── TimeLimiter (wait_time: 10.0)
    │   └── InvestigateNoiseSource  # Give up after 10 seconds
    └── Succeeder
        └── ReportFindings  # Don't fail if report fails
