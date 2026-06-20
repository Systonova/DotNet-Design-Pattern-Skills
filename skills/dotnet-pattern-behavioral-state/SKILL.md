---
name: dotnet-pattern-behavioral-state
description: >
  Use when an object must change its behavior at runtime depending on an internal
  mode or status, e.g. "I have a giant switch/if-else on a status field that keeps
  growing" or "my order/connection/document behaves differently in each phase and
  the transitions between phases are getting tangled".
  Prevents the sprawling state-checking conditionals scattered across methods, and
  prevents confusing State with Strategy (same structure, different intent: State
  objects know about and trigger transitions between each other; Strategy objects are
  independent algorithms the client picks).
  Covers the State pattern (Context/State/ConcreteState), replacing a state machine
  switch with state classes, finite-state-machine modeling, State vs Strategy, and the
  idiomatic .NET choice between an enum + switch expression for simple FSMs and State
  classes for complex behavior-per-state. Targets C# 13 / .NET 10.
  Keywords: state pattern, state machine, finite state machine, FSM, status field,
  order status, workflow states, state transitions, replace switch with state classes,
  object changes behavior when its state changes, traffic light, vending machine,
  TcpState, TaskStatus, Stateless library, State vs Strategy, how do I model an object
  that behaves differently in different modes, how do I get rid of a huge status switch.
license: MIT
compatibility: "Designed for Claude Code. C# 13 / .NET 10 examples."
metadata:
  author: Systonova
  version: "1.0"
---

# State Design Pattern

Allow an object to alter its behavior when its internal state changes. The object will
appear to change its class.

## Quick Reference

| GoF role      | C# construct                                                              |
| ------------- | ------------------------------------------------------------------------- |
| Context       | `sealed class TrafficLight` — holds a `_state` field, delegates to it      |
| State         | `interface ILightState` (or `abstract class`) — the per-state operations   |
| ConcreteState | `sealed class RedState : ILightState` — behavior for one state + the next  |
| Client        | Drives the Context; never switches on a status field itself               |

| Use when                                                            | Avoid when                                                       |
| ------------------------------------------------------------------- | ---------------------------------------------------------------- |
| An object's behavior depends on its state and changes at runtime    | There are only 2-3 states and behavior barely differs            |
| A large `switch`/`if-else` on a status field is duplicated in methods | A single enum + one `switch` expression already reads cleanly    |
| State transitions are explicit and form a finite-state machine      | States never transition (then it is Strategy, not State)         |
| Adding a new state should not force edits to every method           | The transition table is tiny and unlikely to grow                |

## Decision Tree

```
Should I use State here?
|
+-- Does the object behave DIFFERENTLY depending on an internal mode/status?
|     NO  -> not State; just write the method.
|     YES -> continue
|
+-- Do several methods each branch on that same status field (switch/if-else)?
|     NO  -> a single switch expression may be enough (idiomatic .NET FSM).
|     YES -> continue
|
+-- Do the states TRANSITION between each other (A -> B -> C), forming an FSM?
      NO  -> the modes are independent interchangeable algorithms -> use Strategy.
      YES -> use State: one class per state, each decides its own next state.
```

```
State vs Strategy? (IDENTICAL structure, different intent)
|
+-- Who decides which object is active?
|     The CLIENT picks once and it stays           -> Strategy.
|     The objects themselves swap one another in    -> State.
|
+-- Do the swappable objects KNOW about each other?
|     Independent, unaware of siblings              -> Strategy (pluggable algorithms).
|     Each triggers a transition to a named sibling -> State (a finite-state machine).
|
+-- What varies?
      An algorithm/policy (how to sort, how to pay) -> Strategy.
      An object's behavior across its lifecycle      -> State.
```

## Structure

- **Context** -> `sealed class` that holds a reference to the current State (`_state`) and
  delegates state-dependent requests to it. Exposes a method (e.g. `SetState`) so a state
  can transition the context to the next state.
