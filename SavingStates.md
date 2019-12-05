# Save & Restore States
- The guid of the active state can be easily retrieved for serialization.
  - `GetNestedActiveStateGuid` from the state machine instance.
- To restore a state machine to its previous state it only needs the active guid and will automatically set initial states of all affected state machines.
  - `LoadFromState` from the state machine instance.
- If the current state of a nested state machine which doesn't contain the active state is important use `GetAllCurrentStateGuids` and `LoadFromMultipleStates`.
  - Normally nested state machines clear their state on exit. You may use `bReuseCurrentState` and `bReuseIfNotEndState` on state machine nodes to change this behavior.