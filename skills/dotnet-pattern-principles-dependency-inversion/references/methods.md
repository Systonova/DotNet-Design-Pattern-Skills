# Dependency Inversion Principle : Methods and Structure

Formal structure, UML, consequences, and the .NET framework surface that embodies DIP. DIP is the "D" in SOLID (Robert C. Martin).

## Definition (the two clauses)

1. High-level modules should not depend on low-level modules. Both should depend on abstractions.
2. Abstractions should not depend on details. Details should depend on abstractions.

The word "inversion" refers to the dependency arrow. In a naive layered design the high-level policy depends *downward* on the low-level mechanism. DIP inverts that: a stable abstraction sits between them, the policy depends on the abstraction, and the detail *also* depends (upward) on the abstraction by implementing it.

## Participant roles

| Role | Responsibility | Example |
| --- | --- | --- |
| Abstraction | The contract, expressed in the high-level module's vocabulary. Owned by the consumer. | `IMessageSender`, `IReportRepository` |
| High-level module (policy) | Business rules. Depends only on the abstraction. | `NotificationService` |
| Low-level module (detail) | A volatile mechanism (SMTP, SQL, file, HTTP, clock). Implements the abstraction. | `EmailSender`, `SqlReportRepository` |
| Injector / composition root | Selects the concrete and supplies it to the policy. The only place that knows both sides. | `Program.cs`, IoC container |

"Volatile" means a detail that changes for reasons unrelated to the policy: infrastructure, third-party libraries, I/O, non-determinism (clock, GUID, random). Stable, pure values (a `record`, a math helper) are NOT volatile and need no inversion.

## Text UML : before and after inversion

```
BEFORE (violates DIP) : policy depends directly on detail.

   +---------------------+        new()        +-------------+
   | NotificationService | ------------------> | EmailSender |
   |   (high-level)      |   depends on detail |  (low-level)|
   +---------------------+                     +-------------+

AFTER (satisfies DIP) : both depend on the abstraction.

   +---------------------+                     +------------------+
   | NotificationService | - - - depends on - >|  IMessageSender  |
   |   (high-level)      |                     |  (abstraction)   |
   +---------------------+                     +------------------+
                                                      ^
                                                      | implements (realizes)
                                                      |
                                              +----------------+
                                              |  EmailSender   |
                                              |  (low-level)   |
                                              +----------------+

The arrow from EmailSender points UP to the abstraction: the detail now
depends on the abstraction. That upward arrow is the "inversion".
```

In assembly terms: the abstraction lives in (or near) the high-level/domain assembly. The infrastructure assembly references the domain assembly to implement the interface. The domain never references infrastructure.

## DIP vs Dependency Injection vs Inversion of Control

| Term | Kind | What it is |
| --- | --- | --- |
| Dependency Inversion Principle (DIP) | Principle | A rule about which way dependencies point: toward abstractions. |
| Inversion of Control (IoC) | Broader principle | A general style where a framework/container, not your code, controls flow and object creation. |
| Dependency Injection (DI) | Technique | One concrete way to apply DIP/IoC: supply collaborators from outside (constructor/property/method). |
| IoC container | Tool | A library (`Microsoft.Extensions.DependencyInjection`) that automates DI by wiring the object graph from a registration map. |

DIP can be satisfied with zero frameworks: one constructor parameter is enough. DI is the most common technique for applying it. An IoC container automates DI at scale. Do not equate them. The container mechanics, lifetimes (Singleton/Scoped/Transient), and registration live in `dotnet-pattern-architectural-dependency-injection`.

### Three injection styles (all apply DIP)

| Style | Shape | Use when |
| --- | --- | --- |
| Constructor injection | `NotificationService(IMessageSender sender)` | Default. The dependency is required for the object to exist. |
| Property injection | `public ILogger Logger { get; set; }` | The dependency is optional and has a sensible no-op default. |
| Method injection | `void Notify(IMessageSender sender, ...)` | The dependency varies per call and is not object state. |

Prefer constructor injection: it makes the dependency required, immutable, and visible in the signature.

