# State: Participants, Structure, and API Surface

## Participant roles and responsibilities

| Role          | Responsibility                                                                                              |
| ------------- | ---------------------------------------------------------------------------------------------------------- |
| Context       | Holds a reference to the current State (`_state`) and delegates every state-dependent request to it. Exposes a way for a state to change the context's current state (e.g. `SetState`). The client interacts only with the Context. |
| State         | Declares the interface for the per-state behavior — one method per state-dependent operation. In C#: an `interface` (preferred) or an `abstract` class. Methods usually receive the Context (or return the next state) so transitions can be triggered. |
| ConcreteState | Implements the behavior associated with one state AND encodes the transition(s) to the next state(s). One class per node of the finite-state machine. A `sealed class`. |
| Client        | Creates the Context and issues requests. It never switches on a status field; the Context routes each call to the active State. |

The defining trait versus Strategy: ConcreteState objects *know about and create one another*.
A state's method decides which state comes next, so the set of states forms a finite-state
machine. With Strategy the swappable objects are independent and never reference each other.

## Text UML / ASCII class diagram

```
        +-----------------------------+        +---------------------------+
        |         Context             |        |     <<interface>>         |
        +-----------------------------+        |          State            |
        | - state : State             |<>----->+---------------------------+
        | + Request()                 | holds  | + Handle(Context)         |
        |     -> state.Handle(this)   |        +-------------+-------------+
        | + SetState(State)           |                      ^ implements
        +-----------------------------+         +------------+------------+
                  ^                              |                        |
                  | client uses        +---------+--------+     +---------+--------+
               Client                  | ConcreteStateA   |     | ConcreteStateB   |
                                       +------------------+     +------------------+
                                       | + Handle(ctx) {  |     | + Handle(ctx) {  |
                                       |   ctx.SetState(  |     |   ctx.SetState(  |
                                       |     new B());    |     |     new A());    |
                                       | }                |     | }                |
                                       +------------------+     +------------------+

  ConcreteStateA references ConcreteStateB (and vice versa): the states form the FSM.
```

## The finite-state machine (runtime view)

```
   Request           Request            Request
 +--------+  ---->  +--------+  ---->  +--------+  ---->  (back to A)
 | StateA |         | StateB |         | StateC |
 +--------+         +--------+         +--------+
      ^                                     |
      +-------------------------------------+

 The Context's _state pointer moves along these edges. Each ConcreteState owns the
 edges leaving it; adding a node touches only the affected states, not the Context.
```

## API surface and framework hooks

| Hook / type                          | Signature / form                                                | Role it plays   |
| ------------------------------------ | --------------------------------------------------------------- | --------------- |
| State interface                      | `interface IState { IState Handle(); }` or `void Handle(Context)` | State          |
| Context field + delegate             | `private IState _state; public void Request() => _state.Handle(this);` | Context  |
| Transition hook                      | `public void SetState(IState s) => _state = s;`                 | Context         |
| Concrete state                       | `sealed class ConcreteA : IState { public IState Handle() => new ConcreteB(); }` | ConcreteState |
| Enum FSM (idiomatic)                 | `static TState Next(TState s) => s switch { ... };`             | switch-expression FSM |
| `System.Net.NetworkInformation.TcpState` | `enum TcpState { Closed, Listen, SynSent, Established, ... }` | BCL state machine |
| `System.Threading.Tasks.TaskStatus`  | `enum TaskStatus { Created, Running, RanToCompletion, Faulted, Canceled, ... }` | BCL state machine |
| `Stateless.StateMachine<TState,TTrigger>` | `Configure(state).Permit(trigger, nextState)`             | declarative FSM |

### `TcpState` as a state machine

`TcpState` is the BCL's enumeration of TCP connection states. The connection (the Context)
behaves differently in each state — `Listen` accepts inbound, `Established` carries data,
`TimeWait` is winding down — and the transitions follow the TCP protocol FSM.

```csharp
namespace System.Net.NetworkInformation
{
    public enum TcpState
    {
        Unknown, Closed, Listen, SynSent, SynReceived, Established,
        FinWait1, FinWait2, CloseWait, Closing, LastAck, TimeWait, DeleteTcb
    }
}
```

### `TaskStatus` transitions

A `Task` is a Context whose permitted operations depend on its `Status`. The runtime advances
the status through the lifecycle; awaiting, reading `Result`, or observing `Exception` is only
meaningful in the appropriate terminal state.

```csharp
namespace System.Threading.Tasks
{
    public enum TaskStatus
    {
        Created, WaitingForActivation, WaitingToRun, Running,
        WaitingForChildrenToComplete, RanToCompletion, Canceled, Faulted
    }
}
```

### `Stateless` declarative configuration

```csharp
// signatures (Stateless)
public class StateMachine<TState, TTrigger>
{
    public StateMachine(TState initialState);
    public StateConfiguration Configure(TState state);
    public void Fire(TTrigger trigger);
    public TState State { get; }
    public bool CanFire(TTrigger trigger);
}

public class StateConfiguration
{
    public StateConfiguration Permit(TTrigger trigger, TState destinationState);
    public StateConfiguration PermitIf(TTrigger trigger, TState destination, Func<bool> guard);
    public StateConfiguration OnEntry(Action entryAction);
    public StateConfiguration OnExit(Action exitAction);
}
```

## Consequences (benefits and liabilities)

| Benefits                                                              | Liabilities                                                              |
| --------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| Localizes state-specific behavior — one class per state               | Introduces a class per state; many tiny classes for large FSMs          |
| Makes transitions explicit and the FSM self-documenting               | Transition logic is distributed across states (no single overview file)  |
| Removes duplicated `switch`/`if-else` ladders from the Context        | Over-engineering for 2-3 trivial states (enum + switch is simpler)      |
| Adding a state need not touch every Context method                    | States referencing each other can create a tangle if poorly structured  |
| The Context stays small and stable; behavior lives in states          | Object churn if a new state instance is created on every transition     |

## Relationship to other patterns

- **Strategy**: structurally identical. Strategy varies an algorithm chosen by the client and
  the strategies are independent; State varies behavior across a lifecycle and the states
  trigger transitions among themselves (a finite-state machine). This is the single most
  important comparison for the State pattern.
- **Flyweight**: stateless ConcreteState objects can be shared as flyweights (one instance per
  state, reused across all contexts) since they hold no per-context data.
- **Singleton**: ConcreteStates are often implemented as singletons when they carry no data,
  to avoid allocating a new state object on every transition.
- **Command**: both encapsulate behavior in objects; Command parameterizes a request, State
  parameterizes the object's mode and the legal next steps.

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
