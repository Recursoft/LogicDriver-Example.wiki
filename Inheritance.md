State Machines support basic inheritance.

## Steps
1. Open a State Machine blueprint you wish to become a child.
1. Go to Class Settings and change the parent class to your desired State Machine blueprint parent.

## Behavior
The child blueprint will behave similar to how normal blueprints work. Functions can be overridden and properties inherited.

State Machine graphs are more limited as only one can be in effect right now. If no valid State Machine Graph is found on the child the next parent is checked and so on. If you want to easily test switching between a child and parent graph, you can simply disconnect the wire from the Root State Machine to the State Machine Definition (the topmost graph).

The compiler will attempt to notify you of what graph is used.

## Possible Changes
Inheritance may be expanded upon in the future. However between its current implementation combined with composition of State Machine references, most use cases should be met.