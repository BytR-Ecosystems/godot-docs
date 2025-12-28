.. _doc_beehave_composites:

Composite nodes
===============

Composite nodes serve as parent nodes in behavior trees that execute child
nodes in specific sequences to create complex game logic. They function as
connectors between leaf nodes (conditions and actions), enabling hierarchical
decision-making structures.

Core functionality
------------------

Composite nodes enable you to compose your behavior tree by connecting various
nodes together. They establish the foundational structure linking conditions
and actions into coherent behavioral patterns.

Building process
----------------

The standard approach involves three steps:

1. Define conditions and actions as leaf nodes.
2. Use composite nodes to establish hierarchical connections.
3. Link composite nodes together to form overall logic.

Execution mechanics
-------------------

Restarting
~~~~~~~~~~

When a parent node restarts, the entire composite begins evaluation anew from
the start without interrupting currently active child nodes.

Ticking again
~~~~~~~~~~~~~

On subsequent frames, composite nodes jump directly to whichever child is
currently ``RUNNING`` rather than reprocessing all children. This is more
efficient but less responsive to changing conditions.

Interruption
~~~~~~~~~~~~

Composites can interrupt ``RUNNING`` children, triggering recursive interrupt
calls on all descendant nodes. This ensures clean state transitions.

Selector nodes
--------------

The Selector node tries to execute each of its children one by one, in the
order they are connected. It returns ``SUCCESS`` if any child succeeds, and
``FAILURE`` only if all children fail.

Every tick, the Selector node processes all its children, even if one of them
is currently ``RUNNING``.

Node variations
~~~~~~~~~~~~~~~

**SelectorComposite**

When a child returns ``RUNNING``, it skips previously executed nodes and only
re-ticks the running node until completion. This is more efficient.

**SelectorReactiveComposite**

When a child returns ``RUNNING``, it re-evaluates all previous nodes before
re-ticking the running node. This is more responsive to changing conditions.

**SelectorRandomComposite**

Executes children in random order rather than the defined sequence. Useful
for adding variety to AI behavior.

Example: Enemy AI decision
~~~~~~~~~~~~~~~~~~~~~~~~~~

.. code-block:: text

    SelectorComposite
    ├── SequenceComposite (Attack)
    │   ├── IsPlayerVisible
    │   └── AttackPlayer
    ├── SequenceComposite (Investigate)
    │   ├── HeardNoise
    │   └── InvestigateNoise
    └── Patrol

The selector tries attack first, then investigation, then falls back to patrol.

Sequence nodes
--------------

Sequence nodes execute child nodes in order, returning ``SUCCESS`` only if all
children succeed. They return ``FAILURE`` if any child fails.

Every tick, the Sequence node processes all its children, even if one of them
is currently ``RUNNING``.

Node variations
~~~~~~~~~~~~~~~

**SequenceComposite**

Restarts previous nodes when encountering a running child.

**SequenceReactiveComposite**

Restarts all previous nodes when a child returns failure or remains running.
Ideal for dynamic environments where conditions may change mid-sequence.

**SequenceStarComposite**

Skips completed nodes and only re-ticks the running child. Better for
performance optimization and predictable completion.

**SequenceRandomComposite**

Operates like SequenceStarComposite but executes children in a random order
rather than the specified sequence.

Example: Patrol route
~~~~~~~~~~~~~~~~~~~~~

.. code-block:: text

    SequenceStarComposite
    ├── MoveToPoint1
    ├── WaitAtPoint1
    ├── MoveToPoint2
    ├── WaitAtPoint2
    ├── MoveToPoint3
    └── WaitAtPoint3

The sequence ensures the patrol completes each point in order.

Simple parallel nodes
---------------------

A Simple Parallel node executes two children simultaneously. It functions as
"While doing A, do B as well," enabling concurrent action execution.

The node manages exactly two children: a primary and secondary node. It always
reports the primary node's state and continues ticking while the primary node
returns ``RUNNING``. The secondary node's status is disregarded.

When the primary child completes (returns ``SUCCESS`` or ``FAILURE``), the
parallel node interrupts the secondary child and reports the primary's result.
Under delay mode, the node waits for the secondary child to finish before
terminating.

Example: Move and shoot
~~~~~~~~~~~~~~~~~~~~~~~

.. code-block:: text

    SimpleParallel
    ├── MoveToPlayer (Primary)
    └── SequenceComposite (Secondary)
        ├── CanShoot
        └── ShootAtPlayer

The enemy moves toward the player while simultaneously attempting to shoot.

.. warning::

    While Simple Parallel nodes can be nested for complex behaviors, it is not
    recommended as too much nesting may make it difficult to maintain your
    behavior tree.

Choosing the right variation
----------------------------

Tick again (Star variants)
~~~~~~~~~~~~~~~~~~~~~~~~~~

Choose "Tick Again" when you need:

- Long-running tasks to complete without interruption.
- Better performance by avoiding unnecessary re-checks.
- Stable, predictable character behavior.

Restart (Reactive variants)
~~~~~~~~~~~~~~~~~~~~~~~~~~~

Choose "Restart" when you need:

- Immediate responsiveness to high-priority conditions.
- Interrupt capability for urgent situations.
- Adaptability in volatile game environments.

Practical examples
------------------

Combat priority system
~~~~~~~~~~~~~~~~~~~~~~

.. code-block:: text

    SelectorReactiveComposite
    ├── SequenceComposite (Flee)
    │   ├── IsHealthCritical
    │   └── FleeFromCombat
    ├── SequenceComposite (Ranged Attack)
    │   ├── HasAmmo
    │   ├── IsInRangedRange
    │   └── ShootEnemy
    └── SequenceComposite (Melee Attack)
        ├── IsInMeleeRange
        └── MeleeAttack

The reactive selector ensures health is always checked first, allowing the
AI to flee immediately when health becomes critical.

Multi-step task
~~~~~~~~~~~~~~~

.. code-block:: text

    SequenceStarComposite
    ├── FindResource
    ├── MoveToResource
    ├── GatherResource
    └── ReturnToBase

Using SequenceStarComposite ensures completed steps aren't repeated if a
later step takes multiple ticks.
