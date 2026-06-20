# Strategy: Complete Runnable Programs

Each program is self-contained. Save as `Program.cs` in a `net10.0` console project
(`<Nullable>enable</Nullable>`, `<LangVersion>13</LangVersion>`) and run with `dotnet run`.
Expected console output is shown as a trailing comment block.

---

## Example 1 — Classic GoF interface form (payment discount strategies)

Demonstrates Strategy + ConcreteStrategy + Context, and swapping the strategy at runtime.

```csharp
using System;

namespace StrategyClassic;

public interface IDiscountStrategy
{
    decimal Apply(decimal subtotal);
}

public sealed class NoDiscount : IDiscountStrategy
{
    public decimal Apply(decimal subtotal) => subtotal;
}

public sealed class PercentageDiscount(decimal percent) : IDiscountStrategy
{
    public decimal Apply(decimal subtotal) => subtotal - subtotal * (percent / 100m);
}

public sealed class FlatDiscount(decimal amount) : IDiscountStrategy
{
    public decimal Apply(decimal subtotal) => Math.Max(0m, subtotal - amount);
}

// Context: holds a strategy and delegates; no algorithm branching here.
public sealed class Checkout(IDiscountStrategy strategy)
{
    private IDiscountStrategy _strategy = strategy;

    public void UseStrategy(IDiscountStrategy strategy) => _strategy = strategy;

    public decimal Total(decimal subtotal) => _strategy.Apply(subtotal);
}

public static class Program
{
    public static void Main()
    {
        var checkout = new Checkout(new NoDiscount());
        Console.WriteLine($"No discount:   {checkout.Total(100m):0.00}");

        checkout.UseStrategy(new PercentageDiscount(10m));
        Console.WriteLine($"10% off:       {checkout.Total(100m):0.00}");

        checkout.UseStrategy(new FlatDiscount(15m));
        Console.WriteLine($"Flat 15 off:   {checkout.Total(100m):0.00}");
    }
}

/* Expected output:
No discount:   100.00
10% off:       90.00
Flat 15 off:   85.00
*/
```

---

## Example 2 — Replacing a switch with a strategy map, plus the delegate form

Shows the anti-pattern (switch-on-algorithm), then the idiomatic `Func<>` strategy
selected from a dictionary. Stateless single-method variants => delegates, no classes.

```csharp
using System;
using System.Collections.Generic;

namespace StrategyDelegate;

public static class Program
{
    // Idiomatic .NET Strategy: the algorithm IS a delegate.
    private static readonly IReadOnlyDictionary<string, Func<decimal, decimal>> Shipping =
        new Dictionary<string, Func<decimal, decimal>>(StringComparer.OrdinalIgnoreCase)
        {
            ["standard"]  = w => 5m + w * 1.0m,
            ["express"]   = w => 12m + w * 2.5m,
            ["overnight"] = w => 25m + w * 4.0m,   // adding a variant edits no Context code
        };

    private static decimal Quote(string method, decimal weightKg) =>
        Shipping.TryGetValue(method, out var calc)
            ? calc(weightKg)
            : throw new ArgumentOutOfRangeException(nameof(method), method, "Unknown method");

    public static void Main()
    {
        foreach (var method in new[] { "standard", "express", "overnight" })
            Console.WriteLine($"{method,-10} (3kg): {Quote(method, 3m):0.00}");
    }
}

/* Expected output:
standard   (3kg): 8.00
express    (3kg): 19.50
overnight  (3kg): 37.00
*/
```

---

## Example 3 — Runtime selection via DI keyed services

Requires `Microsoft.Extensions.DependencyInjection` (built into the .NET SDK shared
framework via `Microsoft.Extensions.DependencyInjection` package; add it with
`dotnet add package Microsoft.Extensions.DependencyInjection`).

```csharp
using System;
using Microsoft.Extensions.DependencyInjection;

namespace StrategyKeyedDi;

public interface ITaxStrategy
{
    decimal Tax(decimal amount);
}

public sealed class UkVat : ITaxStrategy
{
    public decimal Tax(decimal amount) => amount * 0.20m;
}

public sealed class UsSalesTax : ITaxStrategy
{
    public decimal Tax(decimal amount) => amount * 0.07m;
}

public sealed class NoTax : ITaxStrategy
{
    public decimal Tax(decimal amount) => 0m;
}

public static class Program
{
    public static void Main()
    {
        var services = new ServiceCollection();
        services.AddKeyedSingleton<ITaxStrategy, UkVat>("GB");
        services.AddKeyedSingleton<ITaxStrategy, UsSalesTax>("US");
        services.AddKeyedSingleton<ITaxStrategy, NoTax>("XX");

        using var provider = services.BuildServiceProvider();

        foreach (var region in new[] { "GB", "US", "XX" })
        {
            var strategy = provider.GetRequiredKeyedService<ITaxStrategy>(region);
            Console.WriteLine($"{region}: tax on 100.00 = {strategy.Tax(100m):0.00}");
        }
    }
}

/* Expected output:
GB: tax on 100.00 = 20.00
US: tax on 100.00 = 7.00
XX: tax on 100.00 = 0.00
*/
```

