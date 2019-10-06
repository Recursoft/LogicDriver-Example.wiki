_WIP page_

## Version 1.5

### Editor Settings
- Change color and debug information

### Intermediate State Machine Reference Graph
- A new optional graph which will allow direct control over the reference
- A new optional node `Get State Machine Reference` is available in this graph
  - Reference variables can be read or set from here
- Can change context of reference

### Save / Restore States
- Easy way of getting current states & restoring them
  - `GetNestedActiveStateGuid, GetAllCurrentStateGuids`
  - `LoadFromState, LoadFromMultipleStates`

### Added Helpers to Retrieve State/Transition Information from a State Machine Graph
- GetStateInfo
- GetTransitionInfo

### Added Common State Machine Events
- OnTransitionTaken, OnStateChange, and OnStateMachineUpdated
- Arguments consist of new Blueprint friendly helper structs

### Bug Fixes
- Fixed state machine references ticking independently of parent
