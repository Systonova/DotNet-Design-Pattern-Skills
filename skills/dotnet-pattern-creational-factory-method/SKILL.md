---
name: dotnet-pattern-creational-factory-method
description: >
  Use when you need to create objects but the exact concrete type should be
  decided by a subclass, a configuration value, or a service container instead of
  a hard-coded `new` at the call site — for example "I want to pick which
  implementation to instantiate based on input" or "I keep newing up concrete
  types and it is hard to test or extend".
  Prevents confusing Simple/Static Factory with the GoF Factory Method, and
  prevents reaching for the heavier Abstract Factory when you only vary one
  product.
  Covers the Simple/Static Factory pattern, the GoF Factory Method pattern, the
  "why not call `new` directly" motivation, Simple Factory vs Factory Method,
  the Factory Method vs Abstract Factory boundary, and the idiomatic .NET
  factories: `Func<T>` delegates, typed factories resolved from DI /
  `IServiceProvider`, and keyed services. Targets C# 13 / .NET 10.
  Keywords: factory method, simple factory, static factory, creator,
  concrete creator, product, how do I choose which class to instantiate at
  runtime, stop calling new everywhere, instantiate by type name or enum,
  Func factory delegate, IServiceProvider factory, ActivatorUtilities,
  keyed services, IHttpClientFactory, ILoggerFactory, object creation pattern.
license: MIT
compatibility: "Designed for Claude Code. C# 13 / .NET 10 examples."
metadata:
  author: Systonova
  version: "1.0"
---

# Factory Method Design Pattern

Define an interface for creating an object, but let subclasses (or a delegate, or
the DI container) decide which concrete class to instantiate. Factory Method lets
a class defer instantiation to subclasses.

## Quick Reference

| GoF role | Responsibility | C# construct |
| --- | --- | --- |
| Product | The abstraction returned to callers | `interface` or `abstract class` |
| ConcreteProduct | A specific implementation | `sealed class : Product` |
| Creator | Declares the factory method, may contain core logic that uses Product | `abstract class` with `protected abstract Product Create();` |
| ConcreteCreator | Overrides the factory method to return a ConcreteProduct | `sealed class : Creator` |

Use when / avoid when:

| Use Factory Method when | Avoid when |
| --- | --- |
| The concrete type is not known until runtime / picked by subclass | The type never varies — just `new` it |
| You want subclasses to extend which product gets made | You need whole *families* of products → Abstract Factory |
| Construction logic is non-trivial or repeated | A one-liner constructor is enough |
| You want to centralize and test object creation | DI already injects the dependency for you |

## Decision Tree

Should I use Factory Method here?

```
Does the call site need to choose between concrete types?
  no  -> just call `new`. Stop.
  yes -> Is the choice driven by a subclass overriding creation?
           yes -> classic GoF Factory Method (abstract Creator).
           no  -> Is the choice driven by input (enum/string/config)?
                    yes -> Simple/Static Factory (one method, a switch).
                    no  -> Is creation a dependency you can inject?
                             yes -> register in DI; inject Func<T> / IServiceProvider /
                                    keyed services. Prefer this in .NET.
```

Factory Method vs Abstract Factory:

```
How many related products do you create together?
  one product, varying its concrete type      -> Factory Method
  a FAMILY of products that must match         -> Abstract Factory
                                                  (see dotnet-pattern-creational-abstract-factory)
```

Simple Factory vs Factory Method:

```
Who decides the concrete type?
  a single method with a switch over input   -> Simple/Static Factory (NOT a GoF pattern)
  a subclass overriding a virtual/abstract   -> Factory Method (GoF)
```

## Structure

- Product -> `INotification` (interface). The type callers depend on.
- ConcreteProduct -> `EmailNotification`, `SmsNotification` (sealed classes).
- Creator -> `NotificationService` (abstract) declaring `protected abstract INotification CreateNotification();` and a public `Notify(...)` template that uses it.
- ConcreteCreator -> `EmailNotificationService`, `SmsNotificationService` overriding the factory method.

## Patterns

### 1. Why not call `new` directly (the motivation)

Direct `new` couples the caller to a concrete type. It cannot be swapped, mocked,
or chosen at runtime, and the choice logic gets copy-pasted across call sites.

