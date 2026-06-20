# Dependency Injection / IoC: Structure, Participants, and API Surface

This file gives the formal structure of Dependency Injection, distinguishes it from
Inversion of Control and the Dependency Inversion Principle, and documents the exact
.NET container API surface that embodies the pattern.

## Three layered ideas (do not conflate)

```
Inversion of Control (IoC)  ── broad PRINCIPLE ("don't call us, we'll call you")
    │   realized by many mechanisms:
    │     events, callbacks, Template Method, the main loop,
    │     Service Locator, AND Dependency Injection
    │
    ├── Dependency Inversion Principle (DIP)  ── SOLID's 'D', a DESIGN RULE
    │       "Depend on abstractions, not concretions.
    │        High-level and low-level modules both depend on the abstraction."
    │
    └── Dependency Injection (DI)  ── a TECHNIQUE that satisfies DIP and IoC
            "A class is GIVEN its dependencies; it does not create them."
            Forms: constructor, property/setter, method/interface.
                │
                └── IoC container / DI container  ── an optional TOOL
                        Automates resolution + lifetime management.
                        In .NET: Microsoft.Extensions.DependencyInjection.
```

- IoC is the *superset*. Every DI is IoC, but not every IoC is DI (an event handler the
  framework invokes is IoC without being DI).
- DIP is about the *direction of the source-code dependency arrow*; DI is a runtime
  mechanism that helps you achieve it.
- The container is *not* required. Pure DI (hand-wiring in a composition root) is still DI.

## Participant roles and responsibilities

| Role | Responsibility | C# manifestation |
| --- | --- | --- |
| Service / abstraction | Declares the capability the client needs | `interface IMessageSink` |
| Concrete service | Implements the abstraction; the swappable detail | `sealed class SmtpEmailSink : IMessageSink` |
| Client (high-level module) | Uses the abstraction; declares it as a dependency, never constructs it | `OrderService(IMessageSink sink)` |
| Injector | Creates concrete services and supplies them to clients | `new OrderService(new SmtpEmailSink())` (Pure DI) or the container |
| Composition root | The single place wiring concretes to abstractions | `Main`, or `ConfigureServices`/`IServiceCollection` |
| Resolver | Builds an object graph on demand | `IServiceProvider.GetRequiredService<T>()` |

## Text UML

```
            ┌────────────────────┐
            │  «interface»       │
            │   IMessageSink     │◄───────────────┐  depends on (DIP)
            │  + Send(string)    │                │
            └─────────▲──────────┘                │
                      │ implements                │
            ┌─────────┴──────────┐      ┌─────────┴──────────┐
            │   SmtpEmailSink    │      │    OrderService    │  (high-level module)
            │  + Send(string)    │      │  -sink: IMessageSink│
            └────────────────────┘      │  + Place(string)   │
                      ▲                  └─────────▲──────────┘
                      │ creates                    │ creates
                      └──────────┬─────────────────┘
                                 │
                        ┌────────┴─────────┐
                        │ Composition Root │   IServiceCollection / Main
                        │  (the Injector)  │
                        └──────────────────┘
```

The client→abstraction and concrete→abstraction arrows both point at `IMessageSink`:
that is dependency inversion. Only the composition root touches concrete types.

## The injection forms compared

| Form | How the dependency arrives | Use when | Risk |
| --- | --- | --- | --- |
| Constructor | A constructor parameter, stored read-only | The dependency is required (almost always) | None — preferred default |
| Property/Setter | A settable public property after construction | The dependency is optional with a safe default | Object valid-looking but dependency never set |
| Method | A parameter of the one method that needs it | Dependency varies per call / used by one method | Caller must remember to pass it each call |
| Interface (GoF) | An interface declares a setter the injector calls | Legacy/framework injection contracts | Verbose; rarely used in modern .NET |

## Consequences (benefits and liabilities)

| Benefits | Liabilities |
| --- | --- |
| Loose coupling: clients depend on abstractions, swappable without edits | Indirection: harder to trace which concrete runs without reading registrations |
| Testability: inject fakes/mocks; no real I/O in unit tests | A container adds a runtime dependency and a learning curve |
| Lifetime management centralized (Singleton/Scoped/Transient) | Captive-dependency bugs if lifetimes are mismatched |
| Single composition root: construction policy lives in one place | Misused as a Service Locator, dependencies become hidden again |
| Configuration externalized (`IOptions<T>`) | Over-abstraction: interfaces with one implementation add ceremony |

## Relationship to other patterns

- Strategy: injecting an interface so behavior can be chosen is Strategy delivered by DI.
- Factory Method / Abstract Factory: a registered `Func<T>` or factory delegate defers and
  parameterizes construction inside the container.
- Singleton: `AddSingleton` is the framework-blessed Singleton; it replaces the hand-rolled
  static-instance GoF form.
- Service Locator: the *anti-pattern sibling* of DI — same goal (decoupling construction)
  but it hides dependencies behind a runtime lookup. Prefer DI.
- Template Method: another IoC mechanism (the base class calls your overridden steps),
  showing IoC is broader than DI.

## .NET container API surface

### Registration: IServiceCollection

