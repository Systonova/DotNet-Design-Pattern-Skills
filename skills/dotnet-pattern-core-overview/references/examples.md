# Core Overview : Worked selection examples

Three short scenarios that go from a described problem to a chosen pattern, showing the
reasoning and a minimal C# 13 / .NET 10 snippet. Each points to the dedicated skill for
the full implementation. These are selection illustrations, not complete reference
programs — see the linked skill for the runnable, exhaustive version.

## Scenario 1 : "I need to support several export formats and add more later"

Forces: multiple interchangeable algorithms (CSV, JSON, XML); the caller chooses; new
formats arrive over time. The thing that varies is the ALGORITHM, chosen by the client.
That is Strategy. In .NET the idiomatic small form is a delegate, not a class hierarchy.

```csharp
// Idiomatic .NET Strategy: the "strategy" is just a Func<>.
using System.Text.Json;

var exporters = new Dictionary<string, Func<object, string>>
{
    ["json"] = data => JsonSerializer.Serialize(data),
    ["csv"]  = data => string.Join(",", data.GetType()
                          .GetProperties().Select(p => p.GetValue(data))),
};

string Export(string format, object data) => exporters[format](data);

Console.WriteLine(Export("json", new { Id = 1, Name = "Ada" }));
// Output: {"Id":1,"Name":"Ada"}
```

Reasoning: only an algorithm varies and there is no per-strategy state, so a
`Func<>` table beats a class-per-strategy hierarchy. Promote to interfaces only when a
strategy grows dependencies or configuration. Full treatment, including the classic
`IExportStrategy` form and when to switch to it: `dotnet-pattern-behavioral-strategy`.

## Scenario 2 : "I must add caching and logging around a data service without editing it"

Forces: add responsibilities to ONE existing object, at runtime, stackably, keeping the
same interface so callers do not change. Same interface + added behavior = Decorator.
(If you instead needed to control access — lazy creation, security — that would be Proxy;
if you needed to change the interface, Adapter. See the relationships in `methods.md`.)

```csharp
public interface IProductService { string Get(int id); }

public sealed class ProductService : IProductService
{
    public string Get(int id) => $"Product#{id}";
}

// Decorator: same interface, adds logging, wraps the inner service.
public sealed class LoggingProductService(IProductService inner) : IProductService
{
    public string Get(int id)
    {
        Console.WriteLine($"[log] Get({id})");
        return inner.Get(id);
    }
}

IProductService svc = new LoggingProductService(new ProductService());
Console.WriteLine(svc.Get(42));
// Output:
// [log] Get(42)
// Product#42
```

Reasoning: wrapping preserves OCP — `ProductService` is untouched, behavior is added by
composition. Stack a caching decorator the same way. In real apps these are composed at
DI registration time. Full treatment, including the `Stream` chain analogy and stacking
order: `dotnet-pattern-structural-decorator`; for wiring, `dotnet-pattern-architectural-dependency-injection`.

## Scenario 3 : "I need exactly one configuration object shared across the app"

Forces: exactly one instance, shared, thread-safe, available everywhere. The textbook
answer is Singleton — but in modern .NET the IDIOMATIC answer is a DI singleton, which
gives you the single-instance guarantee without a global static or hidden coupling.

```csharp
// WRONG instinct: hand-rolled global static Singleton.
public sealed class AppConfig
{
    public static readonly AppConfig Instance = new();
    public string Environment { get; init; } = "Production";
    private AppConfig() { }
}

// IDIOMATIC .NET: register one instance with the container; inject it.
using Microsoft.Extensions.DependencyInjection;

var services = new ServiceCollection();
services.AddSingleton(new AppConfig2 { Environment = "Production" });
var provider = services.BuildServiceProvider();

var cfg = provider.GetRequiredService<AppConfig2>();
Console.WriteLine(cfg.Environment);   // Output: Production

public sealed class AppConfig2
{
    public required string Environment { get; init; }
}
```

Reasoning: both guarantee one instance, but the DI singleton stays testable (you can
register a different instance in tests) and explicit (dependencies are visible in
constructors), satisfying DIP. Reach for a hand-rolled Singleton only when no container
exists. Full treatment, including thread-safe `Lazy<T>` and double-check variants and the
"why sealed" rule: `dotnet-pattern-creational-singleton`; container detail:
`dotnet-pattern-architectural-dependency-injection`.

## Sources

- DotNetTutorials Design Patterns course: https://dotnettutorials.net/course/dot-net-design-patterns/
- Dependency injection in .NET: https://learn.microsoft.com/dotnet/core/extensions/dependency-injection
- `System.Text.Json` serialization: https://learn.microsoft.com/dotnet/standard/serialization/system-text-json/overview
- `Stream` class (Decorator in the BCL): https://learn.microsoft.com/dotnet/api/system.io.stream

Verified 2026-06-20.
