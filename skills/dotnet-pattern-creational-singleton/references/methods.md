# Singleton: Participants, Structure, and Framework Surface

## Participant roles and responsibilities

| Role (GoF) | Responsibility | C# realization |
| --- | --- | --- |
| Singleton | Declares the static access point; owns and guards the unique instance; defines a private constructor so no external `new` is possible | `sealed class Foo { private Foo() {} }` |
| Unique instance (state) | Holds the single object reference for the process | `private static Foo? _instance;` / `static readonly Lazy<Foo>` / `static readonly Foo` |
| Access point (operation) | Returns the one instance, creating it on first request if lazy | `public static Foo Instance { get; }` |
| Client | Uses the instance through the access point; never constructs it | `Foo.Instance.DoWork()` |

In modern .NET the "access point" role is delegated to the DI container: the
`IServiceProvider` returns the single registered instance, and clients receive it by
constructor injection instead of touching a static member.

## Text UML / structure diagram

```
        +-------------------------------+
        |          Singleton            |   <<sealed>>
        +-------------------------------+
        | - static instance : Singleton |   (or static Lazy<Singleton>)
        +-------------------------------+
        | - Singleton()    (private)    |   <- blocks external construction
        | + static Instance : Singleton |   <- global access point
        | + Operation()                 |
        +-------------------------------+
                     ^  returns the single
                     |  shared instance
              +-------------+
              |   Client    |  calls Singleton.Instance
              +-------------+
```

DI variant:

```
  IServiceCollection.AddSingleton<IFoo, Foo>()
        |
        v
  IServiceProvider  --GetRequiredService<IFoo>()-->  the one Foo instance
        ^                                                   |
        |  constructor injection                            |
  +-----------+                                             |
  |  Client   |<--------------------------------------------+
  +-----------+
```

## Consequences (benefits and liabilities)

| Benefits | Liabilities |
| --- | --- |
| Guarantees exactly one instance and controlled access to it | Introduces global state, which couples callers and hides dependencies |
| Allows lazy creation (`Lazy<T>`) so cost is paid only if used | Hard to unit-test: static access cannot be substituted with a fake |
| Can implement interfaces and be polymorphic (unlike a static class) | Mutable shared state needs explicit thread-safety and risks contention |
| The single object can be passed as a dependency | Lifetime is process-wide; wrong for per-request/per-user data |
| With DI, the container supplies thread-safe lazy single creation for free | Hand-rolled forms are easy to get wrong (race, missing `volatile`, not sealed) |

## Singleton vs Static class (full comparison)

| Capability | Singleton instance | Static class |
| --- | --- | --- |
| Can implement an interface | Yes | No |
| Can be passed as a dependency / method argument | Yes (it is an object) | No (no instance exists) |
| Supports polymorphism / virtual dispatch | Yes | No |
| Lazy (on-first-use) initialization | Yes (`Lazy<T>` or static ctor) | Only the static-ctor timing; cannot defer per-member |
| Mockable / substitutable in tests | Yes, when accessed via an interface + DI | No |
| Can be registered in a DI container | Yes (`AddSingleton`) | No |
| Holds instance state with identity | Yes | Class-level static state only |
| Inheritance | Should be `sealed` (deliberately none) | None (cannot inherit/instantiate) |

Use a static class only for pure stateless helpers (e.g. `Math`-style utilities). Use a
Singleton when you need an object: an interface, lazy init, DI, or the ability to mock.

## Why `sealed`: the subclass / nested-class reasoning

The single-instance invariant relies on the constructor being the ONLY construction
path and that path being controlled. Inheritance reopens it:

- A `protected` constructor (needed if a derived type were allowed) is reachable by any
  subclass, which can then create additional instances alongside `Instance`.
- Even a `private` constructor is reachable by a class NESTED inside the Singleton, so
  "private ctor" alone is not airtight against a deliberately nested derived type.
- A subclass also splits the type identity: `Instance` is the base type, but client code
  may now encounter a derived instance, so "the one and only" is no longer well defined.

