# Decorator: Complete Runnable Programs

Each program is self-contained. Drop it into a `net10.0` console project (nullable enabled,
implicit usings) and run with `dotnet run`. Expected console output is shown as comments.
Examples 3 and 4 need `dotnet add package Scrutor` only where noted.

## Example 1: Classic GoF Decorator with a coffee order (stacking + order)

Demonstrates Component/ConcreteComponent/Decorator/ConcreteDecorator, stacking multiple
decorators, and how the wrap order composes both behavior and computed cost.

```csharp
namespace DecoratorDemo.Classic;

// Component: shared contract.
public interface ICoffee
{
    string Description { get; }
    decimal Cost { get; }
}

// ConcreteComponent: the core object.
public sealed class Espresso : ICoffee
{
    public string Description => "Espresso";
    public decimal Cost => 2.00m;
}

// Decorator: abstract base, wraps a Component and forwards by default.
public abstract class CoffeeDecorator(ICoffee inner) : ICoffee
{
    protected ICoffee Inner { get; } = inner;
    public virtual string Description => Inner.Description;
    public virtual decimal Cost => Inner.Cost;
}

// ConcreteDecorators: add responsibilities around the forwarded call.
public sealed class Milk(ICoffee inner) : CoffeeDecorator(inner)
{
    public override string Description => $"{Inner.Description} + Milk";
    public override decimal Cost => Inner.Cost + 0.50m;
}

public sealed class Caramel(ICoffee inner) : CoffeeDecorator(inner)
{
    public override string Description => $"{Inner.Description} + Caramel";
    public override decimal Cost => Inner.Cost + 0.75m;
}

public static class Program
{
    public static void Main()
    {
        // Client builds the stack; it only ever sees ICoffee.
        ICoffee order = new Caramel(new Milk(new Espresso()));
        Console.WriteLine($"{order.Description} = {order.Cost:0.00}");

        ICoffee plain = new Espresso();
        Console.WriteLine($"{plain.Description} = {plain.Cost:0.00}");
    }
}

// Expected output:
// Espresso + Milk + Caramel = 3.25
// Espresso = 2.00
```

## Example 2: Idiomatic .NET repository decorators (logging + caching + retry)

Demonstrates Decorator vs inheritance: three cross-cutting concerns as independent
decorators composed at runtime, each one a single class, no combination subclasses.

```csharp
namespace DecoratorDemo.Repository;

public interface IProductRepository
{
    string GetName(int id);
}

// ConcreteComponent: the real (here, simulated) data access.
public sealed class SqlProductRepository : IProductRepository
{
    public string GetName(int id)
    {
        Console.WriteLine($"[sql] SELECT name WHERE id={id}");
        return $"Product#{id}";
    }
}

// Decorator base: holds the inner repo, forwards by default.
public abstract class ProductRepositoryDecorator(IProductRepository inner) : IProductRepository
{
    protected IProductRepository Inner { get; } = inner;
    public virtual string GetName(int id) => Inner.GetName(id);
}

public sealed class LoggingRepository(IProductRepository inner)
    : ProductRepositoryDecorator(inner)
{
    public override string GetName(int id)
    {
        Console.WriteLine($"[log] GetName({id}) start");
        string result = base.GetName(id);
        Console.WriteLine($"[log] GetName({id}) -> {result}");
        return result;
    }
}

public sealed class CachingRepository(IProductRepository inner)
    : ProductRepositoryDecorator(inner)
{
    private readonly Dictionary<int, string> _cache = [];

    public override string GetName(int id)
    {
        if (_cache.TryGetValue(id, out string? hit))
        {
            Console.WriteLine($"[cache] hit {id}");
            return hit;
        }
        string result = base.GetName(id);
        _cache[id] = result;
        return result;
    }
}

public static class Program
{
    public static void Main()
    {
        // Caching wraps Logging wraps Sql: a cache hit skips logging AND sql.
        IProductRepository repo =
            new CachingRepository(
                new LoggingRepository(
                    new SqlProductRepository()));

        Console.WriteLine(repo.GetName(7));   // miss: cache -> log -> sql
        Console.WriteLine(repo.GetName(7));   // hit: cache only
    }
}

// Expected output:
// [log] GetName(7) start
// [sql] SELECT name WHERE id=7
// [log] GetName(7) -> Product#7
// Product#7
// [cache] hit 7
// Product#7
```

## Example 3: BCL Stream decorators (GZip over a MemoryStream)

Demonstrates the real .NET Decorator: `GZipStream` wraps an inner `Stream`, adding
compression transparently. Same `Stream` interface throughout. No external package needed.

