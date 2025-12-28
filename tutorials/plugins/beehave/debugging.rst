.. _doc_beehave_debugging:

Debugging
=========

Beehave offers debugging capabilities to help developers troubleshoot complex
AI behaviors. The debug view provides real-time information about the state
of each node in the tree, as well as the overall status of the tree.

Accessing the debugger
----------------------

The debug view is accessible through the editor's bottom panel:

1. Run your game with a scene containing a valid behavior tree.
2. Navigate to the bottom panel in the Godot editor.
3. Click on the **Beehave** tab (marked with a bee icon).
4. Select a behavior tree from the dropdown to inspect.

.. note::

    Your game must be running, and your scene must contain a valid behavior
    tree for the behavior tree to show up in the debugger.

Key features
------------

Real-time monitoring
~~~~~~~~~~~~~~~~~~~~

The debug view displays real-time information about:

- The state of each node in the tree (SUCCESS, FAILURE, RUNNING, or inactive)
- The overall status of the tree
- Which branch is currently being executed
- Node execution order

This helps identify logic issues and unexpected behavior in your AI systems.

Layout options
~~~~~~~~~~~~~~

Developers can switch between vertical and horizontal viewing modes using a
toggle button at the top of the debug interface. Choose the layout that best
fits your tree structure and screen size.

Separate window display
~~~~~~~~~~~~~~~~~~~~~~~

The tool allows users to pop out the debug view into its own window. This is
useful for focused investigation of behavior systems, especially when working
with multiple monitors.

Debugging strategies
--------------------

Print statements
~~~~~~~~~~~~~~~~

Add print statements to your custom nodes to track execution:

.. code-block:: gdscript

    extends ActionLeaf
    class_name DebugAction

    func tick(actor: Node, blackboard: Blackboard) -> int:
        print("[%s] DebugAction ticking for: %s" % [Time.get_ticks_msec(), actor.name])

        var result = do_action()

        print("[%s] DebugAction result: %s" % [Time.get_ticks_msec(), result])
        return result

Blackboard inspection
~~~~~~~~~~~~~~~~~~~~~

Log blackboard values to understand data flow:

.. code-block:: gdscript

    extends ActionLeaf
    class_name LogBlackboard

    func tick(actor: Node, blackboard: Blackboard) -> int:
        print("=== Blackboard State ===")
        print("Target: ", blackboard.get_value("target"))
        print("Health: ", blackboard.get_value("health"))
        print("State: ", blackboard.get_value("current_state"))
        print("========================")
        return SUCCESS

Conditional breakpoints
~~~~~~~~~~~~~~~~~~~~~~~

Use conditions to break only on specific scenarios:

.. code-block:: gdscript

    extends ConditionLeaf
    class_name DebugCondition

    @export var break_on_failure: bool = false

    func tick(actor: Node, blackboard: Blackboard) -> int:
        var result = evaluate_condition()

        if break_on_failure and result == FAILURE:
            # Set a breakpoint on the next line
            print("Condition failed - check debugger")
            pass  # Breakpoint here

        return result

Common issues
-------------

Tree not updating
~~~~~~~~~~~~~~~~~

If your behavior tree isn't responding:

1. Verify the ``BeehaveTree`` node is enabled.
2. Check that the tree has a valid root node.
3. Ensure the ``process_mode`` is appropriate for your use case.
4. Verify the actor reference is valid.

Unexpected node results
~~~~~~~~~~~~~~~~~~~~~~~

If nodes return unexpected results:

1. Add logging to track actual vs expected values.
2. Verify blackboard values are being set correctly.
3. Check condition logic for edge cases.
4. Ensure ``RUNNING`` is returned correctly for multi-frame actions.

Performance issues
~~~~~~~~~~~~~~~~~~

If the tree is causing performance problems:

1. Use the performance monitor (see :ref:`doc_beehave_performance`).
2. Reduce the number of condition checks per tick.
3. Consider using ``SequenceStarComposite`` or ``SelectorStarComposite``
   to avoid re-evaluating completed nodes.
4. Move expensive calculations outside of ``tick()`` when possible.

Getting help
------------

If you encounter complex debugging challenges, consider:

- Checking the `Beehave GitHub issues <https://github.com/bitbrain/beehave/issues>`_
  for similar problems and solutions.
- Joining the Beehave Discord community for real-time help.
- Sharing your tree structure and code when asking for help to get more
  accurate assistance.