```csharp
// Tightly coupled: caller hard-wires the concrete type.
INotification n = new EmailNotification();   // can't switch to SMS without editing here
```

A factory moves that decision behind a seam so callers depend only on `Product`.

### 2. Simple / Static Factory (not a GoF pattern, but the starting point)

One static method picks the concrete type from an input. Centralizes the `switch`
but the factory itself is closed for extension (adding a product edits the switch).

```csharp
public interface INotification
{
    string Send(string to, string message);
}

public sealed class EmailNotification : INotification
{
    public string Send(string to, string message) => $"Email to {to}: {message}";
}

public sealed class SmsNotification : INotification
{
    public string Send(string to, string message) => $"SMS to {to}: {message}";
}

public enum Channel { Email, Sms }

// Simple/Static Factory: one method, a switch, returns the abstraction.
public static class NotificationFactory
{
    public static INotification Create(Channel channel) => channel switch
    {
        Channel.Email => new EmailNotification(),
        Channel.Sms   => new SmsNotification(),
        _ => throw new ArgumentOutOfRangeException(nameof(channel), channel, "Unknown channel")
    };
}

// Usage:
INotification n = NotificationFactory.Create(Channel.Sms);
Console.WriteLine(n.Send("+100", "Hi"));   // SMS to +100: Hi
```

### 3. Factory Method (the GoF pattern)

The Creator declares an abstract factory method and contains the workflow that
*uses* the product. Each ConcreteCreator decides the concrete product. New
channels are added by subclassing — the base class stays closed for modification,
open for extension.

```csharp
// Creator: owns the workflow, defers creation to subclasses.
public abstract class NotificationService
{
    protected abstract INotification CreateNotification();   // the Factory Method

    public string Notify(string to, string message)
    {
        INotification notification = CreateNotification();   // subclass decides the type
        return notification.Send(to, message);
    }
}

// ConcreteCreators: each overrides the factory method.
public sealed class EmailNotificationService : NotificationService
{
    protected override INotification CreateNotification() => new EmailNotification();
}

public sealed class SmsNotificationService : NotificationService
{
    protected override INotification CreateNotification() => new SmsNotification();
}

// Usage: caller picks the Creator; the Creator picks the Product.
NotificationService service = new EmailNotificationService();
Console.WriteLine(service.Notify("a@b.com", "Hello"));   // Email to a@b.com: Hello
```

### 4. Simple Factory vs Factory Method (the difference)

| Aspect | Simple/Static Factory | Factory Method (GoF) |
| --- | --- | --- |
| Selection driver | input argument (enum/string) | subclass that overrides |
| Extensibility | edit the switch (closed) | add a subclass (open) |
| Polymorphism | none — a helper method | yes — virtual dispatch |
| GoF pattern? | No | Yes |

ALWAYS use Simple Factory when the set of products is small and stable. Promote to
Factory Method when subclasses need to own which product is created or when the
Creator carries reusable workflow around the product.

### 5. Idiomatic .NET: `Func<T>` factory delegate

In .NET, a subclass-per-creator is often overkill. A `Func<TProduct>` (or
`Func<TArg, TProduct>`) is a one-line factory. Prefer this over a one-method
abstract Creator when there is no extra workflow to inherit.

```csharp
// Inject the creation step as a delegate instead of subclassing.
public sealed class OrderProcessor(Func<INotification> notificationFactory)
{
    public string Process(string customer)
    {
        INotification notification = notificationFactory();   // fresh instance per call
        return notification.Send(customer, "Order confirmed");
    }
}

// Wiring:
var processor = new OrderProcessor(() => new EmailNotification());
Console.WriteLine(processor.Process("a@b.com"));   // Email to a@b.com: Order confirmed
```

### 6. Idiomatic .NET: typed factory resolved from DI / `IServiceProvider`

Register implementations, then resolve by an abstraction. The container is the
factory. Use `ActivatorUtilities.CreateInstance<T>` when a type needs both
DI services *and* runtime arguments.

