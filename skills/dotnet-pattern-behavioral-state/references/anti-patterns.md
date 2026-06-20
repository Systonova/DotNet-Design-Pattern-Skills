# State: Anti-patterns (WRONG vs FIX)

Each entry lists the symptom, the WRONG code, why it fails in C#/.NET, and the FIX.

## 1. The same status switch duplicated across every method

**Symptom:** several methods each `switch`/`if-else` on the same status field. Adding a status
forces edits to every method, and a missed branch is a silent bug.

```csharp
// WRONG: behavior + transition logic re-implemented per method.
public sealed class Order
{
    private string _status = "New";

    public void Pay()
    {
        switch (_status)
        {
            case "New":     _status = "Paid"; break;
            case "Paid":    throw new InvalidOperationException("Already paid.");
            case "Shipped": throw new InvalidOperationException("Already paid.");
            // forgot "Cancelled" -> falls through, no error
        }
    }
    public void Ship()
    {
        switch (_status)
        {
            case "Paid":    _status = "Shipped"; break;
            case "New":     throw new InvalidOperationException("Pay first.");
            // every method repeats this ladder...
        }
    }
}
```

**Why it fails in .NET:** the status is a stringly-typed field with no exhaustiveness checking,
so a forgotten `case` silently does nothing. The transition rules are smeared across methods,
making the FSM impossible to read in one place and easy to break when a state is added.

```csharp
// FIX: one class per state owns its legal actions; the Context just delegates.
public interface IOrderState
{
    IOrderState Pay();
    IOrderState Ship();
    string Name { get; }
}

public sealed class NewOrder : IOrderState
{
    public string Name => "New";
    public IOrderState Pay() => new PaidOrder();
    public IOrderState Ship() => throw new InvalidOperationException("Pay first.");
}

public sealed class PaidOrder : IOrderState
{
    public string Name => "Paid";
    public IOrderState Pay() => throw new InvalidOperationException("Already paid.");
    public IOrderState Ship() => new ShippedOrder();
}

public sealed class ShippedOrder : IOrderState
{
    public string Name => "Shipped";
    public IOrderState Pay() => throw new InvalidOperationException("Already paid.");
    public IOrderState Ship() => throw new InvalidOperationException("Already shipped.");
}

public sealed class Order
{
    private IOrderState _state = new NewOrder();
    public string Status => _state.Name;
    public void Pay()  => _state = _state.Pay();
    public void Ship() => _state = _state.Ship();
}
```

## 2. Calling it State when the objects never transition (it is Strategy)

**Symptom:** independent algorithms plugged in by the client, dressed up as "states" even
though none of them ever swaps another in.

```csharp
// WRONG: "states" that never reference or produce each other = Strategy mislabeled.
public interface ICompressionState { byte[] Compress(byte[] data); }
public sealed class GzipState : ICompressionState { public byte[] Compress(byte[] d) => d; /* ... */ }
public sealed class BrotliState : ICompressionState { public byte[] Compress(byte[] d) => d; /* ... */ }

public sealed class Archiver
{
    private ICompressionState _state;
    public Archiver(ICompressionState state) => _state = state;   // client picks; never transitions
    public byte[] Save(byte[] d) => _state.Compress(d);
}
```

**Why it fails:** these objects are interchangeable algorithms chosen by the client and never
trigger transitions between each other — the defining trait of State is absent. Labeling it
State hides that the client (not the objects) drives selection, misleading future maintainers.

```csharp
// FIX: name it Strategy; the structure is identical but the intent is now honest.
public interface ICompressionStrategy { byte[] Compress(byte[] data); }
public sealed class GzipStrategy : ICompressionStrategy { public byte[] Compress(byte[] d) => d; }
public sealed class BrotliStrategy : ICompressionStrategy { public byte[] Compress(byte[] d) => d; }

public sealed class Archiver(ICompressionStrategy strategy)
{
    public byte[] Save(byte[] d) => strategy.Compress(d);   // a pluggable algorithm, not an FSM
}
// Use State only when each state produces the next state (machine.SetState(new Next())).
```

## 3. A single giant transition switch in the Context, called "State"

**Symptom:** all states are an enum and one method holds the entire `switch` deciding the next
state — the conditional was merely moved, not removed, and there are no state classes at all.

```csharp
// WRONG: claims to be the State pattern but is just one centralized switch.
public sealed class TrafficLight
{
    private enum S { Red, Green, Yellow }
    private S _s = S.Red;

    public void Change()
    {
        switch (_s)   // every behavior + transition for every state lives here
        {
            case S.Red:    Console.WriteLine("stop");  _s = S.Green;  break;
            case S.Green:  Console.WriteLine("go");    _s = S.Yellow; break;
            case S.Yellow: Console.WriteLine("slow");  _s = S.Red;    break;
        }
    }
}
```

**Why it fails:** this is fine *as an idiomatic enum FSM* (see the FIX-A), but it is NOT the
State pattern and must not be called one. If behavior per state is rich, this central switch
grows unbounded and reproduces the smell. Decide deliberately: small/trivial -> keep the enum
switch; rich behavior -> use real state classes.

```csharp
// FIX-A (trivial behavior): keep it, but as a clean exhaustive switch expression — and don't
// call it the GoF State pattern. This is the idiomatic .NET FSM.
public enum Light { Red, Green, Yellow }
public static class LightMachine
{
    public static Light Next(Light c) => c switch
    {
        Light.Red => Light.Green, Light.Green => Light.Yellow, Light.Yellow => Light.Red,
        _ => throw new ArgumentOutOfRangeException(nameof(c))
    };
}
```

