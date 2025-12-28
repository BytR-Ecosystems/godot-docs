.. _doc_beehave_behavior_trees_intro:

What are behavior trees?
========================

Behavior trees represent a structured approach to organizing artificial
intelligence logic in games. They function as flowcharts for decision-making
that your game characters follow, offering advantages over simpler conditional
statements and state machines.

Key advantages
--------------

Behavior trees offer several primary benefits:

- **Visual clarity**: The hierarchical structure enables quick comprehension
  of decision flows.
- **Modularity**: Behaviors can be reused across different characters.
- **Maintainability**: Modifications are straightforward without risking
  existing systems.
- **Scalability**: Effective for both simple and intricate AI scenarios.

Core components
---------------

A behavior tree comprises four node types:

- **Root**: The entry point of the behavior tree.
- **Composite nodes**: Direct flow among multiple children (Selectors, Sequences).
- **Decorator nodes**: Alter child node behavior (inverting results or repeating
  actions).
- **Leaf nodes**: Execute actual game actions or evaluate conditions.

Operational model
-----------------

The system uses a "tick" mechanism where periodic signals traverse the tree
from root to leaves. Each node returns one of three statuses:

- ``SUCCESS``: The node completed its task successfully.
- ``FAILURE``: The node failed to complete its task.
- ``RUNNING``: The node is still processing and needs more time.

This enables dynamic responses to game world changes. For example, a guard AI
might check for threats, pursue intruders, or patrol based on environmental
conditions.

Behavior trees vs. other approaches
-----------------------------------

When to use behavior trees
~~~~~~~~~~~~~~~~~~~~~~~~~~

Behavior trees are highly modular with reusable components and are excellent
for complex decision making. They offer natural handling of fallback behaviors,
support for parallel actions, and scale well to very complex AI.

However, they have a steeper learning curve and introduce slight overhead for
very simple AI. They also require upfront planning of tree architecture.

Against if-else logic
~~~~~~~~~~~~~~~~~~~~~

Behavior trees overcome a fundamental weakness of conditional chains: they
remain maintainable as complexity increases. While if-else statements are
quick to prototype, they become unwieldy as complexity increases and state
transitions can become messy and error-prone.

Against state machines
~~~~~~~~~~~~~~~~~~~~~~

Both organize behavior, but behavior trees excel where state machines struggle.
State machines tend to have lots of transition conditions and have difficulty
implementing parallel behaviors, whereas behavior trees handle these scenarios
naturally.

Optimal use cases
~~~~~~~~~~~~~~~~~

Behavior trees are recommended specifically for projects requiring:

- Complex decision-making
- Reusable components across multiple entities
- Parallel actions
- Anticipated growth
- Graceful fallback mechanisms when preferred actions fail
