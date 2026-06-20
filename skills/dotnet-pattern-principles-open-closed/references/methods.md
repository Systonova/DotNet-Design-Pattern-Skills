# Open/Closed Principle: Structure, Mechanisms, and Framework Surface

## Definition and lineage

> "Software entities (classes, modules, functions) should be open for extension but closed for modification."

- **Bertrand Meyer** (1988) coined OCP around inheritance: a class is *closed* once compiled and used, yet *open* to extension via subclassing.
- **Robert C. Martin** (the SOLID "O") reframed it around abstraction and polymorphism: depend on stable abstractions; add new behavior by adding new implementations, not by editing the modules that consume the abstraction.

The operational test: when a new *kind* of behavior is required, can you satisfy it by ADDING a new class/registration, leaving every existing, tested file unchanged? If yes, that module is closed against that axis of change.

## The roles in an OCP-compliant design

| Role               | Responsibility                                                                 | Notes for C#/.NET                                                                 |
| ------------------ | ----------------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| Abstraction (seam) | Names the operation that varies; the stable contract consumers depend on.     | `interface` or `abstract class`; sometimes a `delegate`/`Func<>` or generic constraint. CLOSED part. |
| Concrete variant   | Implements the abstraction for one specific kind.                             | A `sealed` class/record per variant. New behavior is a NEW variant here. OPEN part.            |
| Consumer / policy  | Uses the abstraction polymorphically; contains no type-discriminator switch. | Depends only on the abstraction; unchanged when variants are added.              |
| Composition root   | Selects/wires which variant(s) are active.                                   | DI container, `Dictionary<TKey, T>`, or a passed `IEnumerable<T>`. Isolates the only place that knows concretes. |

The defining trait: the consumer never contains `switch (x.Kind)` or `if (x is ConcreteA)`. Selection of concrete behavior happens at the composition root, not inside the closed code.

## Text UML / ASCII diagram

```
        depends on (abstraction)              implements
  +-----------------+        +------------------+        +---------------------+
  |    Consumer     |------->|   IAbstraction   |<-------|  ConcreteVariantA   |
  | (CLOSED)        |        +------------------+        +---------------------+
  | + DoWork():     |        | + Operation(): R |        | + Operation(): R    |
  |   calls         |        +------------------+        +---------------------+
  |   abstraction   |                 ^                           ^
  |   .Operation()  |                 |                           | implements
  +-----------------+                 |                  +--------+----------+
          ^                           +----------------->|  ConcreteVariantB |   <- ADD HERE (OPEN)
          | wires variants                                +-------------------+
   +------+--------+                                       | + Operation(): R  |
   | Composition   |  registers ConcreteVariantA/B/...     +-------------------+
   |   Root        |  via DI / map; Consumer never edited.
   +---------------+

Adding ConcreteVariantC: create one class + one registration.
The Consumer compiles and runs unchanged -> closed for modification, open for extension.
```

## C# mechanisms that realize OCP

| Mechanism                         | How it achieves OCP                                                            | When to prefer it                                                  |
| --------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------- |
| Interface + polymorphism          | Consumer calls `abstraction.Op()`; new class = new behavior.                  | The default. Variants differ in the whole operation.              |
| Abstract base + virtual override  | Base fixes a skeleton; subclass overrides a hook (Template Method).           | Variants share a skeleton, differ in one step.                    |
| Strategy injection (`interface`)  | Inject the algorithm; swap by passing a different implementation.             | Behavior chosen by client/config at runtime.                      |
| Delegate / `Func<>`               | The extension point IS a function value; new behavior = new lambda.          | Stateless, single-method variation; avoids ceremony.              |
| Generics + constraints            | One generic type serves any `T`; no edit per element type.                   | The variation is the data type, not the algorithm.                |
| Decorator                         | Wrap an existing object to add behavior without editing its class.           | Cross-cutting additions (logging, caching) layered at runtime.    |
| DI registration / keyed services  | New variant added by registration at the composition root.                   | Production wiring; selection by a runtime key.                    |

## Consequences (benefits and liabilities)

