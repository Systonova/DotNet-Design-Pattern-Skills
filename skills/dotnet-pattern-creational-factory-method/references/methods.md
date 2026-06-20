# Factory Method: Participants, Structure, and API Surface

## Participants and responsibilities

| Role | Responsibility |
| --- | --- |
| Product | Declares the interface of objects the factory method creates. Callers depend only on this. |
| ConcreteProduct | Implements the Product interface. One per variant. |
| Creator | Declares the factory method returning a Product. May define a default implementation and usually contains higher-level operations that call the factory method (the "template" workflow). |
| ConcreteCreator | Overrides the factory method to return an instance of a specific ConcreteProduct. |

In the Simple/Static Factory variant there is no Creator hierarchy: a single
factory type/method maps an input value to a ConcreteProduct. It is a coding idiom,
not a GoF pattern, because there is no polymorphic deferral to subclasses.

## Text UML / ASCII class diagram

```
            +---------------------+              +-------------------+
            |   Creator (abstract)|              | Product           |
            +---------------------+  creates >>> | <<interface>>     |
            | + Operation()       |------------->| + Send()          |
            | # FactoryMethod() : Product (abstract)                 |
            +----------+----------+              +---------+---------+
                       ^                                   ^
                       |                                   |
        +--------------+--------------+        +-----------+-----------+
        |                             |        |                       |
+-------+----------+      +-----------+----+   |                       |
| EmailCreator     |      | SmsCreator     |   |                       |
| # FactoryMethod()|      | # FactoryMethod|   |                       |
|   : EmailProduct |      |   : SmsProduct |   |                       |
+--------+---------+      +-------+--------+   |                       |
         | creates                | creates   |                       |
         v                        v           |                       |
+--------+---------+      +-------+--------+   |                       |
| EmailNotification|------+ SmsNotification|---+                       |
+------------------+      +----------------+                           |
```

`Creator.Operation()` (e.g. `Notify`) is written against `Product` and never names a
ConcreteProduct. The factory method `FactoryMethod()` is the only place a concrete
type appears, and ConcreteCreators are the only place it is decided.

## Consequences (benefits / liabilities)

| Benefits | Liabilities |
| --- | --- |
| Removes concrete types from caller code (program to Product). | Can require a new ConcreteCreator subclass per product, multiplying classes. |
| Open/Closed: add a product + creator without editing existing code. | The classic form forces inheritance even when composition would do. |
| Connects parallel class hierarchies (Creator <-> Product). | Simple/Static variant's `switch` must be edited for each new product (closed for extension). |
| Centralizes and unit-tests construction logic. | Overkill when a constructor or `Func<T>` suffices. |
| `Func<T>` / DI variants give lifetimes, disposal, and mockability for free. | DI factory indirection can obscure where objects come from. |

## Relationship to other patterns

- Abstract Factory is usually built from a set of Factory Methods; it creates whole
  *families* of products, where Factory Method creates one product type. See
  dotnet-pattern-creational-abstract-factory.
- Factory Method is frequently the variation point inside Template Method: the base
  algorithm calls a factory method as one of its steps.
- Prototype is an alternative to Factory Method when you create by cloning a
  configured instance rather than by instantiating a class.
- In .NET, Dependency Injection (dotnet-pattern-architectural-dependency-injection)
  generalizes hand-written factories: the container resolves and constructs.

## BCL / framework API surface

`IHttpClientFactory` — a named Factory Method for `HttpClient`:

```csharp
namespace System.Net.Http;

public interface IHttpClientFactory
{
    HttpClient CreateClient(string name);
}
// extension: CreateClient() with name = Options.DefaultName
```

`ILoggerFactory` — Factory Method for `ILogger`:

```csharp
namespace Microsoft.Extensions.Logging;

public interface ILoggerFactory : IDisposable
{
    ILogger CreateLogger(string categoryName);
    void AddProvider(ILoggerProvider provider);
}
// extension: ILogger<T> via LoggerFactoryExtensions.CreateLogger<T>(this ILoggerFactory)
```

`DbProviderFactory` — abstract Creator for ADO.NET objects:

```csharp
namespace System.Data.Common;

public abstract class DbProviderFactory
{
    public virtual DbConnection?  CreateConnection();
    public virtual DbCommand?     CreateCommand();
    public virtual DbParameter?   CreateParameter();
    public virtual DbDataAdapter? CreateDataAdapter();
}
// e.g. Microsoft.Data.SqlClient.SqlClientFactory.Instance is a ConcreteCreator.
```

`Activator` — reflection-based generic factory:

```csharp
namespace System;

public static class Activator
{
    public static T? CreateInstance<T>();
    public static object? CreateInstance(Type type, params object?[]? args);
}
```

`IServiceProvider` and `ActivatorUtilities` — the DI container as configurable factory:

```csharp
namespace System;
public interface IServiceProvider
{
    object? GetService(Type serviceType);
}

namespace Microsoft.Extensions.DependencyInjection;
public static class ActivatorUtilities
{
    // Creates T, injecting from provider and filling remaining ctor params from `parameters`.
    public static T CreateInstance<T>(IServiceProvider provider, params object[] parameters);
    public static object CreateInstance(IServiceProvider provider, Type instanceType, params object[] parameters);
}
```

Keyed services (.NET 8+) — registration-driven factory selection:

```csharp
namespace Microsoft.Extensions.DependencyInjection;

// Registration:
//   services.AddKeyedTransient<INotification, EmailNotification>("email");
// Resolution:
//   T  IKeyedServiceProvider.GetRequiredKeyedService<T>(object? serviceKey);
//   T? IKeyedServiceProvider.GetKeyedService<T>(object? serviceKey);
```

`Func<T>` factory delegate — the idiomatic lightweight Creator. Registering a service
makes the container able to inject `Func<T>` in some DI extensions; otherwise register
the delegate explicitly: `services.AddSingleton<Func<T>>(sp => () => sp.GetRequiredService<T>())`.

## Sources

- https://dotnettutorials.net/lesson/factory-design-pattern-csharp/
- https://dotnettutorials.net/lesson/factory-method-design-pattern-csharp/
- https://learn.microsoft.com/dotnet/api/system.net.http.ihttpclientfactory
- https://learn.microsoft.com/dotnet/api/microsoft.extensions.logging.iloggerfactory
- https://learn.microsoft.com/dotnet/api/system.data.common.dbproviderfactory
- https://learn.microsoft.com/dotnet/api/system.activator.createinstance
- https://learn.microsoft.com/dotnet/api/system.iserviceprovider
- https://learn.microsoft.com/dotnet/api/microsoft.extensions.dependencyinjection.activatorutilities
- https://learn.microsoft.com/dotnet/core/extensions/dependency-injection-keyed-services

Verified 2026-06-20.