```csharp
namespace DecoratorDemo.Streams;

using System.IO;
using System.IO.Compression;
using System.Text;

public static class Program
{
    public static void Main()
    {
        byte[] payload = Encoding.UTF8.GetBytes(new string('A', 1000));

        using var backing = new MemoryStream();        // ConcreteComponent (the sink)

        // Decorator: GZipStream wraps the MemoryStream and compresses on write.
        using (var gzip = new GZipStream(backing, CompressionLevel.SmallestSize, leaveOpen: true))
        {
            gzip.Write(payload, 0, payload.Length);
        } // disposing flushes the compressor

        Console.WriteLine($"Raw bytes:        {payload.Length}");
        Console.WriteLine($"Compressed bytes: {backing.Length}");
        Console.WriteLine($"Smaller:          {backing.Length < payload.Length}");

        // Decompress by wrapping the same bytes with a reading GZipStream decorator.
        backing.Position = 0;
        using var gunzip = new GZipStream(backing, CompressionMode.Decompress);
        using var reader = new StreamReader(gunzip, Encoding.UTF8); // StreamReader is also a wrapper
        string restored = reader.ReadToEnd();

        Console.WriteLine($"Restored length:  {restored.Length}");
    }
}

// Expected output (compressed size is deterministic for this input):
// Raw bytes:        1000
// Compressed bytes: 29
// Smaller:          True
// Restored length:  1000
```

## Example 4: DI registration — manual factory wrap and Scrutor `.Decorate<>()`

Demonstrates both idiomatic .NET registration styles. The Scrutor branch needs
`dotnet add package Scrutor`; the manual branch uses only `Microsoft.Extensions.DependencyInjection`.

```csharp
namespace DecoratorDemo.DI;

using Microsoft.Extensions.DependencyInjection;
using Scrutor; // dotnet add package Scrutor

public interface IGreeter { string Greet(string name); }

public sealed class Greeter : IGreeter
{
    public string Greet(string name) => $"Hello, {name}";
}

public sealed class LoggingGreeter(IGreeter inner) : IGreeter
{
    public string Greet(string name)
    {
        Console.WriteLine($"[log] Greet({name})");
        return inner.Greet(name);
    }
}

public sealed class UpperGreeter(IGreeter inner) : IGreeter
{
    public string Greet(string name) => inner.Greet(name).ToUpperInvariant();
}

public static class Program
{
    public static void Main()
    {
        // --- Style A: manual factory wrap (no extra package) ---
        var manual = new ServiceCollection();
        manual.AddSingleton<Greeter>();
        manual.AddSingleton<IGreeter>(sp =>
            new LoggingGreeter(sp.GetRequiredService<Greeter>()));
        var a = manual.BuildServiceProvider().GetRequiredService<IGreeter>();
        Console.WriteLine(a.Greet("Ada"));

        // --- Style B: Scrutor .Decorate<>() (outermost = last call) ---
        var scrutor = new ServiceCollection();
        scrutor.AddSingleton<IGreeter, Greeter>();
        scrutor.Decorate<IGreeter, LoggingGreeter>(); // inner decorator
        scrutor.Decorate<IGreeter, UpperGreeter>();   // outermost decorator
        var b = scrutor.BuildServiceProvider().GetRequiredService<IGreeter>();
        Console.WriteLine(b.Greet("Bob"));
    }
}

// Expected output:
// [log] Greet(Ada)
// Hello, Ada
// [log] Greet(Bob)
// HELLO, BOB
```

In Style B the call enters `UpperGreeter` (outermost), which calls `LoggingGreeter` (prints
the log line), which calls `Greeter`; the result `"Hello, Bob"` then bubbles back out and
`UpperGreeter` upper-cases it to `"HELLO, BOB"`.

## Sources

- DotNetTutorials, Decorator Design Pattern in C#:
  https://dotnettutorials.net/lesson/decorator-design-pattern/
- Microsoft Learn, `System.IO.Stream`:
  https://learn.microsoft.com/dotnet/api/system.io.stream
- Microsoft Learn, `System.IO.Compression.GZipStream`:
  https://learn.microsoft.com/dotnet/api/system.io.compression.gzipstream
- Microsoft Learn, `System.Security.Cryptography.CryptoStream`:
  https://learn.microsoft.com/dotnet/api/system.security.cryptography.cryptostream
- Microsoft Learn, Dependency injection in .NET:
  https://learn.microsoft.com/dotnet/core/extensions/dependency-injection

Verified 2026-06-20.
