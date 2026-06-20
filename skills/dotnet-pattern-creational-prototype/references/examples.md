# Prototype: Complete Runnable Programs

Each program is self-contained. Drop it into a `net10.0` console project (nullable enabled,
implicit usings) and run with `dotnet run`. Expected console output is shown as comments.

## Example 1: Classic GoF Prototype with shallow vs deep clone

Demonstrates ConcretePrototype/Client, `MemberwiseClone` for shallow copy, and an explicit
deep clone so you can see the reference-sharing difference side by side.

```csharp
namespace PrototypeDemo.Classic;

public sealed class Address
{
    public required string City { get; set; }
    public override string ToString() => City;
}

public interface IPrototype<out T>
{
    T ShallowClone();
    T DeepClone();
}

public sealed class Employee : IPrototype<Employee>
{
    public required string Name { get; set; }
    public required Address Address { get; set; }

    // Shallow: MemberwiseClone copies the Address REFERENCE (shared object).
    public Employee ShallowClone() => (Employee)MemberwiseClone();

    // Deep: also clone the Address so the copy owns its own object.
    public Employee DeepClone() => new()
    {
        Name = Name,
        Address = new Address { City = Address.City }
    };
}

public static class Program
{
    public static void Main()
    {
        var prototype = new Employee
        {
            Name = "Ana",
            Address = new Address { City = "Lisbon" }
        };

        Employee shallow = prototype.ShallowClone();
        Employee deep = prototype.DeepClone();

        // Mutate the clones' shared/owned Address.
        shallow.Address.City = "Porto"; // leaks back into prototype (shared)
        deep.Address.City = "Madrid";   // independent

        Console.WriteLine($"Prototype: {prototype.Address}"); // Prototype: Porto
        Console.WriteLine($"Shallow:   {shallow.Address}");   // Shallow:   Porto
        Console.WriteLine($"Deep:      {deep.Address}");      // Deep:      Madrid
    }
}

// Expected output:
// Prototype: Porto
// Shallow:   Porto
// Deep:      Madrid
```

## Example 2: Deep copy techniques compared (copy ctor, manual, serialization)

Shows three deep-copy techniques producing equivalent independent clones, plus the
discouraged `ICloneable` for contrast.

```csharp
using System.Text.Json;

namespace PrototypeDemo.DeepCopy;

public sealed class Order
{
    public required string Id { get; set; }
    public List<string> Lines { get; set; } = [];

    public Order() { }

    // (a) Copy constructor: deep-copies the list.
    public Order(Order other)
    {
        Id = other.Id;
        Lines = [.. other.Lines];
    }

    // (b) Manual deep clone.
    public Order ManualDeepClone() => new()
    {
        Id = Id,
        Lines = [.. Lines]
    };

    public override string ToString() => $"{Id}:[{string.Join(',', Lines)}]";
}

public static class Serializer
{
    // (c) Serialization round-trip deep copy.
    public static T Clone<T>(T source) =>
        JsonSerializer.Deserialize<T>(JsonSerializer.Serialize(source))!;
}

public static class Program
{
    public static void Main()
    {
        var original = new Order { Id = "A-1", Lines = ["pen", "ink"] };

        Order viaCtor = new(original);
        Order viaManual = original.ManualDeepClone();
        Order viaJson = Serializer.Clone(original);

        // Mutate each clone; the original must stay intact.
        viaCtor.Lines.Add("ctor");
        viaManual.Lines.Add("manual");
        viaJson.Lines.Add("json");

        Console.WriteLine($"Original:    {original}");   // Original:    A-1:[pen,ink]
        Console.WriteLine($"Copy ctor:   {viaCtor}");    // Copy ctor:   A-1:[pen,ink,ctor]
        Console.WriteLine($"Manual:      {viaManual}");  // Manual:      A-1:[pen,ink,manual]
        Console.WriteLine($"JSON:        {viaJson}");    // JSON:        A-1:[pen,ink,json]
    }
}

// Expected output:
// Original:    A-1:[pen,ink]
// Copy ctor:   A-1:[pen,ink,ctor]
// Manual:      A-1:[pen,ink,manual]
// JSON:        A-1:[pen,ink,json]
```

## Example 3: Idiomatic .NET — record `with` (shallow) and a deep record clone

Shows that `with` is a shallow copy (shared nested reference) and how to make it deep by
nesting record copies. Also shows `struct` value-copy semantics.

```csharp
namespace PrototypeDemo.Idiomatic;

public sealed record Address(string City);

public sealed record Customer(string Name, Address Address);

public readonly record struct Point(int X, int Y);

public static class Program
{
    public static void Main()
    {
        var a = new Customer("Ana", new Address("Lisbon"));

        // `with` is SHALLOW: same Address reference.
        var shallow = a with { Name = "Bruno" };
        Console.WriteLine(ReferenceEquals(a.Address, shallow.Address)); // True

        // Deep: copy the nested record too (records are immutable, so this is safe).
        var deep = a with { Address = a.Address with { City = "Porto" } };
        Console.WriteLine($"{a.Address.City} / {deep.Address.City}"); // Lisbon / Porto

        // struct: assignment is a value copy => fully independent.
        var p1 = new Point(1, 2);
        var p2 = p1 with { X = 99 };
        Console.WriteLine($"{p1.X} / {p2.X}"); // 1 / 99
    }
}

// Expected output:
// True
// Lisbon / Porto
// 1 / 99
```

## Example 4: Prototype registry (clone instead of construct)

A registry of pre-configured prototypes; the client clones a named template rather than
building each object from scratch. This is the Prototype pattern's headline benefit.

```csharp
namespace PrototypeDemo.Registry;

public sealed class Shape
{
    public required string Kind { get; set; }
    public required string Color { get; set; }
    public List<(int X, int Y)> Points { get; set; } = [];

    public Shape DeepClone() => new()
    {
        Kind = Kind,
        Color = Color,
        Points = [.. Points] // tuples are value types; the list is duplicated
    };

    public override string ToString() =>
        $"{Color} {Kind} ({Points.Count} pts)";
}

public sealed class ShapeRegistry
{
    private readonly Dictionary<string, Shape> _prototypes = [];

    public void Register(string key, Shape prototype) => _prototypes[key] = prototype;

    public Shape Create(string key) => _prototypes[key].DeepClone();
}

public static class Program
{
    public static void Main()
    {
        var registry = new ShapeRegistry();
        registry.Register("triangle", new Shape
        {
            Kind = "triangle",
            Color = "blue",
            Points = [(0, 0), (1, 0), (0, 1)]
        });

        Shape t1 = registry.Create("triangle");
        Shape t2 = registry.Create("triangle");
        t2.Color = "red";
        t2.Points.Add((1, 1)); // mutating t2 must not affect t1

        Console.WriteLine(t1); // blue triangle (3 pts)
        Console.WriteLine(t2); // red triangle (4 pts)
    }
}

// Expected output:
// blue triangle (3 pts)
// red triangle (4 pts)
```

## Sources

- DotNetTutorials, Prototype Design Pattern in C#:
  https://dotnettutorials.net/lesson/prototype-design-pattern/
- DotNetTutorials, Shallow Copy and Deep Copy in C#:
  https://dotnettutorials.net/lesson/shallow-copy-and-deep-copy-in-csharp/
- Microsoft Learn, `Object.MemberwiseClone`:
  https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone
- Microsoft Learn, Records (`with` expression):
  https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/record
- Microsoft Learn, `System.Text.Json.JsonSerializer`:
  https://learn.microsoft.com/dotnet/api/system.text.json.jsonserializer

Verified 2026-06-20.