- **State** -> `interface` (preferred) or `abstract class` declaring one method per
  state-dependent operation, usually taking the Context so the state can trigger transitions.
- **ConcreteState** -> a `sealed class` implementing the behavior for one state AND deciding
  which state comes next. Each concrete state encapsulates one node of the FSM.
- **Client** -> creates the Context and issues requests; it never inspects or switches on a
  status field, because the Context routes each call to the current State.

## Patterns

### 1. Classic GoF State (Context delegates, states trigger transitions)

The Context holds a `_state` and forwards requests to it. Each ConcreteState performs the
work for that state and calls back into the Context to move to the next state. The transition
logic lives *inside the states*, not in a central switch.

```csharp
// State: the per-state operations. Takes the Context so it can trigger transitions.
public interface ILightState
{
    void Next(TrafficLight light);
    string Signal { get; }
}

// Context: holds the current state and delegates to it.
public sealed class TrafficLight
{
    private ILightState _state = new RedState();   // initial state

    public void SetState(ILightState state) => _state = state;
    public void Change() => _state.Next(this);     // delegate; never switch here
    public string Signal => _state.Signal;
}

// ConcreteStates: behavior for one state + the transition to the next.
public sealed class RedState : ILightState
{
    public string Signal => "RED - stop";
    public void Next(TrafficLight light) => light.SetState(new GreenState());
}

public sealed class GreenState : ILightState
{
    public string Signal => "GREEN - go";
    public void Next(TrafficLight light) => light.SetState(new YellowState());
}

public sealed class YellowState : ILightState
{
    public string Signal => "YELLOW - slow";
    public void Next(TrafficLight light) => light.SetState(new RedState());
}
```

```csharp
// Client drives the Context; it never knows which concrete state is active.
var light = new TrafficLight();
for (int i = 0; i < 4; i++)
{
    Console.WriteLine(light.Signal);
    light.Change();
}
// RED - stop
// GREEN - go
// YELLOW - slow
// RED - stop
```

ALWAYS keep transition decisions inside the states (or a transition table) so adding a state
touches only that state, not every method on the Context.

### 2. Replacing a sprawling status switch with state classes

The smell: the same `switch (status)` (or `if-else` ladder) repeated across many methods. Each
new status forces edits to every method and risks missed cases. State refactors each branch
into a class so behavior and the legal next-step live together.

```csharp
// BEFORE (smell): every method re-switches on the same field.
// public void Pay()   { switch (_status) { case "New": ...; case "Paid": throw ...; } }
// public void Ship()  { switch (_status) { case "Paid": ...; case "New": throw ...; } }
// public void Cancel(){ switch (_status) { case "New": ...; case "Shipped": throw ...; } }

// AFTER: one class per status; illegal actions are local and explicit.
public interface IOrderState
{
    IOrderState Pay();
    IOrderState Ship();
    IOrderState Cancel();
    string Name { get; }
}

public sealed class NewOrder : IOrderState
{
    public string Name => "New";
    public IOrderState Pay() => new PaidOrder();
    public IOrderState Ship() => throw new InvalidOperationException("Pay before shipping.");
    public IOrderState Cancel() => new CancelledOrder();
}

public sealed class PaidOrder : IOrderState
{
    public string Name => "Paid";
    public IOrderState Pay() => throw new InvalidOperationException("Already paid.");
    public IOrderState Ship() => new ShippedOrder();
    public IOrderState Cancel() => new CancelledOrder();
}

public sealed class ShippedOrder : IOrderState
{
    public string Name => "Shipped";
    public IOrderState Pay() => throw new InvalidOperationException("Already paid.");
    public IOrderState Ship() => throw new InvalidOperationException("Already shipped.");
    public IOrderState Cancel() => throw new InvalidOperationException("Cannot cancel a shipment.");
}

public sealed class CancelledOrder : IOrderState
{
    public string Name => "Cancelled";
    public IOrderState Pay() => throw new InvalidOperationException("Order is cancelled.");
    public IOrderState Ship() => throw new InvalidOperationException("Order is cancelled.");
    public IOrderState Cancel() => throw new InvalidOperationException("Already cancelled.");
}
```