---

## Example 4 — BCL Strategy: `IComparer<T>` and `Comparison<T>` for sorting

Sorting delegates the ordering algorithm to a pluggable strategy. Interface form
(`IComparer<T>`) and delegate form (`Comparison<T>`) are the two faces of the pattern.

```csharp
using System;
using System.Collections.Generic;

namespace StrategyBclComparer;

public sealed record Person(string Name, int Age);

// Interface-form strategy.
public sealed class ByAgeThenName : IComparer<Person>
{
    public int Compare(Person? x, Person? y)
    {
        ArgumentNullException.ThrowIfNull(x);
        ArgumentNullException.ThrowIfNull(y);
        int byAge = x.Age.CompareTo(y.Age);
        return byAge != 0 ? byAge : string.CompareOrdinal(x.Name, y.Name);
    }
}

public static class Program
{
    public static void Main()
    {
        var people = new List<Person>
        {
            new("Carol", 30), new("Alice", 25), new("Bob", 30), new("Dave", 25),
        };

        people.Sort(new ByAgeThenName());                 // interface strategy
        Console.WriteLine("By age, then name:");
        foreach (var p in people) Console.WriteLine($"  {p.Name} ({p.Age})");

        Comparison<Person> byNameDesc = (a, b) => string.CompareOrdinal(b.Name, a.Name);
        people.Sort(byNameDesc);                          // delegate strategy
        Console.WriteLine("By name, descending:");
        foreach (var p in people) Console.WriteLine($"  {p.Name} ({p.Age})");
    }
}

/* Expected output:
By age, then name:
  Alice (25)
  Dave (25)
  Bob (30)
  Carol (30)
By name, descending:
  Dave (25)
  Carol (30)
  Bob (30)
  Alice (25)
*/
```

---

## Bonus — dictionary-of-strategies via `IEnumerable<IStrategy>` (no keyed services)

Inject all strategies; each exposes its own `Key`; the Context builds the map. Useful
when keyed services are unavailable or strategies are discovered by convention.

```csharp
using System;
using System.Collections.Generic;
using System.Linq;

namespace StrategyEnumerable;

public interface IExportStrategy
{
    string Format { get; }                 // the key the strategy registers under
    string Export(IReadOnlyList<string> rows);
}

public sealed class CsvExport : IExportStrategy
{
    public string Format => "csv";
    public string Export(IReadOnlyList<string> rows) => string.Join(",", rows);
}

public sealed class JsonExport : IExportStrategy
{
    public string Format => "json";
    public string Export(IReadOnlyList<string> rows) =>
        "[" + string.Join(",", rows.Select(r => $"\"{r}\"")) + "]";
}

public sealed class Exporter
{
    private readonly IReadOnlyDictionary<string, IExportStrategy> _byFormat;

    public Exporter(IEnumerable<IExportStrategy> strategies) =>
        _byFormat = strategies.ToDictionary(s => s.Format, StringComparer.OrdinalIgnoreCase);

    public string Export(string format, IReadOnlyList<string> rows) =>
        _byFormat.TryGetValue(format, out var s)
            ? s.Export(rows)
            : throw new ArgumentOutOfRangeException(nameof(format), format, "Unknown format");
}

public static class Program
{
    public static void Main()
    {
        var exporter = new Exporter([new CsvExport(), new JsonExport()]);
        string[] rows = ["alpha", "beta", "gamma"];

        Console.WriteLine(exporter.Export("csv", rows));
        Console.WriteLine(exporter.Export("json", rows));
    }
}

/* Expected output:
alpha,beta,gamma
["alpha","beta","gamma"]
*/
```

## Sources

- https://dotnettutorials.net/lesson/strategy-design-pattern-csharp/
- https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.icomparer-1
- https://learn.microsoft.com/en-us/dotnet/api/system.comparison-1
- https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1.sort
- https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection#keyed-services

Verified 2026-06-20.
