![statecontrol docs gr](https://user-images.githubusercontent.com/67430834/215484320-b8984d1d-facd-4316-a3f7-a1991683a4cf.png)

<br>

# StateControl
> Type `object`

A singleton object that operates as the primary point of entry for accessing the plugin instance.
<br/><br/>

## Methods
### `setImplementation(plugin)`
> Returns `Unit`

Name | Datatype | Description
-- | -- | --
`plugin` | `JavaPlugin` | The plugin to be used.

Sets the implementation to be used by the framework.

<br/><br/><br/><br/><br/><br/><br/><br/>

# BaseState
> Type `sealed class` `<T: Any>` : [Listener](https://jd.papermc.io/paper/1.19/org/bukkit/event/Listener.html)   
> └ [State](https://github.com/Dearliet/StateControl/wiki/Documentation#state), [StateMachine](https://github.com/Dearliet/StateControl/wiki/Documentation#statemachine)

A base class representing all states and state machines. It implements the `Listener` interface, allowing for the creation of event handlers within sub-classes.
<br/><br/>

## Generic Types
The class makes use of one type parameter, `T`, which represents the type of the `owner` object and the `owner` object of `parentStateMachine`.
<br/><br/>

## Properties
Name | Type | Description
-- | -- | --
`owner` | `T` | The unique object that owns the base state.
`parentStateMachine` | `StateMachine<T, *>?` | The parent `StateMachine` of the base state.

<br/>

## Methods
### `onEnable()`
> Returns `Unit`

Called when the base state is enabled.
<br/><br/>

### `onDisable()`
> Returns `Unit`

Called when the base state is disabled.

<br/><br/><br/><br/><br/><br/><br/><br/>

# State
> Type `abstract class` `<T>` **:** [BaseState](https://github.com/Dearliet/StateControl/wiki/Documentation#basestate) `<T>`    
> └ [TimerState](https://github.com/Dearliet/StateControl/wiki/Documentation#timerstate)

The `State` class is used to represent a state in a [StateMachine](https://github.com/Dearliet/StateControl/wiki/Documentation#statemachine).
<br/><br/>

## Properties
Name | Type | Description
-- | -- | --
└`parentStateMachine` | `StateMachine<T, *>` | Re-defined as non-nullable as every `State` is expected to have a parent `StateMachine`.

<br/><br/><br/><br/><br/><br/><br/><br/>

# TimerState
> Type `abstract class` `<T>` **:** [State](https://github.com/Dearliet/StateControl/wiki/Documentation#state) `<T>`     

The `TimerState` class counts down from a specified number of `units` and allows an action to be specified once the timer has run out.
<br/><br/>

## Properties
Name | Type | Description
-- | -- | --
`units` | `Long` | The number of units in the timer.
`ticksPerUnit` | `Long` | The number of ticks per unit.

<br/>

## Methods
### `└onEnable()`
> Returns `Unit`

Starts the timer.
<br/><br/>

### `└onDisable()`
> Returns `Unit`

Cancels the timer.
<br/><br/>

### `onUnit(unitsLeft)`
> Returns `Unit`

Name | Datatype | Description
-- | -- | --
`unitsLeft` | `Long` | The number of units left before the timer completes.

This function is called every unit.
<br/><br/>

### `onComplete()`
> Returns `Unit`

This function is called when the timer completes.

<br/><br/><br/><br/><br/><br/><br/><br/>

# StateMachine
> Type `sealed class` `<T, E: Any>` **:** [BaseState](https://github.com/Dearliet/StateControl/wiki/Documentation#basestate) `<T>`        
> └ [LinearStateMachine](https://github.com/Dearliet/StateControl/wiki/Documentation#linearstatemachine), [NonLinearStateMachine](https://github.com/Dearliet/StateControl/wiki/Documentation#nonlinearstatemachine)

The `StateMachine` class is used to represent a state machine. 
<br/><br/>

## Generic Types
The class makes use of one additional type parameter, `E`, besides the `T` type parameter of the `BaseState` class. The `E` type parameter represents the type of object that keys the states within the state machine.
<br/><br/>

## Properties
Name | Type | Description
-- | -- | --
`initStates` | `Any` | Holds the state constructors or factories.
`startingStateKey` | `E` | The key of the starting `BaseState` in the state machine. Defaults to the first key in the `initStates` map.
`activeStateKey` | `E` | Represents the key of the currently active `BaseState` in the state machine.

<br/>

## Methods
### `start()`
> Returns `Unit`
>
> Throws `NoSuchElementException` if the `initStates` map is empty
>
> Throws `IllegalArgumentException` if the `startingStateKey` is invalid

Transitions to the `BaseState` represented by the `startingStateKey` in the `initStates` map.
<br/><br/>

### `cancelRoot()`
> Returns `Unit`

Cancels the *root* state machine and unregisters all associated event listeners.
<br/><br/>

### `onChangeState(previousStateKey)`
> Returns `Unit`

Name | Datatype | Description
-- | -- | --
`previousStateKey` | `E` | The key of the `BaseState` that the `StateMachine` was in before transitioning to the current `BaseState`.

Called when the `StateMachine` transitions to another `BaseState`.

<br/><br/><br/><br/><br/><br/><br/><br/>

# NonLinearStateMachine
> Type `abstract class` `<T, E: Enum<E>>` **:** [StateMachine](https://github.com/Dearliet/StateControl/wiki/Documentation#statemachine) `<T, E>`    

`NonLinearStateMachine` is a concrete implementation of `StateMachine` that allows for traversing through a set of states in a non-linear fashion.
<br/><br/>

## Properties
Name | Type | Description
-- | -- | --
`└initStates` | `LinkedHashMap<E, () -> BaseState<T>>` | A `LinkedHashMap` that holds the constructors or factories.

<br/>

## Methods
### `goto(stateKey)`
> Returns `Unit`  
>
> Throws `IllegalArgumentException` if the provided `stateKey` is invalid

Name | Datatype | Description
-- | -- | --
`stateKey` | `E` | The key of the `BaseState` to transition to.

Transitions to the `BaseState` represented by `stateKey` in the `initStates` map.

<br/><br/><br/><br/><br/><br/><br/><br/>

# LinearStateMachine
> Type `abstract class` `<T>` **:** [StateMachine](https://github.com/Dearliet/StateControl/wiki/Documentation#statemachine) `<T, Int>`   

`LinearStateMachine` is a concrete implementation of `StateMachine` that allows for traversing through a set of states in a linear fashion.
<br/><br/>

## Properties
Name | Type | Description
-- | -- | --
`└initStates` | `List<() -> BaseState<T>>` | A `List` that holds the constructors or factories.

<br/>

## Methods
### `next()`
> Returns `Unit`

Transitions to the next `BaseState` in the `initStates` map. Has no effect if the state machine has not been started.
<br/><br/>

### `previous()`
> Returns `Unit`

Transitions to the previous `BaseState` in the `initStates` map. Has no effect if the state machine has not been started.
<br/><br/>

### `onExceedUpperBound()`
> Returns `Unit`

Called when `next()` is triggered and the state machine detects that the target index is not within the bounds of the `initStates` map.
<br/><br/>

### `onExceedLowerBound()`
> Returns `Unit`

Called when `previous()` is triggered and the state machine detects that the target index is not within the bounds of the `initStates` map.

<br><br>