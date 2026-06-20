# Core Overview : Meta anti-patterns

These are the cross-cutting mistakes in HOW people apply patterns, independent of any
single pattern. The per-pattern misuses live in each pattern skill's `anti-patterns.md`.
Each entry gives the symptom, WRONG code, why it fails in C# / .NET, and the FIX.

## Anti-pattern 1 : Pattern-itis (over-engineering)

Symptom: a feature that is three lines of logic ships with a factory, an interface, a
strategy, and a mediator "to be flexible". Indirection grows; no variation ever arrives.

WRONG:
```csharp
public interface IGreetingStrategy { string Greet(string name); }
public sealed class FormalGreeting : IGreetingStrategy
{
    public string Greet(string name) => $"Good day, {name}.";
}
public sealed class GreetingFactory
{
    public IGreetingStrategy Create() => new FormalGreeting();
}
// ...later
var greeter = new GreetingFactory().Create();
Console.WriteLine(greeter.Greet("Ada"));
```

Why it fails in .NET: there is exactly one strategy and one factory output. The
abstraction buys no OCP benefit because nothing extends it; it only adds files, names,
and indirection a reader must trace. This is YAGNI violated.

FIX:
```csharp
static string Greet(string name) => $"Good day, {name}.";
Console.WriteLine(Greet("Ada"));   // Output: Good day, Ada.
```
Add the interface and a second implementation the day a SECOND greeting actually exists.
Pattern first, problem never is the failure mode. See `dotnet-pattern-core-overview`
"Choosing well".

## Anti-pattern 2 : A Strategy that should be a `Func<>`

Symptom: a one-method interface with a class per implementation, none of which hold
state or dependencies. The class hierarchy is ceremony around a function.

WRONG:
```csharp
public interface IDiscount { decimal Apply(decimal price); }
public sealed class TenPercentOff : IDiscount
{
    public decimal Apply(decimal price) => price * 0.9m;
}
public sealed class FiveOff : IDiscount
{
    public decimal Apply(decimal price) => price - 5m;
}

decimal Checkout(decimal price, IDiscount discount) => discount.Apply(price);
```

Why it fails in .NET: C# has first-class functions. A single-method, stateless strategy
is exactly `Func<decimal, decimal>`. The interface adds two type declarations and a `new`
per use for zero gain.

FIX:
```csharp
decimal Checkout(decimal price, Func<decimal, decimal> discount) => discount(price);

Console.WriteLine(Checkout(100m, p => p * 0.9m));  // Output: 90.0
Console.WriteLine(Checkout(100m, p => p - 5m));    // Output: 95.0
```
Keep the `IStrategy` interface only when a strategy needs injected dependencies,
multiple methods, or DI registration. Detail: `dotnet-pattern-behavioral-strategy`.

## Anti-pattern 3 : A Singleton that should be a DI registration

Symptom: a hand-rolled `static` Singleton used as a global, mutable god-object reached
from anywhere — hiding dependencies and blocking tests.

WRONG:
```csharp
public sealed class Database
{
    public static Database Instance { get; } = new();
    public List<string> Rows { get; } = [];   // global mutable state
    private Database() { }
}

public sealed class OrderService
{
    public void Save(string row) => Database.Instance.Rows.Add(row);  // hidden dependency
}
```

Why it fails in .NET: `Database.Instance` is invisible in `OrderService`'s signature, so
the coupling is hidden and untestable — you cannot substitute a fake in a unit test, and
shared mutable static state causes cross-test bleed and threading hazards. It violates
DIP (high-level code depends on a concrete) and SRP (the class also owns its lifetime).

FIX:
```csharp
using Microsoft.Extensions.DependencyInjection;

public interface IDatabase { void Add(string row); }
public sealed class Database : IDatabase
{
    private readonly List<string> _rows = [];
    public void Add(string row) => _rows.Add(row);
}

public sealed class OrderService(IDatabase db)   // dependency is explicit
{
    public void Save(string row) => db.Add(row);
}

var services = new ServiceCollection();
services.AddSingleton<IDatabase, Database>();    // one instance, container-owned
services.AddTransient<OrderService>();
var provider = services.BuildServiceProvider();
provider.GetRequiredService<OrderService>().Save("row-1");
```
The container still guarantees ONE instance, but the dependency is explicit, swappable,
and testable. Detail: `dotnet-pattern-creational-singleton`,
`dotnet-pattern-architectural-dependency-injection`.

## Anti-pattern 4 : Cargo-culting Java GoF forms into C#

Symptom: porting the 1994 Java structure verbatim instead of the idiomatic .NET
realization — hand-rolled observer lists instead of `event`/`IObservable<T>`, custom
iterator classes instead of `yield`, a Visitor where a `switch` expression fits.

WRONG (hand-rolled Observer, the textbook Java shape):
```csharp
public sealed class Stock
{
    private readonly List<Action<decimal>> _observers = [];
    public void Subscribe(Action<decimal> o) => _observers.Add(o);
    public void Unsubscribe(Action<decimal> o) => _observers.Remove(o);
    public void SetPrice(decimal price)
    {
        foreach (var o in _observers) o(price);   // manual fan-out, no thread safety
    }
}
```

Why it fails in .NET: you are re-implementing what C# `event` (and `IObservable<T>` for
push streams) already provide — subscription, multicast, and `-=` removal — with less
safety and more code.

FIX (idiomatic .NET `event`):
```csharp
public sealed class Stock
{
    public event Action<decimal>? PriceChanged;
    public void SetPrice(decimal price) => PriceChanged?.Invoke(price);
}

var stock = new Stock();
stock.PriceChanged += p => Console.WriteLine($"Price: {p}");
stock.SetPrice(101.5m);   // Output: Price: 101.5
```

WRONG (over-engineered Visitor for a closed, small hierarchy):
```csharp
public interface IShapeVisitor { double Visit(Circle c); double Visit(Square s); }
public abstract class Shape { public abstract double Accept(IShapeVisitor v); }
// ...double-dispatch boilerplate across every shape and visitor...
```

FIX (idiomatic .NET pattern-matching `switch` over a sealed hierarchy):
```csharp
public abstract record Shape;
public sealed record Circle(double R) : Shape;
public sealed record Square(double Side) : Shape;

static double Area(Shape s) => s switch
{
    Circle c => Math.PI * c.R * c.R,
    Square q => q.Side * q.Side,
    _ => throw new ArgumentOutOfRangeException(nameof(s)),
};

Console.WriteLine(Area(new Square(3)));   // Output: 9
```
Use the full Visitor only when operations are added FAR more often than node types and a
`switch` would be edited in many places. The rule across all four: reach for the .NET
language feature first; adopt the classic GoF structure when the feature stops scaling.
Detail: `dotnet-pattern-behavioral-observer`, `dotnet-pattern-behavioral-iterator`,
`dotnet-pattern-behavioral-visitor`.

## Sources

- DotNetTutorials Design Patterns course: https://dotnettutorials.net/course/dot-net-design-patterns/
- Observer design pattern in .NET: https://learn.microsoft.com/dotnet/standard/events/observer-design-pattern
- Events (C# `event`): https://learn.microsoft.com/dotnet/csharp/programming-guide/events/
- Iterators (`yield`): https://learn.microsoft.com/dotnet/csharp/iterators
- Pattern matching (`switch` expression): https://learn.microsoft.com/dotnet/csharp/fundamentals/functional/pattern-matching
- Dependency injection in .NET: https://learn.microsoft.com/dotnet/core/extensions/dependency-injection

Verified 2026-06-20.