`sealed` removes inheritance entirely, closing every alternate construction path. This is
why the canonical thread-safe Singleton class is always `sealed`.

## BCL / framework API surface

### `Lazy<T>` (System)

```csharp
public class Lazy<T>
{
    public Lazy(Func<T> valueFactory);
    public Lazy(Func<T> valueFactory, bool isThreadSafe);
    public Lazy(Func<T> valueFactory, LazyThreadSafetyMode mode);
    public bool IsValueCreated { get; }
    public T Value { get; }   // runs the factory at most once (default mode)
}
```

`LazyThreadSafetyMode` values:

| Mode | Meaning |
| --- | --- |
| `None` | Not thread-safe; cheapest. Use only when access is single-threaded. |
| `PublicationOnly` | Multiple factory runs may race, but exactly one result is published. |
| `ExecutionAndPublication` | Default. Factory runs at most once even under concurrency. Correct for Singletons. |

### `volatile` field modifier

Guarantees that reads and writes of the field are not reordered around other memory
operations in a way that would expose a partially constructed object. Required for the
hand-written double-checked-locking Singleton field.

### Dependency injection (Microsoft.Extensions.DependencyInjection)

```csharp
public interface IServiceCollection : IList<ServiceDescriptor> { }

public static class ServiceCollectionServiceExtensions
{
    public static IServiceCollection AddSingleton<TService, TImplementation>(this IServiceCollection services)
        where TService : class where TImplementation : class, TService;
    public static IServiceCollection AddSingleton<TService>(this IServiceCollection services, TService implementationInstance)
        where TService : class;
}

public interface IServiceProvider { object? GetService(Type serviceType); }

public static class ServiceProviderServiceExtensions
{
    public static T GetRequiredService<T>(this IServiceProvider provider) where T : notnull;
}
```

Lifetimes: `Singleton` (one per container/app), `Scoped` (one per scope/request),
`Transient` (one per resolution). `AddSingleton` is the framework realization of the
Singleton pattern: the container creates the instance once, lazily, thread-safely.

### Other BCL Singletons / shared instances

- `System.Buffers.ArrayPool<T>.Shared` — a static, process-wide shared pool.
- `System.Console.Out` — the single shared `TextWriter` for standard output.
- `System.Net.Http.HttpClient` — intended to be long-lived and shared, not per-call.

## Relationship to other patterns

- Abstract Factory, Builder, and Prototype objects are often implemented as Singletons
  (you usually need only one factory/builder).
- Facade objects are frequently Singletons (one entry point to a subsystem).
- Dependency Injection supersedes Singleton as the access mechanism: register the type
  with a Singleton lifetime instead of providing a static global access point.

## Sources

- DotNetTutorials, "Singleton Design Pattern in C#":
  https://dotnettutorials.net/lesson/singleton-design-pattern/
- DotNetTutorials, "Thread Safe Singleton Design Pattern in C#":
  https://dotnettutorials.net/lesson/thread-safe-singleton-design-pattern/
- DotNetTutorials, "Singleton vs Static Class in C#":
  https://dotnettutorials.net/lesson/singleton-vs-static-class-in-csharp/
- Microsoft Learn, `Lazy<T>`: https://learn.microsoft.com/dotnet/api/system.lazy-1
- Microsoft Learn, `LazyThreadSafetyMode`:
  https://learn.microsoft.com/dotnet/api/system.threading.lazythreadsafetymode
- Microsoft Learn, `volatile` keyword:
  https://learn.microsoft.com/dotnet/csharp/language-reference/keywords/volatile
- Microsoft Learn, Dependency injection in .NET:
  https://learn.microsoft.com/dotnet/core/extensions/dependency-injection
- Microsoft Learn, `IServiceCollection`:
  https://learn.microsoft.com/dotnet/api/microsoft.extensions.dependencyinjection.iservicecollection
- Microsoft Learn, `ArrayPool<T>`:
  https://learn.microsoft.com/dotnet/api/system.buffers.arraypool-1
- Microsoft Learn, `Console.Out`:
  https://learn.microsoft.com/dotnet/api/system.console.out

Verified 2026-06-20.
