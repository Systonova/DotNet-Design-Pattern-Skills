# Four Pillars of OOP: Complete Runnable Programs

Each program is self-contained. Save as `Program.cs` in a `net10.0` console project
(`<Nullable>enable</Nullable>`, `<LangVersion>13</LangVersion>`) and run with `dotnet run`.
Expected console output is shown as a trailing comment block.

---

## Example 1 — Encapsulation: invariants and a read-only collection view

Shows private state, validation in methods, `init`/`required` immutability, and exposing
`IReadOnlyList<T>` so callers cannot mutate the backing list.

```csharp
using System;
using System.Collections.Generic;

namespace EncapsulationDemo;

public sealed class Money
{
    public required decimal Amount { get; init; }
    public required string Currency { get; init; }
    public override string ToString() => $"{Amount:0.00} {Currency}";
}

public sealed class BankAccount
{
    private decimal _balance;
    private readonly List<string> _ledger = [];   // never exposed directly

    public BankAccount(decimal opening)
    {
        if (opening < 0) throw new ArgumentOutOfRangeException(nameof(opening));
        _balance = opening;
        _ledger.Add($"open {opening:0.00}");
    }

    public decimal Balance => _balance;                       // get-only
    public IReadOnlyList<string> Ledger => _ledger;           // read-only VIEW

    public void Deposit(decimal amount)
    {
        if (amount <= 0) throw new ArgumentOutOfRangeException(nameof(amount));
        _balance += amount;
        _ledger.Add($"deposit {amount:0.00}");
    }

    public bool TryWithdraw(decimal amount)
    {
        if (amount <= 0 || amount > _balance) return false;   // invariant: no overdraft
        _balance -= amount;
        _ledger.Add($"withdraw {amount:0.00}");
        return true;
    }
}

public static class Program
{
    public static void Main()
    {
        var acct = new BankAccount(100m);
        acct.Deposit(50m);
        Console.WriteLine($"Withdraw 30 ok? {acct.TryWithdraw(30m)}");
        Console.WriteLine($"Withdraw 999 ok? {acct.TryWithdraw(999m)}");
        Console.WriteLine($"Balance: {acct.Balance:0.00}");

        var price = new Money { Amount = 9.99m, Currency = "USD" };
        Console.WriteLine($"Price: {price}");

        // acct.Ledger is IReadOnlyList<string> -> no Add/Remove available at compile time.
        Console.WriteLine("Ledger:");
        foreach (var line in acct.Ledger) Console.WriteLine($"  {line}");
    }
}

/* Expected output:
Withdraw 30 ok? True
Withdraw 999 ok? False
Balance: 120.00
Price: 9.99 USD
Ledger:
  open 100.00
  deposit 50.00
  withdraw 30.00
*/
```

---

## Example 2 — Abstraction + inheritance + polymorphism together

An abstract base (`Shape`) supplies shared behavior (`Describe`) and an abstract `Area`
each subtype overrides. A `List<Shape>` is iterated polymorphically; `Manager`-style
`base` reuse is shown via `Square` extending `Rectangle`.

```csharp
using System;
using System.Collections.Generic;

namespace ShapesDemo;

public abstract class Shape
{
    public abstract double Area();                            // every shape MUST define
    public string Describe() => $"{GetType().Name}: area={Area():0.00}"; // shared default
}

public class Rectangle(double width, double height) : Shape
{
    protected double Width { get; } = width;
    protected double Height { get; } = height;
    public override double Area() => Width * Height;
}

public sealed class Square(double side) : Rectangle(side, side)
{
    // Reuses Rectangle.Area() via inheritance; nothing more to override. (sealed: leaf)
}

public sealed class Circle(double radius) : Shape
{
    public override double Area() => Math.PI * radius * radius;
}

public static class Program
{
    public static void Main()
    {
        List<Shape> shapes =
        [
            new Rectangle(3, 4),
            new Square(5),
            new Circle(2),
        ];

        double total = 0;
        foreach (Shape s in shapes)          // static type Shape -> dynamic dispatch
        {
            Console.WriteLine(s.Describe());
            total += s.Area();
        }
        Console.WriteLine($"Total area: {total:0.00}");
    }
}

/* Expected output:
Rectangle: area=12.00
Square: area=25.00
Circle: area=12.57
Total area: 49.57
*/
```

