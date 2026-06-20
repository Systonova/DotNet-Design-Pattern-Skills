# Open/Closed Principle: Complete Runnable Programs

Each program is self-contained. Save as `Program.cs` in a `net10.0` console project
(`<Nullable>enable</Nullable>`, `<LangVersion>13</LangVersion>`) and run with `dotnet run`.
Expected console output is shown as a trailing comment block.

---

## Example 1 — WRONG then RIGHT: the AreaCalculator shape switch

Shows the type-discriminator smell (closed to nothing) and the polymorphic refactor
(`IShape.Area()`). Adding `Triangle` in the RIGHT design edits no existing code.

```csharp
using System;
using System.Collections.Generic;

namespace OcpShapes;

// ---------- WRONG: closed to nothing; edited for every new shape ----------
file enum ShapeKind { Rectangle, Circle }

file sealed class ShapeData
{
    public ShapeKind Kind { get; init; }
    public double Width { get; init; }
    public double Height { get; init; }
    public double Radius { get; init; }
}

file sealed class LegacyAreaCalculator
{
    public double TotalArea(IEnumerable<ShapeData> shapes)
    {
        double total = 0;
        foreach (var s in shapes)
        {
            total += s.Kind switch                       // edit this for EVERY new shape
            {
                ShapeKind.Rectangle => s.Width * s.Height,
                ShapeKind.Circle    => Math.PI * s.Radius * s.Radius,
                _ => throw new ArgumentOutOfRangeException(nameof(shapes))
            };
        }
        return total;
    }
}

// ---------- RIGHT: closed for modification, open for extension ----------
public interface IShape
{
    double Area();
}

public sealed record Rectangle(double Width, double Height) : IShape
{
    public double Area() => Width * Height;
}

public sealed record Circle(double Radius) : IShape
{
    public double Area() => Math.PI * Radius * Radius;
}

// Adding Triangle does NOT touch AreaCalculator below.
public sealed record Triangle(double Base, double Height) : IShape
{
    public double Area() => 0.5 * Base * Height;
}

public sealed class AreaCalculator
{
    public double TotalArea(IEnumerable<IShape> shapes)
    {
        double total = 0;
        foreach (var shape in shapes)
            total += shape.Area();                       // polymorphism, no switch
        return total;
    }
}

public static class Program
{
    public static void Main()
    {
        // Legacy: handles only the two hard-coded kinds.
        var legacy = new LegacyAreaCalculator();
        var legacyShapes = new[]
        {
            new ShapeData { Kind = ShapeKind.Rectangle, Width = 2, Height = 3 },
            new ShapeData { Kind = ShapeKind.Circle, Radius = 1 },
        };
        Console.WriteLine($"Legacy total: {legacy.TotalArea(legacyShapes):0.000}");

        // OCP: Triangle plugs in with zero edits to AreaCalculator.
        var calc = new AreaCalculator();
        IShape[] shapes = [new Rectangle(2, 3), new Circle(1), new Triangle(4, 5)];
        Console.WriteLine($"OCP total:    {calc.TotalArea(shapes):0.000}");
    }
}

/* Expected output:
Legacy total: 9.142
OCP total:    19.142
*/
```

---

## Example 2 — WRONG then RIGHT: discount calculator (Strategy realizes OCP)

The `if (customerType == ...)` smell becomes injected `IDiscountPolicy` variants.
Adding `PlatinumDiscount` requires no edit to `Checkout`.

