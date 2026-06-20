# SOLID Overview : Worked before/after refactor

Two complete, copy-ready C# 13 / .NET 10 programs. Program 1 is a single class that
violates all five principles at once. Program 2 is the same feature refactored so each
principle holds, showing how the principles converge into ordinary dependency-injected,
interface-based, polymorphic .NET code. A third short program isolates the LSP fix.

Each program is a self-contained console app (top-level statements). Paste into a
project targeting `net10.0` and run.

## Program 1 : the SOLID violation (god class)

This `OrderProcessor` parses, validates, computes a discount with a `switch`, saves to a
hard-coded database, and emails the customer. It breaks SRP (many reasons to change),
OCP (new customer tier means editing the `switch`), DIP (news-up `SqlConnection`/SMTP and
reads `DateTime.Now`), and is therefore untestable.

```csharp
// File: Program.cs  (anti-example: do NOT ship this)
namespace SolidDemo.Before;

public sealed class Order
{
    public required string Customer { get; init; }
    public required decimal Amount { get; init; }
    public required string Tier { get; init; } // "Standard" | "Gold" | "Platinum"
}

public sealed class OrderProcessor
{
    public void Process(Order order)
    {
        // Responsibility 1: validation
        if (order.Amount <= 0)
            throw new ArgumentException("Amount must be positive.");

        // Responsibility 2: discount policy with an OCP-violating switch.
        decimal discount = order.Tier switch
        {
            "Gold" => 0.10m,
            "Platinum" => 0.20m,
            _ => 0m,
        };
        decimal total = order.Amount * (1 - discount);

        // Responsibility 3: persistence, with a DIP violation (concrete + DateTime.Now).
        // Simulated here instead of a real SqlConnection so the sample runs.
        Console.WriteLine($"[DB] INSERT {order.Customer} {total:C} at {DateTime.Now:t}");

        // Responsibility 4: notification, also a DIP violation (concrete SMTP).
        Console.WriteLine($"[SMTP] Mailed {order.Customer}: charged {total:C}");
    }
}

public static class Program
{
    public static void Main()
    {
        var processor = new OrderProcessor();
        processor.Process(new Order { Customer = "Ada", Amount = 100m, Tier = "Gold" });
        // Output (time varies):
        // [DB] INSERT Ada $90.00 at 9:15 AM
        // [SMTP] Mailed Ada: charged $90.00
    }
}
```

Problems, by principle:
- SRP : four reasons to change live in one method.
- OCP : a new "Diamond" tier forces editing the tested `switch`.
- DIP : the class hard-codes DB, SMTP, and the clock, so a unit test cannot run offline
  or assert deterministic output.
- LSP / ISP : not yet visible because there are no abstractions to violate or segregate.

## Program 2 : refactored to satisfy SOLID

SRP splits the four jobs into separate types. OCP makes the discount policy an
extension point (`IDiscountPolicy`) so a new tier is a new class. DIP puts `IClock`,
`IOrderRepository`, and `INotifier` behind interfaces injected via the constructor. ISP
keeps each interface tiny (one role each). LSP holds because every implementation honors
its interface's contract. The result is unit-testable with hand-written fakes.

```csharp
// File: Program.cs  (refactored)
namespace SolidDemo.After;

public sealed record Order(string Customer, decimal Amount, string Tier);

// --- DIP abstractions: small role interfaces (also satisfies ISP) ---
public interface IClock { DateTime Now { get; } }
public interface IOrderRepository { void Save(Order order, decimal total, DateTime at); }
public interface INotifier { void Notify(string customer, decimal total); }

// --- OCP extension point: discount policy as a Strategy ---
public interface IDiscountPolicy { decimal RateFor(string tier); }

// One class = one reason to change (SRP). Adding a tier = adding/extending a policy
// without editing existing tested code (OCP).
public sealed class TierDiscountPolicy : IDiscountPolicy
{
    private readonly IReadOnlyDictionary<string, decimal> _rates =
        new Dictionary<string, decimal>
        {
            ["Gold"] = 0.10m,
            ["Platinum"] = 0.20m,
            ["Diamond"] = 0.30m, // added with zero edits to consumers
        };

    public decimal RateFor(string tier) => _rates.GetValueOrDefault(tier, 0m);
}

// SRP: validation is its own concern.
public sealed class OrderValidator
{
    public void Validate(Order order)
    {
        if (order.Amount <= 0)
            throw new ArgumentException("Amount must be positive.", nameof(order));
    }
}

// High-level policy depends only on abstractions (DIP). Primary constructor injection.
public sealed class OrderProcessor(
    OrderValidator validator,
    IDiscountPolicy discountPolicy,
    IOrderRepository repository,
    INotifier notifier,
    IClock clock)
{
    public decimal Process(Order order)
    {
        validator.Validate(order);
        decimal total = order.Amount * (1 - discountPolicy.RateFor(order.Tier));
        repository.Save(order, total, clock.Now);
        notifier.Notify(order.Customer, total);
        return total;
    }
}

// --- Concrete details depend on the abstractions (DIP), each substitutable (LSP) ---
public sealed class SystemClock : IClock { public DateTime Now => DateTime.Now; }

public sealed class ConsoleOrderRepository : IOrderRepository
{
    public void Save(Order order, decimal total, DateTime at) =>
        Console.WriteLine($"[DB] INSERT {order.Customer} {total:C} at {at:t}");
}

public sealed class ConsoleNotifier : INotifier
{
    public void Notify(string customer, decimal total) =>
        Console.WriteLine($"[SMTP] Mailed {customer}: charged {total:C}");
}

public static class Program
{
    public static void Main()
    {
        // In a real app a DI container wires these; shown explicitly for clarity.
        var processor = new OrderProcessor(
            new OrderValidator(),
            new TierDiscountPolicy(),
            new ConsoleOrderRepository(),
            new ConsoleNotifier(),
            new SystemClock());

        decimal total = processor.Process(new Order("Ada", 100m, "Gold"));
        Console.WriteLine($"Total billed: {total:C}");
        // Output (time varies):
        // [DB] INSERT Ada $90.00 at 9:15 AM
        // [SMTP] Mailed Ada: charged $90.00
        // Total billed: $90.00
    }
}
```