---

## Example 3 — Overriding vs overloading, and generics as parametric polymorphism

Contrasts runtime overriding (`virtual`/`override`), compile-time overloading (same name,
different parameters), and a generic method that works over any `IComparable<T>`.

```csharp
using System;

namespace PolymorphismDemo;

public class Animal
{
    public virtual string Speak() => "...";                  // overridable
}

public sealed class Dog : Animal
{
    public override string Speak() => "Woof";                // runtime override
}

public sealed class Cat : Animal
{
    public override string Speak() => "Meow";
}

public sealed class Formatter
{
    public string Format(int n) => $"int:{n}";               // overload set
    public string Format(double d) => $"double:{d:0.0}";     // chosen at COMPILE time
    public string Format(string s) => $"str:{s}";
}

public static class Program
{
    // Parametric polymorphism: one definition, any comparable type.
    private static T Max<T>(T a, T b) where T : IComparable<T>
        => a.CompareTo(b) >= 0 ? a : b;

    public static void Main()
    {
        Animal[] zoo = [new Dog(), new Cat(), new Animal()];
        foreach (var a in zoo) Console.WriteLine(a.Speak()); // overriding (runtime)

        var f = new Formatter();
        Console.WriteLine(f.Format(42));                     // overloading (compile time)
        Console.WriteLine(f.Format(3.14));
        Console.WriteLine(f.Format("hi"));

        Console.WriteLine($"Max int:    {Max(7, 3)}");       // generics over int
        Console.WriteLine($"Max string: {Max("apple", "pear")}"); // and over string
    }
}

/* Expected output:
Woof
Meow
...
int:42
double:3.1
str:hi
Max int:    7
Max string: pear
*/
```

---

## Example 4 — Abstraction via interfaces (depend on intent, not mechanism)

A single `INotificationChannel` contract drives multiple concrete channels chosen at
runtime; the `Notifier` knows only the abstraction. This is the foundation the Strategy
pattern and Dependency Injection build on.

```csharp
using System;
using System.Collections.Generic;

namespace AbstractionDemo;

public interface INotificationChannel                        // pure contract
{
    void Send(string to, string message);
}

public sealed class EmailChannel : INotificationChannel
{
    public void Send(string to, string message) =>
        Console.WriteLine($"[email] {to}: {message}");
}

public sealed class SmsChannel : INotificationChannel
{
    public void Send(string to, string message) =>
        Console.WriteLine($"[sms]   {to}: {message}");
}

public sealed class Notifier(IEnumerable<INotificationChannel> channels)
{
    public void Broadcast(string to, string message)
    {
        foreach (var c in channels) c.Send(to, message);     // depends on abstraction only
    }
}

public static class Program
{
    public static void Main()
    {
        var notifier = new Notifier([new EmailChannel(), new SmsChannel()]);
        notifier.Broadcast("ada@example.com", "Build passed");
    }
}

/* Expected output:
[email] ada@example.com: Build passed
[sms]   ada@example.com: Build passed
*/
```

## Sources

- DotNetTutorials Object-Oriented Programming (OOPs) in C#: https://dotnettutorials.net/lesson/object-oriented-programming-csharp/
- DotNetTutorials Method Overriding in C#: https://dotnettutorials.net/lesson/function-overriding-csharp/
- DotNetTutorials Generics in C#: https://dotnettutorials.net/lesson/generics-csharp/
- Object-oriented programming (C#): https://learn.microsoft.com/dotnet/csharp/fundamentals/object-oriented/
- Polymorphism (C#): https://learn.microsoft.com/dotnet/csharp/fundamentals/object-oriented/polymorphism
- Generics (C#): https://learn.microsoft.com/dotnet/csharp/fundamentals/types/generics

Verified 2026-06-20.