```csharp
// Context returns the new state from each transition (immutable-state style).
public sealed class Order
{
    private IOrderState _state = new NewOrder();
    public string Status => _state.Name;
    public void Pay()    => _state = _state.Pay();
    public void Ship()   => _state = _state.Ship();
    public void Cancel() => _state = _state.Cancel();
}

var order = new Order();
order.Pay();  order.Ship();
Console.WriteLine(order.Status); // Shipped
```

### 3. Finite-state-machine modeling (explicit, self-documenting transitions)

State *is* an object-oriented FSM: states are nodes, transitions are edges. Modeling them as
classes makes each node's legal edges explicit and compiler-checked. A door FSM with two
states and two events:

```csharp
public interface IDoorState
{
    IDoorState Open();
    IDoorState Close();
}

public sealed class ClosedDoor : IDoorState
{
    public IDoorState Open() => new OpenDoor();
    public IDoorState Close() => this;                  // idempotent edge
}

public sealed class OpenDoor : IDoorState
{
    public IDoorState Open() => this;
    public IDoorState Close() => new ClosedDoor();
}
```

Each state names exactly the events it accepts and where they lead, so the FSM is readable
from the classes alone — no separate diagram needed to know the legal moves.

### 4. State vs Strategy (CRUCIAL: same structure, different intent)

State and Strategy have identical UML. The difference is intent:

- **Strategy**: the client picks one independent algorithm and it stays. The algorithms do
  NOT know about each other and never swap themselves in.
- **State**: the states swap *one another* in as the object's lifecycle advances. Each state
  knows its successor(s) and triggers the transition. State is a finite-state machine.

```csharp
// STRATEGY: client chooses; algorithm is independent and self-contained.
public interface ISortStrategy { void Sort(int[] data); }
public sealed class QuickSort : ISortStrategy { public void Sort(int[] d) => Array.Sort(d); }
// var sorter = new Sorter(new QuickSort());   // client picks once; QuickSort never becomes BubbleSort

// STATE: the state itself decides the next state; transitions are internal.
public interface IGateState { IGateState InsertCoin(); IGateState Push(); }
public sealed class LockedGate : IGateState
{
    public IGateState InsertCoin() => new UnlockedGate();   // transition to a sibling
    public IGateState Push() => this;                       // stays locked
}
public sealed class UnlockedGate : IGateState
{
    public IGateState InsertCoin() => this;
    public IGateState Push() => new LockedGate();           // transition back
}
```

Rule of thumb: if the swappable objects reference and produce each other, it is State; if the
client plugs one in and it stands alone, it is Strategy.

### 5. Idiomatic .NET: enum + switch expression for simple FSMs

For a small FSM with little behavior per state, a class hierarchy is over-engineering. An enum
plus a `switch` expression is the idiomatic .NET form: one transition table, exhaustive, and
trivial to read. PREFER this when the only thing that varies is "which state comes next".

```csharp
public enum Light { Red, Green, Yellow }

public static class LightMachine
{
    // The whole transition table in one exhaustive switch expression.
    public static Light Next(Light current) => current switch
    {
        Light.Red    => Light.Green,
        Light.Green  => Light.Yellow,
        Light.Yellow => Light.Red,
        _            => throw new ArgumentOutOfRangeException(nameof(current))
    };
}

var s = Light.Red;
for (int i = 0; i < 3; i++) { Console.WriteLine(s); s = LightMachine.Next(s); }
// Red
// Green
// Yellow
```

Use State classes (not the enum form) ONCE behavior differs substantially per state — when
each state needs its own data, validation, or several distinct operations — because cramming
rich behavior into a switch reproduces the very smell State exists to remove.

### 6. Idiomatic .NET: the Stateless library for complex machines

For production FSMs with guards, entry/exit actions, sub-states, and many triggers, the
`Stateless` NuGet package configures the machine declaratively instead of hand-rolling classes.

