# State: Complete Runnable Programs

Each program is self-contained. Drop it into a `net10.0` console project (nullable enabled,
implicit usings) and run with `dotnet run`. Expected console output is shown as comments.
Example 4 needs `dotnet add package Stateless`.

## Example 1: Classic GoF State — a vending machine FSM

Demonstrates Context/State/ConcreteState, the Context delegating to its current state, and
each state triggering the transition to the next state. The states reference one another, so
they form a finite-state machine — the defining trait of State (vs Strategy).

```csharp
namespace StateDemo.Classic;

// State: per-state operations. Each takes the Context so it can trigger transitions.
public interface IVendingState
{
    void InsertCoin(VendingMachine machine);
    void Dispense(VendingMachine machine);
    string Name { get; }
}

// Context: holds the current state and delegates to it; never switches on a status field.
public sealed class VendingMachine
{
    private IVendingState _state = new Idle();
    public int Stock { get; set; } = 2;

    public void SetState(IVendingState state) => _state = state;
    public string State => _state.Name;

    public void InsertCoin() => _state.InsertCoin(this);
    public void Dispense()   => _state.Dispense(this);
}

// ConcreteStates: behavior for one state + the transition to the next.
public sealed class Idle : IVendingState
{
    public string Name => "Idle";
    public void InsertCoin(VendingMachine m)
    {
        if (m.Stock == 0) { Console.WriteLine("Sold out."); m.SetState(new SoldOut()); return; }
        Console.WriteLine("Coin accepted.");
        m.SetState(new Ready());
    }
    public void Dispense(VendingMachine m) => Console.WriteLine("Insert a coin first.");
}

public sealed class Ready : IVendingState
{
    public string Name => "Ready";
    public void InsertCoin(VendingMachine m) => Console.WriteLine("Coin already inserted.");
    public void Dispense(VendingMachine m)
    {
        m.Stock--;
        Console.WriteLine($"Dispensed. Stock left: {m.Stock}");
        m.SetState(m.Stock == 0 ? new SoldOut() : new Idle());
    }
}

public sealed class SoldOut : IVendingState
{
    public string Name => "SoldOut";
    public void InsertCoin(VendingMachine m) => Console.WriteLine("Sold out — coin returned.");
    public void Dispense(VendingMachine m)  => Console.WriteLine("Sold out — nothing to dispense.");
}

public static class Program
{
    public static void Main()
    {
        var machine = new VendingMachine();          // Stock = 2
        machine.Dispense();                           // Insert a coin first.
        machine.InsertCoin();                         // Coin accepted.        -> Ready
        machine.Dispense();                           // Dispensed. Stock left: 1 -> Idle
        machine.InsertCoin();                         // Coin accepted.        -> Ready
        machine.Dispense();                           // Dispensed. Stock left: 0 -> SoldOut
        Console.WriteLine($"Final state: {machine.State}");
        machine.InsertCoin();                         // Sold out — coin returned.
    }
}

// Expected output:
// Insert a coin first.
// Coin accepted.
// Dispensed. Stock left: 1
// Coin accepted.
// Dispensed. Stock left: 0
// Final state: SoldOut
// Sold out — coin returned.
```

## Example 2: Replacing a sprawling status switch with state classes (order workflow)

Shows the refactor away from a duplicated `switch (status)` in every method. Each state class
owns its legal actions; illegal transitions throw locally instead of being scattered defaults.
Transitions return the next state (immutable-state style), so the Context stays tiny.

```csharp
namespace StateDemo.OrderWorkflow;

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

public sealed class Order
{
    private IOrderState _state = new NewOrder();
    public string Status => _state.Name;
    public void Pay()    => _state = _state.Pay();
    public void Ship()   => _state = _state.Ship();
    public void Cancel() => _state = _state.Cancel();
}

public static class Program
{
    public static void Main()
    {
        var order = new Order();
        Console.WriteLine(order.Status);   // New
        order.Pay();
        Console.WriteLine(order.Status);   // Paid
        order.Ship();
        Console.WriteLine(order.Status);   // Shipped

        try { order.Cancel(); }
        catch (InvalidOperationException ex) { Console.WriteLine($"Rejected: {ex.Message}"); }
    }
}

// Expected output:
// New
// Paid
// Shipped
// Rejected: Cannot cancel a shipment.
```

