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

### Comment Bubbles
- State nodes now can have comment bubbles

### Added Helpers to Retrieve State/Transition Information from a State Machine Graph
- GetStateInfo
- GetTransitionInfo

### Added Common State Machine Events
- OnTransitionTaken, OnStateChange, and OnStateMachineUpdated
- Arguments consist of new Blueprint friendly helper structs

### Enhancements
- State nodes will better validate and display errors

- State machine references will no longer default to an empty nested state machine when a reference is forcibly deleted and instead stay in an error state to allow the reference to be changed

- Organized blueprint functions into different categories

### Bug Fixes
- Fixed state machine references ticking independently of parent

- Fixed `Promote to Variable` not displaying on some node pins