```csharp
namespace Microsoft.Extensions.DependencyInjection;

public interface IServiceCollection : IList<ServiceDescriptor> { }

// Extension methods (Microsoft.Extensions.DependencyInjection.Extensions):
IServiceCollection AddSingleton<TService, TImplementation>() where TImplementation : class, TService;
IServiceCollection AddScoped<TService, TImplementation>()    where TImplementation : class, TService;
IServiceCollection AddTransient<TService, TImplementation>() where TImplementation : class, TService;

// Factory overloads:
IServiceCollection AddSingleton<TService>(Func<IServiceProvider, TService> factory);
// Instance overload (Singleton only):
IServiceCollection AddSingleton<TService>(TService instance);

// Idempotent / replace helpers:
void TryAddSingleton<TService, TImplementation>();
void TryAddEnumerable(ServiceDescriptor descriptor);   // for multiple impls of one service
```

### Building and resolution: IServiceProvider

```csharp
namespace System;
public interface IServiceProvider
{
    object? GetService(Type serviceType);              // returns null if unregistered
}

// Extension methods on IServiceProvider:
T? GetService<T>();
T  GetRequiredService<T>();                            // throws if unregistered
IEnumerable<T> GetServices<T>();                       // all registrations of T

// Building the provider:
ServiceProvider BuildServiceProvider(this IServiceCollection services);
ServiceProvider BuildServiceProvider(this IServiceCollection services, ServiceProviderOptions options);
```

`ServiceProviderOptions.ValidateScopes` (true) throws when a Singleton resolves a Scoped
service (catches captive dependencies). `ValidateOnBuild` (true) validates the whole graph
at build time. Both are enabled by the ASP.NET Core host in the Development environment.

### Scopes

```csharp
public interface IServiceScopeFactory { IServiceScope CreateScope(); }
public interface IServiceScope : IDisposable { IServiceProvider ServiceProvider { get; } }

// Usage:
using IServiceScope scope = provider.CreateScope();
var uow = scope.ServiceProvider.GetRequiredService<IUnitOfWork>();
// Scoped services created here are disposed when the scope is disposed.
```

### ActivatorUtilities

```csharp
namespace Microsoft.Extensions.DependencyInjection;
public static class ActivatorUtilities
{
    // Resolve constructor params from `provider`, supply the rest from `parameters`.
    public static T CreateInstance<T>(IServiceProvider provider, params object[] parameters);
    public static object CreateInstance(IServiceProvider provider, Type instanceType, params object[] parameters);

    // Build a reusable factory (faster for repeated creation):
    public static ObjectFactory CreateFactory(Type instanceType, Type[] argumentTypes);

    // Resolve from container or construct if unregistered:
    public static T GetServiceOrCreateInstance<T>(IServiceProvider provider);
}
```

`ActivatorUtilities.CreateInstance` is how you construct an *unregistered* type while still
pulling its registered dependencies from the container — the basis of typed factories.

### Lifetimes (semantics)

| `ServiceLifetime` | Created | Disposed | Notes |
| --- | --- | --- | --- |
| `Singleton` | Once, on first resolution from the root | When the root provider is disposed | Must be thread-safe; never capture shorter-lived state |
| `Scoped` | Once per `IServiceScope` | When that scope is disposed | One web request = one scope in ASP.NET Core |
| `Transient` | Every resolution | If `IDisposable`, by the owning scope/root | Cheap, stateless; a Transient resolved from root lives until root disposal |

The container disposes services it created that implement `IDisposable`/`IAsyncDisposable`,
*except* instances you registered via `AddSingleton(instance)` (you own those).

## Sources

- DotNetTutorials, "Inversion of Control (IoC) in C#":
  https://dotnettutorials.net/lesson/inversion-of-control-design-pattern-csharp/
- DotNetTutorials, "Dependency Injection Design Pattern in C#":
  https://dotnettutorials.net/lesson/dependency-injection-design-pattern-csharp/
- DotNetTutorials, "Dependency Inversion Principle in C#":
  https://dotnettutorials.net/lesson/dependency-inversion-principle/
- Microsoft Learn, "Dependency injection in .NET":
  https://learn.microsoft.com/dotnet/core/extensions/dependency-injection
- Microsoft Learn, "Dependency injection guidelines":
  https://learn.microsoft.com/dotnet/core/extensions/dependency-injection-guidelines
- Microsoft Learn, `IServiceCollection`:
  https://learn.microsoft.com/dotnet/api/microsoft.extensions.dependencyinjection.iservicecollection
- Microsoft Learn, `IServiceProvider`:
  https://learn.microsoft.com/dotnet/api/system.iserviceprovider
- Microsoft Learn, `ServiceProviderOptions`:
  https://learn.microsoft.com/dotnet/api/microsoft.extensions.dependencyinjection.serviceprovideroptions
- Microsoft Learn, `ActivatorUtilities`:
  https://learn.microsoft.com/dotnet/api/microsoft.extensions.dependencyinjection.activatorutilities
- Microsoft Learn, `ServiceLifetime`:
  https://learn.microsoft.com/dotnet/api/microsoft.extensions.dependencyinjection.servicelifetime

Verified 2026-06-20.
