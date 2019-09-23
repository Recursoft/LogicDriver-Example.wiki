# Version 1.4.3
September 19th, 2019 - Unreal Engine 4.22 - 4.23
## Changes:
### New Platforms Whitelisted:
- **Development**
  - Linux
- **Runtime**
  - Linux
  - PS4
  - XboxOne

## Bug Fixes:
- Cleaned up compiler warnings on packaged builds.
- Dirty symbol will only show up once for Blueprints on UE 4.22+

<br>

# Version 1.4.2
September 5th, 2019 - Unreal Engine 4.21 - 4.23

## Bug Fixes:
- Network crash fix for if transitions were replicated before the instance was initialized from replication.
  - In this scenario transitions are now queued and executed after initialization.
  - New flag `bDiscardTransitionsBeforeInitialize` added to State Machine actor components to optionally discard transitions instead.

<br>

# Version 1.4.1
August 26th, 2019 - Unreal Engine 4.20 - 4.22

## New Features:
### New Transition Nodes and Support for Event Triggers
- Optional transition nodes have been added to help support transition logic which may need to occur before and after evaluation such as **binding to an event**.

  - **On Transition Initialized** (When the state leading to the transition is entered)

  - **On Transition Shutdown** (When the state leading to the transition is exited)

   - **On Transition Pre-Evaluate** (Before each evaluation. *Performance warning*)

   - **On Transition Post-Evaluate** (After each evaluation. *Performance warning*)

   - **Can Transition Evaluate** Getter/Setter which can be used in the transition context. If false the transition is never evaluated and can never be taken.

![image](https://user-images.githubusercontent.com/3743909/61166726-7347d980-a4e7-11e9-8754-3b234732b24e.png)

## Changes:
### GetWorld
 - State machine instances' GetWorld implementation will now only attempt to return the context's world as this is the only world the state machine should care about. Previously it would check GEngine and the outer object. If ImplementsGetWorld was called on the state machine blueprint during design time it would fail.

### GetContext
 - State machine instances' GetContext implementation will only return the context which was set during initialize. Previously it would return the outer object if no context was set. All contexts should be set using the Initialize method.

[These changes shouldn't impact use cases providing state machines are instantiated as ActorComponents or by using the CreateStateMachineInstance function.]

## Bug Fixes:
- State Machine instances have improved cleanup handling to prevent a possible crash when garbage collection occurs.

<br>

# Version 1.3
April 16th, 2019 - Unreal Engine 4.20 - 4.22
## New Features:
### Change Tick Rate of State Machine
- State Machines now support a variable delay in seconds between ticks.

![](https://i.imgur.com/9TyESv2.png)![](https://i.imgur.com/ubEgt5f.png)![](https://i.imgur.com/OUdDtEZ.png)

## Changes:
- Added explicit Tick override option for ActorComponents.
- Added/Removed some EditConditions around tick properties to better display when one option requires another.
- Adding or changing a State Machine reference will default the path to the current Blueprint's folder.
- Initializing State Machines when using nested references improved.

## Bug Fixes:
- Duplicating a top level K2 State Machine node will correctly rename it when the name is already in use.

<br>

# Version 1.2
April 2nd, 2019 - Unreal Engine 4.20 - 4.22
## New Features:
### Add Reference to State Machine
- Other State Machine blueprints can now be directly referenced within a State Machine graph. This allows a single State Machine to be reused multiple times.
- The context of the super State Machine will be passed into the reference automatically.
- The reference will inherit the super State Machine's replication settings.

![](https://i.imgur.com/4swMVun.gif)

### Convert State Machine to Reference
- Convert an existing State Machine in-place to a reference.
- This will also look for any existing variables that are referenced and recreate them in the new blueprint. Any additional event graph logic or custom functions won't be copied.

![](https://i.imgur.com/tdIzgw4.gif)

## Bug Fixes:
- Blueprint Helper Nodes (Such as 'Time in State') can now be copied and pasted into supporting graphs.
- Removed EditAnywhere from some properties which weren't intended to be modified manually.

<br>

# Version 1.1
February 21st, 2019 - Unreal Engine 4.19 - 4.21
## New Features:
### Collapse Nodes to State Machines
- Selected state nodes can be collapsed to a nested state machine while preserving transitions.

![](https://recursoftnet.files.wordpress.com/2019/02/collapsenodes.gif)

### Comments
- Can add comments to state machine graphs.

## Bug Fixes:
- Multiple instances of a state machine can be debugged properly now.
- Fixed crash when a nested state machine was removed while opened in the editor.
- Added work around for engine level crash when undoing the creation of a graph for the second time while the graph is open in the editor.