```csharp
// FIX-B (rich behavior): real state classes — transition lives WITH each state, not centrally.
public interface ILightState { ILightState Next(); string Action { get; } }
public sealed class RedState : ILightState   { public string Action => "stop"; public ILightState Next() => new GreenState(); }
public sealed class GreenState : ILightState { public string Action => "go";   public ILightState Next() => new YellowState(); }
public sealed class YellowState : ILightState{ public string Action => "slow"; public ILightState Next() => new RedState(); }
```

## 4. State classes for a 2-3 state FSM with trivial behavior (over-engineering)

**Symptom:** a full interface + sealed class hierarchy for an on/off toggle where the only
behavior is flipping a bool.

```csharp
// WRONG: ceremony far exceeds the problem.
public interface IToggleState { IToggleState Press(); bool IsOn { get; } }
public sealed class OnState : IToggleState  { public bool IsOn => true;  public IToggleState Press() => new OffState(); }
public sealed class OffState : IToggleState { public bool IsOn => false; public IToggleState Press() => new OnState(); }
public sealed class Toggle
{
    private IToggleState _state = new OffState();
    public bool IsOn => _state.IsOn;
    public void Press() => _state = _state.Press();
}
```

**Why it fails:** three types and an indirection for what a single field does. The class
hierarchy is harder to read than the obvious code and adds no extensibility you will ever use.

```csharp
// FIX: a bool. Reach for State only when behavior genuinely differs per state and grows.
public sealed class Toggle
{
    public bool IsOn { get; private set; }
    public void Press() => IsOn = !IsOn;
}
```

## 5. Silently allowing an illegal transition

**Symptom:** an unhandled action in a state does nothing (or returns the same state) instead of
signalling the error, so invalid moves corrupt the workflow unnoticed.

```csharp
// WRONG: illegal action is a silent no-op.
public sealed class ShippedOrder : IOrderState
{
    public string Name => "Shipped";
    public IOrderState Pay()    => this;   // already paid — but silently "succeeds"
    public IOrderState Cancel() => this;   // can't cancel a shipment — but caller thinks it worked
    public IOrderState Ship()   => this;
}
```

**Why it fails:** the caller believes the action succeeded. A "Cancel" on a shipped order
returns normally, so refund/inventory logic downstream runs on a false premise — a data
integrity bug that no test catches because nothing threw.

```csharp
// FIX: make illegal transitions explicit — throw (or return a typed failure result).
public sealed class ShippedOrder : IOrderState
{
    public string Name => "Shipped";
    public IOrderState Pay()    => throw new InvalidOperationException("Already paid.");
    public IOrderState Cancel() => throw new InvalidOperationException("Cannot cancel a shipment.");
    public IOrderState Ship()   => throw new InvalidOperationException("Already shipped.");
}
```

## 6. Per-context data stored on a shared/singleton state instance

**Symptom:** to avoid allocating a state per transition, a single shared state instance also
holds mutable per-context fields — so two contexts sharing the instance corrupt each other.

```csharp
// WRONG: shared state instance carries per-context data.
public sealed class CountingState : IState
{
    public static readonly CountingState Instance = new();   // shared across all contexts
    private int _hits;                                       // per-context data on a shared object!
    public void Handle(Context c) => Console.WriteLine($"hit #{++_hits}");
}
// Two Context objects both using CountingState.Instance share and clobber _hits.
```

**Why it fails:** sharing a state instance is correct ONLY when the state is immutable/
stateless. Putting per-context counters or buffers on it leaks data across every context that
references the same singleton — a classic shared-mutable-state bug.

```csharp
// FIX: states stay stateless (safe to share); per-context data lives on the Context.
public sealed class CountingState : IState
{
    public static readonly CountingState Instance = new();   // safe: no mutable fields
    public void Handle(Context c) => Console.WriteLine($"hit #{++c.Hits}");
}

public sealed class Context
{
    public int Hits;                                         // per-context data lives here
    private IState _state = CountingState.Instance;
    public void Request() => _state.Handle(this);
}
```

## 7. Non-exhaustive enum machine that falls through

**Symptom:** an enum-based machine uses a `switch` statement without handling every member, so
a newly added enum value silently produces the default/no-op path.

```csharp
// WRONG: add a new Light member later and this returns the input unchanged, no warning.
public static Light Next(Light c)
{
    switch (c)
    {
        case Light.Red:    return Light.Green;
        case Light.Green:  return Light.Yellow;
        // forgot Light.Yellow (and any future member)
    }
    return c;   // silent fall-through
}
```

**Why it fails:** the compiler does not force exhaustiveness on a `switch` statement with a
fall-through return, so the FSM quietly stalls on an unhandled state.

```csharp
// FIX: exhaustive switch EXPRESSION with a throwing discard arm — fails loudly on a new member.
public static Light Next(Light c) => c switch
{
    Light.Red    => Light.Green,
    Light.Green  => Light.Yellow,
    Light.Yellow => Light.Red,
    _            => throw new ArgumentOutOfRangeException(nameof(c), c, "Unhandled light state.")
};
```

## Sources

- DotNetTutorials, State Design Pattern in C#:
  https://dotnettutorials.net/lesson/state-design-pattern/
- Microsoft Learn, `System.Threading.Tasks.TaskStatus`:
  https://learn.microsoft.com/dotnet/api/system.threading.tasks.taskstatus
- Microsoft Learn, switch expression (C# reference):
  https://learn.microsoft.com/dotnet/csharp/language-reference/operators/switch-expression

Verified 2026-06-20.