## Example 3: Idiomatic .NET — enum + switch expression FSM (traffic light)

When behavior per state is trivial (only "which state comes next"), the idiomatic .NET form is
an enum plus an exhaustive `switch` expression. No class hierarchy; the whole transition table
is one place, and the `_ => throw` arm makes a missed case fail loudly.

```csharp
namespace StateDemo.EnumFsm;

public enum Light { Red, Green, Yellow }

public static class LightMachine
{
    public static Light Next(Light current) => current switch
    {
        Light.Red    => Light.Green,
        Light.Green  => Light.Yellow,
        Light.Yellow => Light.Red,
        _            => throw new ArgumentOutOfRangeException(nameof(current))
    };

    public static string Action(Light current) => current switch
    {
        Light.Red    => "STOP",
        Light.Green  => "GO",
        Light.Yellow => "SLOW",
        _            => throw new ArgumentOutOfRangeException(nameof(current))
    };
}

public static class Program
{
    public static void Main()
    {
        var state = Light.Red;
        for (int i = 0; i < 5; i++)
        {
            Console.WriteLine($"{state}: {LightMachine.Action(state)}");
            state = LightMachine.Next(state);
        }
    }
}

// Expected output:
// Red: STOP
// Green: GO
// Yellow: SLOW
// Red: STOP
// Green: GO
```

## Example 4: Idiomatic .NET — the Stateless library (document approval)

For richer machines with guards/actions/many triggers, `Stateless` configures the FSM
declaratively. The library is the Context; you declare nodes and permitted edges. Run
`dotnet add package Stateless` first.

```csharp
namespace StateDemo.Stateless;

using Stateless; // dotnet add package Stateless

public enum Phase { Draft, Review, Published }
public enum Trigger { Submit, Approve, Reject, Retract }

public sealed class Document
{
    private readonly StateMachine<Phase, Trigger> _machine;

    public Document()
    {
        _machine = new StateMachine<Phase, Trigger>(Phase.Draft);

        _machine.Configure(Phase.Draft)
                .OnEntry(() => Console.WriteLine("-> Draft"))
                .Permit(Trigger.Submit, Phase.Review);

        _machine.Configure(Phase.Review)
                .OnEntry(() => Console.WriteLine("-> Review"))
                .Permit(Trigger.Approve, Phase.Published)
                .Permit(Trigger.Reject, Phase.Draft);

        _machine.Configure(Phase.Published)
                .OnEntry(() => Console.WriteLine("-> Published"))
                .Permit(Trigger.Retract, Phase.Draft);
    }

    public Phase State => _machine.State;
    public bool CanFire(Trigger t) => _machine.CanFire(t);
    public void Fire(Trigger t) => _machine.Fire(t);
}

public static class Program
{
    public static void Main()
    {
        var doc = new Document();
        Console.WriteLine($"Start: {doc.State}");
        doc.Fire(Trigger.Submit);                 // -> Review
        doc.Fire(Trigger.Approve);                // -> Published
        Console.WriteLine($"Can retract? {doc.CanFire(Trigger.Retract)}");
        Console.WriteLine($"Can approve? {doc.CanFire(Trigger.Approve)}");
        doc.Fire(Trigger.Retract);                // -> Draft
        Console.WriteLine($"End: {doc.State}");
    }
}

// Expected output:
// Start: Draft
// -> Review
// -> Published
// Can retract? True
// Can approve? False
// -> Draft
// End: Draft
```

## Sources

- DotNetTutorials, State Design Pattern in C#:
  https://dotnettutorials.net/lesson/state-design-pattern/
- Microsoft Learn, `System.Threading.Tasks.TaskStatus`:
  https://learn.microsoft.com/dotnet/api/system.threading.tasks.taskstatus
- Microsoft Learn, switch expression (C# reference):
  https://learn.microsoft.com/dotnet/csharp/language-reference/operators/switch-expression

Verified 2026-06-20.
