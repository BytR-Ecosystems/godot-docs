.. _doc_beehave_core_concepts:

Core concepts
=============

This page covers the fundamental concepts you need to understand when working
with Beehave behavior trees.

Status codes
------------

Every node in a behavior tree returns one of three states:

- ``SUCCESS``: The task completed successfully.
- ``FAILURE``: The task could not be completed.
- ``RUNNING``: The task is still processing and needs more ticks.

These results propagate up the tree and determine how parent nodes behave.
Understanding status codes is essential for designing effective behavior trees.

Node types overview
-------------------

Leaf nodes
~~~~~~~~~~

Leaf nodes perform the actual work in your behavior tree. They have no children
and represent concrete actions or conditions:

- **Action nodes**: Execute tasks like movement, attacks, or animations.
- **Condition nodes**: Evaluate game state like health checks, visibility
  detection, or resource availability.

Composite nodes
~~~~~~~~~~~~~~~

Composite nodes manage execution flow among multiple children:

- **Sequence**: Implements AND logic, executing children in order and stopping
  at the first failure.
- **Selector**: Implements OR logic, executing children in order and stopping
  at the first success.
- **Simple Parallel**: Runs two children simultaneously.

Decorator nodes
~~~~~~~~~~~~~~~

Decorator nodes modify the behavior of their single child node:

- **Inverter**: Flips SUCCESS to FAILURE and vice versa.
- **Succeeder**: Always returns SUCCESS regardless of child result.
- **Failer**: Always returns FAILURE regardless of child result.
- **Limiter**: Restricts execution to a specified number of ticks.
- **Repeater**: Repeats child execution a specified number of times.
- **UntilFail**: Keeps executing until the child fails.

The blackboard
--------------

The blackboard is a shared memory space that nodes can use to store and
retrieve information. It enables nodes to exchange data persistently between
ticks without direct connections. See :ref:`doc_beehave_blackboard` for
detailed information.

Execution process
-----------------

The behavior tree reevaluates from the root each tick, flowing downward to
leaf nodes, then propagating status results upward. Beehave supports three
execution modes:

- **PHYSICS** (default): Tree is processed during ``_physics_process()``.
- **IDLE**: Tree is processed during ``_process()``.
- **MANUAL**: You control when the tree is processed by calling ``tick()``
  manually.

To set the execution mode, use the ``process_mode`` property on your
BeehaveTree node.

Interrupts
----------

The ``interrupt()`` method cleanly terminates any ongoing operations and resets
state when branches become unreachable. This prevents stale node states and
ensures clean transitions between behaviors.

When a composite node needs to switch to a different branch, it will
automatically interrupt any running nodes in the previous branch.

Useful patterns
---------------

Common structural approaches for behavior trees include:

- **Guard patterns**: Protect subtree execution with condition checks.
- **Priority selectors**: Order behaviors by importance.
- **State machine patterns**: Implement distinct behavioral modes through
  selectors with blackboard state tracking.

See :ref:`doc_beehave_common_patterns` for detailed examples of these patterns.
