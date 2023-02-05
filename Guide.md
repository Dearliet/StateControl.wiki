![statecontrol guide](https://user-images.githubusercontent.com/67430834/215485150-020deddf-1df5-4f74-a98f-f87335c74846.png)

<br>

# Getting Started

To get started, you will need to add the **State Control Framework** to your project. You can do this by including the framework in your dependencies or by downloading the source code and adding it to your project manually.

<br>

```xml
<repository>
    <id>jitpack.io</id>
    <url>https://jitpack.io</url>
</repository>

<dependency>
    <groupId>com.github.Dearliet</groupId>
    <artifactId>StateControl</artifactId>
    <version>v1.0.0</version>
</dependency>
```
<br><br>

# Initializing the Framework
Now that you have access to the framework, simply pass it your plugin instance.
This will enable the framework to manage event registrations and task scheduling using your plugin.

<br>

> Here's an example implementation:
```kotlin
class MyPlugin : JavaPlugin() {
    
    override fun onEnable() {
        StateControl.setImplementation(this)
    }
}
```
<br><br>

# Choosing a State Machine

When using the framework, you can choose between a [`NonLinearStateMachine`](https://github.com/Dearliet/StateControl/wiki/Documentation#nonlinearstatemachine) and a [`LinearStateMachine`](https://github.com/Dearliet/StateControl/wiki/Documentation#linearstatemachine). Here's how to decide which one is best for your needs:

1. Use the [`NonLinearStateMachine`](https://github.com/Dearliet/StateControl/wiki/Documentation#nonlinearstatemachine) if you want more flexibility in terms of state transitions. With its [`goto()`](https://github.com/Dearliet/StateControl/wiki/Documentation#gotostatekey) method, you can freely transition between any states.
2. Use the [`LinearStateMachine`](https://github.com/Dearliet/StateControl/wiki/Documentation#linearstatemachine) if you want to easily re-order states. The [`next()`](https://github.com/Dearliet/StateControl/wiki/Documentation#next) and [`previous()`](https://github.com/Dearliet/StateControl/wiki/Documentation#previous) methods in this type of state machine are relative, meaning transitions are based on the position of states in a sequence, not specific state names.
<br><br><br>

# Creating a State Machine

## Defining the State Classes

To create a state machine, start by defining its state classes. A [`State`](https://github.com/Dearliet/StateControl/wiki/Documentation#state) class outlines the behavior of a state and can be modified by overriding the [`onEnable()`](https://github.com/Dearliet/StateControl/wiki/Documentation#onenable) and [`onDisable()`](https://github.com/Dearliet/StateControl/wiki/Documentation#ondisable) methods.

<br>

> Here's a basic example of a [`State`](https://github.com/Dearliet/StateControl/wiki/Documentation#state) class:

```kotlin
class MyFirstState(owner: JavaPlugin, parentStateMachine: StateMachine<JavaPlugin, *>) 
    : State<JavaPlugin>(owner, parentStateMachine) {

    override fun onEnable() {
        owner.logger.info("The state has been enabled")
    }

    override fun onDisable() {
        owner.logger.info("The state has been disabled")
    }
}
```

<br>

The type parameter of the [`State`](https://github.com/Dearliet/StateControl/wiki/Documentation#state) class specifies the type of both the [`owner`](https://github.com/Dearliet/StateControl/wiki/Documentation#properties) of `MyFirstState` and the [`owner`](https://github.com/Dearliet/StateControl/wiki/Documentation#properties) of its [`State::parentStateMachine`](https://github.com/Dearliet/StateControl/wiki/Documentation#properties-1), ensuring `MyFirstState` can only be used in a state machine with the same [`owner`](https://github.com/Dearliet/StateControl/wiki/Documentation#properties) type. The [`owner`](https://github.com/Dearliet/StateControl/wiki/Documentation#properties) variable is the object that the entire state machine structure belongs to (e.g. the minigame if the state is part of a minigame state machine).

Lastly, it's important to note that in order to use the transition functions of the [`parentStateMachine`](https://github.com/Dearliet/StateControl/wiki/Documentation#properties-1) property, it must be overridden as either a [`NonLinearStateMachine`](https://github.com/Dearliet/StateControl/wiki/Documentation#nonlinearstatemachine) or a [`LinearStateMachine`](https://github.com/Dearliet/StateControl/wiki/Documentation#linearstatemachine). 
<br><br>

## Defining the Enum Class

For a [`NonLinearStateMachine`](https://github.com/Dearliet/StateControl/wiki/Documentation#nonlinearstatemachine), define an `Enum` class to represent the different states in the state machine. The `Enum` class will serve as the key for each state in the state machine. When using the [`goto()`](https://github.com/Dearliet/StateControl/wiki/Documentation#gotostatekey) function, you'll need to specify the desired state by inputting its corresponding `Enum` value.

<br>

> Here is an example of a basic `Enum` class:

```kotlin
enum class ExampleStateEnum {
    STATE_1,
    STATE_2
}
```
<br>

## Defining the State Machine Class

To define a [`StateMachine`](https://github.com/Dearliet/StateControl/wiki/Documentation#statemachine) class, you need to specify the [`initStates`](https://github.com/Dearliet/StateControl/wiki/Documentation#properties-3) property. 
- For a [`NonLinearStateMachine`](https://github.com/Dearliet/StateControl/wiki/Documentation#nonlinearstatemachine), the [`NonLinearStateMachine::initStates`](https://github.com/Dearliet/StateControl/wiki/Documentation#properties-4) property requires a map of states using the previously defined `Enum` class. 
- For a [`LinearStateMachine`](https://github.com/Dearliet/StateControl/wiki/Documentation#linearstatemachine), the [`LinearStateMachine::initStates`](https://github.com/Dearliet/StateControl/wiki/Documentation#properties-5) property requires a list of states.

<br>

> Here's a basic example of a [`NonLinearStateMachine`](https://github.com/Dearliet/StateControl/wiki/Documentation#nonlinearstatemachine) class:

```kotlin
class ExampleNonLinearStateMachine(owner: JavaPlugin)
    : NonLinearStateMachine<JavaPlugin, ExampleStateEnum>(owner) {

    override val initStates: LinkedHashMap<ExampleStateEnum, () -> BaseState<JavaPlugin>>
        get() = linkedMapOf(
            ExampleStateEnum.STATE_1 to { MyFirstNonLinearState(owner, this) },
            ExampleStateEnum.STATE_2 to { MySecondNonLinearState(owner, this) }
        )
}
```

<br>

> And here's a basic example of a [`LinearStateMachine`](https://github.com/Dearliet/StateControl/wiki/Documentation#linearstatemachine) class:

```kotlin
class ExampleLinearStateMachine(owner: JavaPlugin)
    : LinearStateMachine<JavaPlugin>(owner) {

    override val initStates: List<() -> BaseState<JavaPlugin>>
        get() = listOf(
	    { MyFirstLinearState(owner, this) },
	    { MySecondLinearState(owner, this) }
        )
}
```
<br>

Both [`State`](https://github.com/Dearliet/StateControl/wiki/Documentation#state) and [`StateMachine`](https://github.com/Dearliet/StateControl/wiki/Documentation#statemachine) classes inherit from the [`BaseState`](https://github.com/Dearliet/StateControl/wiki/Documentation#basestate) class, which provides basic methods and properties for a state. The [`BaseState`](https://github.com/Dearliet/StateControl/wiki/Documentation#basestate) class is also used as the type parameter for the [`initStates`](https://github.com/Dearliet/StateControl/wiki/Documentation#properties-3) property, making it possible to nest state machines.

Each time a state is disabled, the state machine creates a new instance of the [`BaseState`](https://github.com/Dearliet/StateControl/wiki/Documentation#basestate) class to reset its memory. This is why both the [`NonLinearStateMachine::initStates`](https://github.com/Dearliet/StateControl/wiki/Documentation#properties-4) and the [`LinearStateMachine::initStates`](https://github.com/Dearliet/StateControl/wiki/Documentation#properties-5) property requires a lambda function that returns an instance of a [`BaseState`](https://github.com/Dearliet/StateControl/wiki/Documentation#basestate) class, instead of the instance itself.
<br><br><br>

# Transitions & Event Handling

Transitions can be either **automatic** or **event-driven**. 

Automatic transitions occur automatically when a state is activated, while event-driven transitions happen in response to a Bukkit event. In the next section, you will learn how to create transitions between two non-linear states using both methods.
<br><br>

## Performing an Automatic Transition

> Here is an example of an automatic transition:

```kotlin
class MyFirstNonLinearState(owner: JavaPlugin, override val parentStateMachine: ExampleNonLinearStateMachine)
    : State<JavaPlugin>(owner, parentStateMachine) {

    override fun onEnable() {
        object: BukkitRunnable() {
            override fun run() {
                parentStateMachine.goto(ExampleStateEnum.STATE_2)
            }
        }.runTaskLater(holder, 20 * 5)
    }
}
```
<br>

The [`onEnable()`](https://github.com/Dearliet/StateControl/wiki/Documentation#onenable) method of `MyFirstNonLinearState` schedules a task that will run after 5 seconds. When the task is executed, it calls the [`goto()`](https://github.com/Dearliet/StateControl/wiki/Documentation#gotostatekey) method on the [`State::parentStateMachine`](https://github.com/Dearliet/StateControl/wiki/Documentation#properties-1) property, which causes the state machine to transition to the state represented by `ExampleStateEnum.STATE_2` in the states map. 

An alternative, simpler way to achieve this automatic transition is to use the [`TimerState`](https://github.com/Dearliet/StateControl/wiki/Documentation#timerstate) class, a built-in extension of the [`State`](https://github.com/Dearliet/StateControl/wiki/Documentation#state) class.

<br>

> Here's an alternate example using the [`TimerState`](https://github.com/Dearliet/StateControl/wiki/Documentation#timerstate) class:

```kotlin
class MyFirstNonLinearState(owner: JavaPlugin, override val parentStateMachine: ExampleNonLinearStateMachine)
    : TimerState<JavaPlugin>(owner, parentStateMachine) {

    override val units: Long
        get() = 5

    override val ticksPerUnit: Long
        get() = 20

    override fun onComplete() {
        parentStateMachine.goto(ExampleStateEnum.STATE_2)
    }
}
```
<br>

## Performing an Event-driven Transition

To handle events, the [`State`](https://github.com/Dearliet/StateControl/wiki/Documentation#state) and [`StateMachine`](https://github.com/Dearliet/StateControl/wiki/Documentation#statemachine) classes use the [`Listener`](https://jd.papermc.io/paper/1.19/org/bukkit/event/Listener.html) interface inherited from their parent class, [`BaseState`](https://github.com/Dearliet/StateControl/wiki/Documentation#basestate). When a state is enabled, its event handlers are automatically registered, and when it's disabled, they're unregistered.

<br>

> Here's an example of an event-driven transition:

```kotlin
class MySecondNonLinearState(owner: JavaPlugin, override val parentStateMachine: ExampleNonLinearStateMachine)
    : State<JavaPlugin>(owner, parentStateMachine) {

    @EventHandler
    fun onBlockBreak(e: BlockBreakEvent) {
        if(e.block.type == Material.DIRT) {
            parentStateMachine.goto(ExampleStateEnum.STATE_1)
        }
    }
}
```
<br>

In this example, the `MySecondNonLinearState` class listens for a `BlockBreakEvent`. If a dirt block is broken, the state machine will transition to the state represented by `ExampleStateEnum.STATE_1` in the states map using the [`goto()`](https://github.com/Dearliet/StateControl/wiki/Documentation#gotostatekey) method.
<br><br><br>

# Starting the State Machine

Lastly, to start a state machine, simply create an instance of it and call its [`start()`](https://github.com/Dearliet/StateControl/wiki/Documentation#start) method.

<br>

> Here's an example using the `ExampleNonLinearStateMachine` in the context of a `JavaPlugin`:

```kotlin
class MyPlugin : JavaPlugin() {

    override fun onEnable() {
	StateControl.setImplementation(this)
        ExampleNonLinearStateMachine(this).start()
    }
}
```
<br><br><br>