| Benefits                                                            | Liabilities                                                                   |
| ------------------------------------------------------------------ | ----------------------------------------------------------------------------- |
| New behavior added without re-testing existing code.               | More types and indirection; harder to read for trivial cases.                 |
| Lower regression risk: closed code is not touched.                 | Requires correctly predicting the axis of change.                             |
| Variants are independently testable and reusable.                  | Over-application = speculative generality (YAGNI), abstractions with one impl. |
| Pairs with DIP: consumers depend on abstractions.                  | A leaked `Kind`/type-check re-creates the very smell behind an interface.     |
| Aligns with the BCL's extension model (providers, converters).     | The composition root concentrates concrete knowledge (acceptable, by design). |

## Relationship to other principles and patterns

- **Strategy / Template Method / Decorator / Factory** are the mechanical realizations of OCP. Strategy and Decorator close against "behavior added/swapped"; Template Method closes against "one step varies"; Factory closes the consumer against "which concrete to create".
- **Dependency Inversion (DIP)** is OCP's enabler: to be closed, the consumer must depend on an abstraction, not a concrete — that is DIP.
- **Liskov Substitution (LSP)** is OCP's precondition: extension by substituting a new subtype only works if subtypes are behaviorally substitutable. A subtype that breaks the base contract breaks the consumer that was supposed to be closed.
- **Single Responsibility (SRP)**: a class with one reason to change is far easier to keep closed; god-classes accrue type-switches.
- **YAGNI** is OCP's counterweight: do not abstract an axis you cannot name. Refactor to OCP when the second variant arrives.

## Framework / BCL surface that embodies OCP

### Logging providers (extend the pipeline, do not edit it)

```csharp
namespace Microsoft.Extensions.Logging
{
    public interface ILoggerProvider : IDisposable
    {
        ILogger CreateLogger(string categoryName);   // add a sink by implementing this
    }
}
// builder.Logging.AddConsole();         // each AddXxx registers a new provider
// builder.Logging.AddProvider(new MyCustomLoggerProvider());  // open for extension
```

### JSON converters (extend serialization for new types)

```csharp
namespace System.Text.Json.Serialization
{
    public abstract class JsonConverter<T> : JsonConverter
    {
        public abstract T? Read(ref Utf8JsonReader r, Type t, JsonSerializerOptions o);
        public abstract void Write(Utf8JsonWriter w, T value, JsonSerializerOptions o);
    }
}
// options.Converters.Add(new MyTypeConverter());  // JsonSerializer stays closed
```

### ASP.NET Core middleware (extend the request pipeline)

```csharp
// The pipeline is built by ADDING components; the framework's core is not edited.
app.UseMiddleware<RequestTimingMiddleware>();
app.Use(async (ctx, next) => { /* new behavior */ await next(ctx); });
```

### Sorting comparers (extend ordering behavior)

```csharp
namespace System.Collections.Generic
{
    public interface IComparer<in T> { int Compare(T? x, T? y); }   // new ordering = new comparer
}
// list.Sort(new MyComparer());   // List<T>.Sort is closed; behavior extended by the comparer
```

### DI keyed services (select a variant by runtime key)

```csharp
namespace Microsoft.Extensions.DependencyInjection
{
    IServiceCollection AddKeyedSingleton<TService, TImpl>(this IServiceCollection s, object? serviceKey);
    static T GetRequiredKeyedService<T>(this IServiceProvider p, object? serviceKey) where T : notnull;
}
// Adding a variant = one AddKeyedSingleton; the resolver code is unchanged.
```

## Sources

- https://dotnettutorials.net/lesson/open-closed-principle/
- https://dotnettutorials.net/lesson/solid-design-principles/
- https://learn.microsoft.com/en-us/dotnet/core/extensions/logging-providers
- https://learn.microsoft.com/en-us/dotnet/standard/serialization/system-text-json/converters-how-to
- https://learn.microsoft.com/en-us/aspnet/core/fundamentals/middleware/
- https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.icomparer-1
- https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection#keyed-services

Verified 2026-06-20.