```csharp
using System;

namespace OcpDiscounts;

// ---------- WRONG ----------
file sealed class LegacyCheckout
{
    public decimal Total(string customerType, decimal subtotal) => customerType switch
    {
        "regular" => subtotal,
        "silver"  => subtotal * 0.95m,
        "gold"    => subtotal * 0.90m,           // adding "platinum" reopens this method
        _ => throw new ArgumentOutOfRangeException(nameof(customerType))
    };
}

// ---------- RIGHT ----------
public interface IDiscountPolicy
{
    decimal Apply(decimal subtotal);
}

public sealed class NoDiscount : IDiscountPolicy
{
    public decimal Apply(decimal subtotal) => subtotal;
}

public sealed class PercentageDiscount(decimal percent) : IDiscountPolicy
{
    public decimal Apply(decimal subtotal) => subtotal - subtotal * (percent / 100m);
}

// NEW variant added without editing Checkout or the existing policies.
public sealed class PlatinumDiscount : IDiscountPolicy
{
    public decimal Apply(decimal subtotal) => Math.Max(0m, subtotal - 50m) * 0.80m;
}

public sealed class Checkout(IDiscountPolicy policy)   // CLOSED for modification
{
    public decimal Total(decimal subtotal) => policy.Apply(subtotal);
}

public static class Program
{
    public static void Main()
    {
        var legacy = new LegacyCheckout();
        Console.WriteLine($"Legacy gold:     {legacy.Total("gold", 100m):0.00}");

        Console.WriteLine($"OCP regular:     {new Checkout(new NoDiscount()).Total(100m):0.00}");
        Console.WriteLine($"OCP gold (10%):  {new Checkout(new PercentageDiscount(10m)).Total(100m):0.00}");
        Console.WriteLine($"OCP platinum:    {new Checkout(new PlatinumDiscount()).Total(100m):0.00}");
    }
}

/* Expected output:
Legacy gold:     90.00
OCP regular:     100.00
OCP gold (10%):  90.00
OCP platinum:    40.00
*/
```

---

## Example 3 — OCP via DI keyed services (extend by registration)

Selecting a variant by a runtime key. Adding a region registers one entry; the
resolution code is closed.

```csharp
using System;
using Microsoft.Extensions.DependencyInjection;

namespace OcpKeyedDi;

public interface ITaxPolicy
{
    decimal Tax(decimal amount);
}

public sealed class UkVat : ITaxPolicy
{
    public decimal Tax(decimal amount) => amount * 0.20m;
}

public sealed class UsSalesTax : ITaxPolicy
{
    public decimal Tax(decimal amount) => amount * 0.07m;
}

// NEW region added by one registration line below; no resolver edits.
public sealed class NoTax : ITaxPolicy
{
    public decimal Tax(decimal amount) => 0m;
}

public static class Program
{
    public static void Main()
    {
        var services = new ServiceCollection();
        services.AddKeyedSingleton<ITaxPolicy, UkVat>("GB");
        services.AddKeyedSingleton<ITaxPolicy, UsSalesTax>("US");
        services.AddKeyedSingleton<ITaxPolicy, NoTax>("XX");   // extension = registration

        using var provider = services.BuildServiceProvider();

        foreach (var region in new[] { "GB", "US", "XX" })
        {
            var policy = provider.GetRequiredKeyedService<ITaxPolicy>(region);
            Console.WriteLine($"{region}: tax on 100.00 = {policy.Tax(100m):0.00}");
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

## Example 4 — OCP in the BCL: extend serialization with a JsonConverter

`JsonSerializer` is closed; a new type is supported by ADDING a converter, never by
editing the serializer.

```csharp
using System;
using System.Text.Json;
using System.Text.Json.Serialization;

namespace OcpJsonConverter;

public readonly record struct Temperature(double Celsius);

// Extension point: a new converter teaches JsonSerializer a new type.
public sealed class TemperatureConverter : JsonConverter<Temperature>
{
    public override Temperature Read(
        ref Utf8JsonReader reader, Type typeToConvert, JsonSerializerOptions options) =>
        new(reader.GetDouble());

    public override void Write(
        Utf8JsonWriter writer, Temperature value, JsonSerializerOptions options) =>
        writer.WriteStringValue($"{value.Celsius:0.0}C");
}

public static class Program
{
    public static void Main()
    {
        var options = new JsonSerializerOptions();
        options.Converters.Add(new TemperatureConverter());    // open for extension

        var json = JsonSerializer.Serialize(new Temperature(21.5), options);
        Console.WriteLine(json);

        var back = JsonSerializer.Deserialize<Temperature>("23.25", options);
        Console.WriteLine($"Parsed: {back.Celsius}");
    }
}

/* Expected output:
"21.5C"
Parsed: 23.25
*/
```

## Sources

- https://dotnettutorials.net/lesson/open-closed-principle/
- https://dotnettutorials.net/lesson/solid-design-principles/
- https://learn.microsoft.com/en-us/dotnet/standard/serialization/system-text-json/converters-how-to
- https://learn.microsoft.com/en-us/dotnet/api/system.text.json.serialization.jsonconverter-1
- https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection#keyed-services

Verified 2026-06-20.