```csharp
using Stateless; // dotnet add package Stateless

public enum Phase { Draft, Review, Published }
public enum Trigger { Submit, Approve, Retract }

var machine = new StateMachine<Phase, Trigger>(Phase.Draft);
machine.Configure(Phase.Draft).Permit(Trigger.Submit, Phase.Review);
machine.Configure(Phase.Review)
       .Permit(Trigger.Approve, Phase.Published)
       .Permit(Trigger.Retract, Phase.Draft);
machine.Configure(Phase.Published).Permit(Trigger.Retract, Phase.Draft);

machine.Fire(Trigger.Submit);
machine.Fire(Trigger.Approve);
Console.WriteLine(machine.State); // Published
```

PREFER Stateless when the machine grows guards/actions/hierarchies; PREFER hand-rolled State
classes when each state carries domain logic you want under direct test, and the enum + switch
form for the simplest tables.

## .NET in the wild

- **`System.Net.NetworkInformation.TcpState`**: a TCP connection moves through `Listen`,
  `SynSent`, `Established`, `CloseWait`, `TimeWait`, `Closed`, ... — a textbook protocol FSM
  exposed as an enum; the OS connection is the Context whose behavior changes per state.
- **`System.Threading.Tasks.TaskStatus`**: a `Task` transitions `Created` -> `WaitingForActivation`
  -> `Running` -> `RanToCompletion`/`Faulted`/`Canceled`. What a `Task` permits (await result,
  observe exception) depends on its current status — the State pattern at the runtime level.
- **Order / workflow status machines**: e-commerce orders (`New -> Paid -> Shipped -> Delivered`,
  with `Cancelled`/`Refunded`) and document/approval workflows are the canonical business FSMs;
  modeled with State classes or the `Stateless` library.
- **`Stateless` NuGet library**: the de-facto .NET state-machine library, used for connection
  managers, workflow engines, and device controllers where transitions need guards and actions.

## Anti-patterns (summary)

- NEVER scatter the same `switch (status)` across many methods — that duplication is exactly
  the smell State removes; refactor each branch into a state class or a single switch table.
- NEVER use State when the objects never transition between each other — that is Strategy;
  mislabeling it hides whether the client or the objects drive selection.
- NEVER put the entire transition table inside the Context as one giant switch *and* call it
  the State pattern — the transitions must live with the states (or a declared table).
- NEVER reach for State classes for a 2-3 state FSM with trivial behavior — an enum + switch
  expression is clearer; the class hierarchy is over-engineering there.
- NEVER let a ConcreteState silently allow an illegal transition — throw or no-op explicitly so
  invalid moves are visible, not data-corrupting.
- NEVER store cross-state mutable data on a shared/singleton state instance that the FSM treats
  as per-context — it bleeds across contexts; keep context data on the Context.
- NEVER forget a case in an enum-based machine — use an exhaustive `switch` expression with a
  `_ => throw` arm so a new enum member fails loudly instead of falling through.

Full detail with WRONG/FIX code in `references/anti-patterns.md`.

## Cross-references

- `dotnet-pattern-behavioral-strategy` — identical structure to State; the sibling to compare
  against. Strategy plugs in an independent algorithm; State swaps lifecycle-aware states.
- `dotnet-pattern-core-overview` — the catalog and how the behavioral patterns relate.

## Sources

- DotNetTutorials, State Design Pattern in C#:
  https://dotnettutorials.net/lesson/state-design-pattern/
- Microsoft Learn, `System.Net.NetworkInformation.TcpState`:
  https://learn.microsoft.com/dotnet/api/system.net.networkinformation.tcpstate
- Microsoft Learn, `System.Threading.Tasks.TaskStatus`:
  https://learn.microsoft.com/dotnet/api/system.threading.tasks.taskstatus
- Microsoft Learn, switch expression (C# reference):
  https://learn.microsoft.com/dotnet/csharp/language-reference/operators/switch-expression

Verified 2026-06-20.