```csharp
using Microsoft.Extensions.DependencyInjection;

var services = new ServiceCollection();
services.AddTransient<EmailNotification>();
services.AddTransient<SmsNotification>();

// A typed factory that selects from the provider.
services.AddSingleton<Func<Channel, INotification>>(sp => channel => channel switch
{
    Channel.Email => sp.GetRequiredService<EmailNotification>(),
    Channel.Sms   => sp.GetRequiredService<SmsNotification>(),
    _ => throw new ArgumentOutOfRangeException(nameof(channel))
});

ServiceProvider provider = services.BuildServiceProvider();
var factory = provider.GetRequiredService<Func<Channel, INotification>>();
Console.WriteLine(factory(Channel.Email).Send("a@b", "Hi"));   // Email to a@b: Hi
```

### 7. Idiomatic .NET: keyed services (.NET 8+)

Register multiple implementations of the same interface under string/enum keys and
resolve the one you want. This replaces a hand-written switch factory.

```csharp
using Microsoft.Extensions.DependencyInjection;

var services = new ServiceCollection();
services.AddKeyedTransient<INotification, EmailNotification>(Channel.Email);
services.AddKeyedTransient<INotification, SmsNotification>(Channel.Sms);

ServiceProvider provider = services.BuildServiceProvider();
INotification chosen = provider.GetRequiredKeyedService<INotification>(Channel.Sms);
Console.WriteLine(chosen.Send("+1", "Hi"));   // SMS to +1: Hi
```

ALWAYS prefer DI / keyed services in an ASP.NET Core or Generic Host app: lifetimes,
disposal, and testability come for free. Reserve the classic abstract Creator for
when a *subclass* genuinely must own both the workflow and the product choice.

## .NET in the wild

- `IHttpClientFactory.CreateClient(name)` — a named Factory Method that hands back a
  pooled, correctly-configured `HttpClient`. Replaces `new HttpClient()`.
- `ILoggerFactory.CreateLogger(categoryName)` / `CreateLogger<T>()` — factory for
  `ILogger` instances keyed by category.
- `DbProviderFactory` (e.g. `SqlClientFactory`) — `CreateConnection()`,
  `CreateCommand()`, `CreateParameter()` are Factory Methods over ADO.NET types.
- `Activator.CreateInstance<T>()` / `Activator.CreateInstance(Type)` — reflection-based
  generic factory used when the type is only known at runtime.
- `IServiceProvider.GetService(Type)` and `ActivatorUtilities.CreateInstance<T>` —
  the DI container acting as a configurable object factory.

## Anti-patterns (summary)

- NEVER call `new ConcreteType()` at a call site that must vary the type — you lose
  the seam. Inject a factory or the abstraction.
- NEVER call it "Factory Method" when it is a `static` switch on an enum — that is a
  Simple/Static Factory, not the GoF pattern.
- NEVER use Factory Method for a *family* of matching products — that is Abstract
  Factory (see dotnet-pattern-creational-abstract-factory).
- NEVER subclass a Creator just to return one object — use a `Func<T>` delegate.
- NEVER `new HttpClient()` per call — use `IHttpClientFactory` to avoid socket
  exhaustion.
- NEVER let a Simple Factory grow an ever-expanding `switch` — move to keyed DI
  services so adding a product is a registration, not an edit.
- NEVER hide hard dependencies inside a static factory that `new`s services — it
  defeats testability; resolve from `IServiceProvider` instead.

See `references/anti-patterns.md` for symptom, wrong code, why it fails, and the fix.

## Cross-references

- dotnet-pattern-creational-abstract-factory — when you create families of related products.
- dotnet-pattern-architectural-dependency-injection — the container that supersedes hand-written factories in .NET.
- dotnet-pattern-core-overview — how the creational patterns relate.

## Sources

- https://dotnettutorials.net/lesson/factory-design-pattern-csharp/
- https://dotnettutorials.net/lesson/factory-method-design-pattern-csharp/
- https://learn.microsoft.com/dotnet/core/extensions/httpclient-factory
- https://learn.microsoft.com/dotnet/api/system.net.http.ihttpclientfactory
- https://learn.microsoft.com/dotnet/api/microsoft.extensions.logging.iloggerfactory
- https://learn.microsoft.com/dotnet/api/system.data.common.dbproviderfactory
- https://learn.microsoft.com/dotnet/api/system.activator.createinstance
- https://learn.microsoft.com/dotnet/api/microsoft.extensions.dependencyinjection.activatorutilities
- https://learn.microsoft.com/dotnet/core/extensions/dependency-injection-keyed-services

Verified 2026-06-20.
