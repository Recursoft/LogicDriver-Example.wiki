# Design-Time

When designing a State Machine Blueprint you can reference the object the State Machine represents by calling Get Context in any graph and casting it to your object type.

![](https://i.imgur.com/RpI4bsZ.png)

Think of this as being similar to Try Get Pawn Owner of Animation Blueprints.


# Run-Time

## UObjects
You can create the State Machine any where by calling the static function "Create State Machine Instance". When you do so you must pass in both the class of the State Machine and the Context.

### Blueprint
![](https://i.imgur.com/8ZbeHSx.png)

### C++
![](https://i.imgur.com/oeqFyP2.png)

## Actor Components
State Machine Components are wrappers for UObjects which also support Network Replication. By default the actor itself is passed in as the Context to the State Machine.

### Blueprint
![](https://i.imgur.com/MGOuNbv.png)

If you uncheck "Initialize on Begin Play" make sure to call Initialize on the actor component before starting it.