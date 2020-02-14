# 2.0 Preview
1. [Custom Nodes](#create-custom-node-classes)
1. [Node Variables](#expose-any-variable-directly-on-the-node)
1. [Text Properties](#text-graph-properties)
1. [Event Based Transitions](#event-transition-triggers)

[![](https://i.imgur.com/sXwkECJ.png)](https://youtu.be/zB-FuLyDP8M)

## Create Custom Node Classes
<img align="right" src="https://i.imgur.com/blLXTkk.png">

* States and transitions can now be extended with reusable logic in both C++ and Blueprints.

### Context Menu Display

* Register each class with a name and category so it will display on the context menu.

<img width="450" src="https://i.imgur.com/mCvuyKC.png">
<img width="500" src="https://i.imgur.com/2bpxJ04.png">

### Instanced Logic Graphs
* Each node still has its own graph allowing class logic to be overridden.

![](https://i.imgur.com/iWmQvlZ.png)

## Graph Properties
### Expose Any Variable Directly on the Node
- Each exposed property becomes an instanced graph.
- Setting default values here will automatically set the default values of the node template.
  - This allows editor specific logic to apply, such as changing the icon based on an enum, number, etc.

![](https://i.imgur.com/HyzNOWR.gif)
![](https://i.imgur.com/dMkZkdw.gif)

- Variables or pure return functions can be drag & dropped on to the node.

![](https://i.imgur.com/pjMQ0YP.gif)

### Text Graph Properties
- Creates an instanced graph that returns formatted text.

![](https://i.imgur.com/7pkC9jP.gif)

<img height="500" align="right" title="Customize the widget display" src="https://i.imgur.com/6ZvHqZp.png">

- Drag and drop member variables or pure blueprint functions with a return value over the text box to auto place them in the graph.
  - If the value isn't already text it tries to auto cast it.
- To evaluate the graph you just have to break the struct and retrieve the `Result` text variable.

![](https://i.imgur.com/SDI8lwh.png)

## Event Transition Triggers
* Transitions can now auto bind to multicast delegates in the state machine or on the context.
* When the transition succeeds it will automatically update the state machine which means it's possible to disable tick all together.

![](https://i.imgur.com/G7Qmk88.png)![](https://i.imgur.com/BCHAKfP.png)

* Select the delegate name from a drop down on the transition.
* This will automatically create new event nodes within the transition graph.

![](https://i.imgur.com/Nn1bINF.gif)

* When you compile these nodes automatically expand similar to this.

![](https://i.imgur.com/N4OcdAt.png)

* Delegates on the context can also be bound to.
* The context class must be chosen as this information is only known at run-time.

![](https://i.imgur.com/Ng58ggD.png)


## Planned Features
- These are planned but not guaranteed.
- If you have a feature request please create an issue or email support@recursoft.net

## On Hold:
### State Local Variables
- This feature needs to be put on hold due to engine limitations regarding local variables. Instead support for separate state classes and private member variables will likely replace it.