Because every collaborator is an interface, a unit test injects fakes and asserts the
result with no database, SMTP server, or wall clock:

```csharp
// Conceptual test (xUnit-style) enabled by the DIP refactor.
// var clock = new FixedClock(new DateTime(2026, 6, 20, 9, 0, 0));
// var repo = new InMemoryRepo();
// var sut = new OrderProcessor(new OrderValidator(), new TierDiscountPolicy(),
//                              repo, new NullNotifier(), clock);
// Assert.Equal(90m, sut.Process(new Order("Ada", 100m, "Gold")));
```

How each principle is now satisfied:
- SRP : `OrderValidator`, `TierDiscountPolicy`, `ConsoleOrderRepository`,
  `ConsoleNotifier` each change for one reason.
- OCP : a new tier edits only the policy's data; `OrderProcessor` is untouched.
- DIP : `OrderProcessor` depends on `IClock`/`IOrderRepository`/`INotifier`, never a
  concrete. The Strategy interface `IDiscountPolicy` is the OCP-to-pattern bridge.
- ISP : each interface carries one role; no implementer throws on an unused member.
- LSP : every concrete honors its interface's contract, so substitution is safe.

## Program 3 : the LSP fix in isolation

The classic Rectangle/Square trap, then the correct modeling. A `Square` that inherits
`Rectangle` and couples width to height violates LSP because code that resizes a
`Rectangle` independently breaks. The fix: do not inherit; share an abstraction with an
honest contract.

```csharp
// File: Program.cs
namespace SolidDemo.Lsp;

// Wrong (shown commented): Square : Rectangle breaks SetWidth/SetHeight independence.
//   public class Square : Rectangle {
//       public override int Width  { set => base.Width = base.Height = value; }
//       public override int Height { set => base.Width = base.Height = value; }
//   } // resizing width also changes height -> base-type callers get a surprise.

// Right: a common abstraction with a contract both shapes honor.
public interface IShape { int Area { get; } }

public sealed record Rectangle(int Width, int Height) : IShape
{
    public int Area => Width * Height;
}

public sealed record Square(int Side) : IShape
{
    public int Area => Side * Side;
}

public static class Program
{
    public static void Main()
    {
        IShape[] shapes = [new Rectangle(4, 3), new Square(5)];
        foreach (IShape s in shapes)
            Console.WriteLine($"{s.GetType().Name} area = {s.Area}");
        // Output:
        // Rectangle area = 12
        // Square area = 25
    }
}
```

Both shapes are substitutable for `IShape`: any code using `IShape.Area` works for
either, with no overridden setter quietly violating an inherited expectation. Full
treatment: `dotnet-pattern-principles-liskov-substitution`.

## Sources

- DotNetTutorials SOLID Principles: https://dotnettutorials.net/lesson/solid-design-principles/
- DotNetTutorials Dependency Inversion Principle: https://dotnettutorials.net/lesson/dependency-inversion-principle/
- Dependency injection in .NET: https://learn.microsoft.com/dotnet/core/extensions/dependency-injection
- Records (C#): https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/record
- Primary constructors: https://learn.microsoft.com/dotnet/csharp/whats-new/tutorials/primary-constructors

Verified 2026-06-20.