## Consequences

| Benefits | Liabilities |
| --- | --- |
| Policy is decoupled from mechanism; swap implementations without editing the policy. | More moving parts: an interface plus a wiring point per dependency. |
| Testable: the interface is a seam for fakes/mocks; tests run with no I/O. | Indirection can obscure which concrete actually runs (read the composition root). |
| Stable dependency direction: volatile detail depends on stable abstraction. | Over-applied (interface per class) it becomes speculative generality (YAGNI). |
| Enables OCP: new behavior is a new implementation, not an edit. | A leaky abstraction (clause 2 violation) couples callers back to the detail. |
| Parallel work: teams code against the interface before the detail exists. | Requires discipline about *who owns* the interface (the consumer, not the implementer). |

## Relationship to other principles and patterns

- **OCP** : DIP is how Open/Closed is usually achieved. Depending on an abstraction lets you add a new implementation (extension) without modifying the policy (closed).
- **ISP** : the abstractions DIP depends on should be small, role-shaped interfaces (ISP), not fat ones, so each policy depends on only what it uses.
- **LSP** : every implementation injected behind the abstraction must substitute cleanly, or DIP's promise (swap freely) breaks at runtime.
- **Dependency Injection** : the standard technique for supplying the abstraction; see `dotnet-pattern-architectural-dependency-injection`.
- **Abstract Factory / Factory Method** : create the concrete detail behind an abstraction without the policy calling `new`; see `dotnet-pattern-creational-factory-method`.
- **Bridge** : structurally separates an abstraction from its implementation so both vary independently, a static cousin of DIP.
- **Strategy** : injecting one of several `IMessageSender` implementations to vary behavior at runtime is Strategy applied via DIP.

## .NET / BCL API surface that embodies DIP

```csharp
// Microsoft.Extensions.DependencyInjection: the IoC container that applies DIP.
public interface IServiceCollection : IList<ServiceDescriptor> { }

public static class ServiceCollectionServiceExtensions
{
    public static IServiceCollection AddScoped<TService, TImplementation>(
        this IServiceCollection services)
        where TService : class
        where TImplementation : class, TService;
    // also AddSingleton / AddTransient
}

public interface IServiceProvider
{
    object? GetService(Type serviceType); // resolves the registered concrete
}

// The abstractions your policy depends on, supplied by the container:
public interface ILogger<out TCategoryName> : ILogger { }       // logging detail inverted
public interface IOptions<out TOptions> where TOptions : class  // config detail inverted
{ TOptions Value { get; } }
public interface IHttpClientFactory { HttpClient CreateClient(string name); }

// TimeProvider: the abstraction that inverts the clock detail (DateTime.Now).
public abstract class TimeProvider
{
    public static TimeProvider System { get; }
    public abstract DateTimeOffset GetUtcNow();
}
```

- `AddScoped<IRepo, SqlRepo>()` registers the abstraction-to-detail mapping; constructors receive `IRepo`.
- `ILogger<T>`, `IOptions<T>`, `IHttpClientFactory` are the abstractions BCL-aware policy code depends on instead of `Console`, raw files, or `new HttpClient()`.
- `TimeProvider` (since .NET 8) is the supported abstraction for the clock, replacing direct `DateTime.Now`; inject it to make time-dependent policy testable.

## Sources

- DotNetTutorials Dependency Inversion Principle: https://dotnettutorials.net/lesson/dependency-inversion-principle/
- DotNetTutorials SOLID Principles: https://dotnettutorials.net/lesson/solid-design-principles/
- Dependency injection in .NET: https://learn.microsoft.com/dotnet/core/extensions/dependency-injection
- Dependency injection guidelines: https://learn.microsoft.com/dotnet/core/extensions/dependency-injection-guidelines
- `TimeProvider` class: https://learn.microsoft.com/dotnet/api/system.timeprovider
- `IHttpClientFactory`: https://learn.microsoft.com/dotnet/core/extensions/httpclient-factory

Verified 2026-06-20.
