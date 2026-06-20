# Bridge: Participants, Structure, and API Surface

## Intent

Decouple an abstraction from its implementation so that the two can vary
independently. The Abstraction defines the high-level "what"; the Implementor
defines the low-level "how". They are connected by composition (the bridge), so
each hierarchy is extended on its own axis.

## Participants and responsibilities

| Participant | Responsibility |
| --- | --- |
| Abstraction | Defines the high-level control interface used by the Client; holds a reference to an Implementor and forwards primitive work to it. |
| RefinedAbstraction | Extends/varies the Abstraction (the "what" axis), e.g. `Circle`, `Square`. Adds behavior without knowing any concrete Implementor. |
| Implementor | Declares the interface for the implementation classes (the "how" axis). This interface is a small set of primitive operations, usually different in granularity from the Abstraction's interface. |
| ConcreteImplementor | Implements the Implementor interface with one concrete backend (`RasterRenderer`, `VectorRenderer`). |
| Client | Composes a RefinedAbstraction with a chosen ConcreteImplementor and uses only the Abstraction's high-level operations. |

## Text UML / ASCII class diagram

```
   Client
     │ uses
     ▼
 +-----------------------+          holds (bridge)        +--------------------+
 |   Shape (Abstraction) |  ───────────────────────────▶  | IRenderer          |
 |  Renderer : IRenderer |       composition, not          | (Implementor)      |
 |  Draw() : string      |       inheritance               | RenderCircle(r)    |
 +-----------+-----------+                                 | RenderSquare(s)    |
             ▲                                             +---------+----------+
   +---------+---------+                                             ▲
   |                   |                          +------------------+------------------+
+--------+        +--------+                       |                                     |
| Circle |        | Square |   (RefinedAbstraction) +-----------------+      +-----------------+
| Draw() |        | Draw() |                        | VectorRenderer  |      | RasterRenderer  |
+--------+        +--------+                        | RenderCircle()  |      | RenderCircle()  |
                                                    | RenderSquare()  |      | RenderSquare()  |
                                                    +-----------------+      +-----------------+
                                                          (ConcreteImplementors)
```

The vertical inheritance arrows are the two SEPARATE hierarchies; the horizontal
composition arrow from `Shape` to `IRenderer` is the bridge that keeps them apart.

## Collaborations

- The Abstraction forwards Client requests to its Implementor object.
- The Abstraction may add higher-level behavior around the Implementor's
  primitives (a RefinedAbstraction can compose several primitive calls).
- The dependency points ONE way: Abstraction -> Implementor. The Implementor never
  references the Abstraction.

## The class-explosion / Cartesian-product consequence

| Without Bridge | With Bridge |
| --- | --- |
| One subclass per (abstraction, implementation) pair. | Abstraction and implementation are separate hierarchies. |
| `N` abstractions x `M` implementations = `N * M` classes. | `N + M` classes. |
| Adding one implementation adds `N` new classes. | Adding one implementation adds `1` class, usable by all `N`. |
| Adding one abstraction adds `M` new classes. | Adding one abstraction adds `1` class, usable by all `M`. |

This collapse from a product to a sum is the central reason Bridge exists.

## Consequences (benefits and liabilities)

| Benefit | Liability |
| --- | --- |
| Abstraction and implementation vary independently (extend either axis alone). | One more level of indirection than a single fused hierarchy. |
| Removes compile-time binding between abstraction and implementation; the implementor can be selected/swapped at runtime. | Requires designing the seam up front; harder to introduce after the fact. |
| Replaces an `N*M` class explosion with `N+M`. | Over-applied when there is genuinely only one implementation. |
| One Implementor instance can be shared by many Abstraction objects. | The two interfaces must be kept aligned as both evolve. |
| Improves testability: inject a fake Implementor. | Easy to confuse with Adapter/Strategy and misuse. |

## Bridge vs Adapter

| Aspect | Adapter | Bridge |
| --- | --- | --- |
| When applied | Retrofitted AFTER the fact to make an existing, incompatible interface usable. | Designed in UP FRONT so two hierarchies can vary independently. |
| Intent | Make unrelated/incompatible classes work together. | Let abstraction and implementation evolve separately. |
| Interfaces | Adapter conforms a class to a target interface it did not originally implement. | Both interfaces are designed together; Implementor is intentionally lower-level. |
| Variation | Usually a fixed wrapper. | Both sides are open hierarchies. |

## Bridge vs Strategy

| Aspect | Strategy | Bridge |
| --- | --- | --- |
| Category | Behavioral. | Structural. |
| Scope | Swaps ONE interchangeable algorithm inside a context object. | Splits a whole Abstraction hierarchy from a whole Implementor hierarchy. |
| Hierarchies | Usually one context, many strategies. | Two open hierarchies on independent axes. |
| Overlap | A Strategy object. | A Bridge frequently USES strategy-shaped objects (or delegates) as its Implementor. |

## Relationship to other patterns

- Abstract Factory can create and configure matched (Abstraction, Implementor)
  pairs so a particular Bridge is assembled consistently.
- Adapter is applied after designs exist; Bridge is applied before. They are
  structurally similar (both delegate) but opposite in timing and intent.
- Strategy is the behavioral cousin: a single-operation Implementor is effectively
  a Strategy that the Abstraction composes.
- The historical "handle/body" or pimpl idiom (C++) is Bridge: a thin handle
  (Abstraction) forwarding to a hidden body (Implementor).

## BCL / framework API surface

`Microsoft.Extensions.Logging` — `ILogger` (Abstraction) over `ILoggerProvider`
(Implementor factory) and the provider's logger (ConcreteImplementor):

```csharp
namespace Microsoft.Extensions.Logging;

public interface ILogger
{
    void Log<TState>(LogLevel logLevel, EventId eventId, TState state,
                     Exception? exception, Func<TState, Exception?, string> formatter);
    bool IsEnabled(LogLevel logLevel);
    IDisposable? BeginScope<TState>(TState state) where TState : notnull;
}

public interface ILoggerProvider : IDisposable   // ConcreteImplementor side
{
    ILogger CreateLogger(string categoryName);
}
```

ADO.NET — `DbConnection` (Abstraction) over provider ConcreteImplementors:

```csharp
namespace System.Data.Common;

public abstract class DbConnection : IDisposable, IAsyncDisposable
{
    public abstract string ConnectionString { get; set; }
    public abstract void Open();
    public abstract Task OpenAsync(CancellationToken cancellationToken);
    protected abstract DbCommand CreateDbCommand();   // primitive performed by the backend
}
// SqlConnection, NpgsqlConnection, SqliteConnection are ConcreteImplementors.
```

Dependency injection surface used to bind the Implementor (the "how" axis):

```csharp
// Register the chosen ConcreteImplementor against the Implementor interface.
IServiceCollection AddSingleton<TService, TImplementation>()
    where TService : class
    where TImplementation : class, TService;

// The Abstraction receives the Implementor by constructor injection.
T GetRequiredService<T>(this IServiceProvider provider) where T : notnull;
```

## Sources

- https://dotnettutorials.net/lesson/bridge-design-pattern/
- https://learn.microsoft.com/dotnet/api/microsoft.extensions.logging.ilogger
- https://learn.microsoft.com/dotnet/api/microsoft.extensions.logging.iloggerprovider
- https://learn.microsoft.com/dotnet/api/system.data.common.dbconnection
- https://learn.microsoft.com/dotnet/core/extensions/dependency-injection

Verified 2026-06-20.
