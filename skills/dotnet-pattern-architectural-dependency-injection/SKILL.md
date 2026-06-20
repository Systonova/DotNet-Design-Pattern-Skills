---
name: dotnet-pattern-architectural-dependency-injection
description: >
  Use when a class hard-codes its collaborators with `new` and you want to swap,
  mock, or configure them from the outside, e.g. "my class creates its own
  database/logger/HttpClient and I can't unit-test it", "how do I wire up services
  centrally", "how do I register services and control their lifetime", or "how do I
  get an interface instead of newing up a concrete type". Prevents conflating the
  three distinct ideas (the Dependency Inversion Principle, Dependency Injection,
  and an IoC container), the Service-Locator anti-pattern, and the captive-dependency
  bug (a Scoped/Transient service trapped inside a Singleton). Covers Inversion of
  Control (the Hollywood Principle), DIP vs DI vs IoC container, the three injection
  forms (constructor, property/setter, method/interface), the .NET built-in container
  (IServiceCollection, IServiceProvider, ActivatorUtilities), service lifetimes
  (Singleton/Scoped/Transient), and Pure DI (a manual composition root) versus a
  container. Targets C# 13 / .NET 10.
  Keywords: dependency injection, inversion of control, IoC, Hollywood principle,
  dependency inversion principle, DIP, SOLID D, constructor injection, property
  injection, setter injection, method injection, IServiceCollection, IServiceProvider,
  ActivatorUtilities, service lifetime, singleton scoped transient, captive dependency,
  composition root, pure DI, AddScoped, AddSingleton, AddTransient, IOptions,
  IHttpClientFactory, how do I make my class testable, how do I swap an implementation,
  how do I stop newing up dependencies, how do I register services.
license: MIT
compatibility: "Designed for Claude Code. C# 13 / .NET 10 examples."
metadata:
  author: Systonova
  version: "1.0"
---

# Dependency Injection Design Pattern

Supply a class's dependencies from the outside instead of letting it construct them,
so that the class depends on abstractions it does not create or own.

## Quick Reference

Three ideas that are constantly confused. Keep them separate:

| Term | What it is | Layer |
| --- | --- | --- |
| Inversion of Control (IoC) | The broad principle: the framework calls your code, not vice versa ("don't call us, we'll call you"). Includes events, template method, callbacks, service locator, AND DI. | Principle |
| Dependency Inversion Principle (DIP) | SOLID's "D": high-level modules and low-level modules both depend on abstractions, not on each other. About the direction of source-code dependencies. | Design principle |
| Dependency Injection (DI) | A technique that achieves DIP/IoC: a class receives its dependencies (via constructor/property/method) rather than creating them. | Technique |
| IoC container / DI container | A library that resolves a graph of dependencies and manages their lifetimes (e.g. `Microsoft.Extensions.DependencyInjection`). | Tool |

| GoF/DI Role | C# construct |
| --- | --- |
| Client (high-level module) | A class declaring an interface dependency in its constructor |
| Service (abstraction) | An `interface` (or abstract type) |
| Concrete service | The implementing class registered in the container |
| Injector / Composition root | `IServiceCollection` registrations + `BuildServiceProvider()` |
| Resolver | `IServiceProvider.GetRequiredService<T>()` |

| Use when | Avoid when |
| --- | --- |
| A class needs collaborators you want to swap, mock, or configure externally | The dependency is a trivial value type or framework primitive (`string`, `int`) with no abstraction value |
| You want testable code: inject a fake in tests instead of hitting a real DB/network | You are inside a tight inner loop where resolution overhead matters and the type never changes |
| A dependency graph is large enough that wiring by hand becomes error-prone (use a container) | The whole graph is two classes — Pure DI (manual `new`) is clearer than a container |
| You want lifetimes (one-per-app, one-per-request, one-per-use) managed for you | You only need a single static helper with no state (a `static` method is simpler) |

## Decision Tree

```
Should I inject this dependency?
├─ Does the class `new` up something with side effects (DB, file, clock, network,
│  randomness) that you'd want to fake in a test?
│  └─ YES → Inject it behind an interface. (Constructor injection by default.)
├─ Is it a stable, pure, dependency-free value (Math, a constant, a record)?
│  └─ NO need to inject — just use it directly.
└─ Is the dependency optional with a sensible default?
   └─ Consider property injection, but prefer a constructor with a default arg.

Which injection form?
├─ Required for the object to be valid at all      → Constructor injection (DEFAULT).
├─ Optional, has a no-op default, set after build  → Property/setter injection.
└─ Needed by ONE method, varies per call           → Method injection (a parameter).

Container or Pure DI?
├─ Small app / library / few dependencies / want zero framework deps
│  → Pure DI: build the graph by hand in one composition root.
└─ Many services, varied lifetimes, plug-ins, ASP.NET Core
   → Use Microsoft.Extensions.DependencyInjection (IServiceCollection).

Which lifetime?
├─ Stateless or app-wide shared, thread-safe       → Singleton.
├─ One instance per logical operation/web request  → Scoped.
└─ A fresh instance every time it's resolved        → Transient.

DI vs Service Locator?
├─ Dependencies declared as constructor params, visible in the signature → DI (GOOD).
└─ Class pulls dependencies from a passed-in IServiceProvider at runtime → Service
   Locator (AVOID — hides dependencies, breaks compile-time checking & testability).
```

## Structure

- Service (role) → an `interface IMessageSink` that abstracts a capability.
- Concrete service (role) → `sealed class EmailSink : IMessageSink`.
- Client / high-level module (role) → a class taking `IMessageSink` as a constructor
  parameter; it depends on the abstraction, never on `EmailSink` directly.
- Injector / composition root (role) → the single place that knows the concrete wiring:
  either hand-written `new` calls (Pure DI) or `IServiceCollection` registrations.
- Resolver (role) → `IServiceProvider`, which builds the object graph on request.

DIP is the *why* (depend on abstractions); DI is the *how* (pass them in); the container
is an optional *tool* that automates the how.

## Patterns

### 1. The problem: a class that creates its own dependencies (no DI)

Tightly coupled. `OrderService` hard-wires `SmtpEmailSink`; you cannot test it without
sending real email, and you cannot swap the channel.

```csharp
public sealed class SmtpEmailSink
{
    public void Send(string msg) => Console.WriteLine($"SMTP: {msg}");
}

public sealed class OrderService
{
    private readonly SmtpEmailSink _sink = new();   // hard dependency, created internally

    public void Place(string order)
    {
        // ... business logic ...
        _sink.Send($"Order placed: {order}");
    }
}
```

This violates DIP: the high-level `OrderService` depends on the low-level concrete
`SmtpEmailSink`. NEVER bake side-effecting collaborators in with `new` like this.

### 2. Inversion of Control via the Dependency Inversion Principle

Introduce an abstraction both sides depend on. Now `OrderService` (high-level) and
`SmtpEmailSink` (low-level) both depend on `IMessageSink`. The arrow of dependency is
inverted: the low-level detail points *up* at the abstraction the high level owns.

```csharp
public interface IMessageSink
{
    void Send(string message);
}

public sealed class SmtpEmailSink : IMessageSink
{
    public void Send(string message) => Console.WriteLine($"SMTP: {message}");
}
```

### 3. Constructor injection (the default, preferred form)

The dependency is a constructor parameter, stored in a `readonly` field. The object is
never in a half-built state; the dependency is mandatory and visible in the signature.
With a C# 13 primary constructor it is one line.

```csharp
public sealed class OrderService(IMessageSink sink)
{
    public void Place(string order) => sink.Send($"Order placed: {order}");
}

// Composition root wires the concrete choice; OrderService never sees it.
var service = new OrderService(new SmtpEmailSink());
service.Place("SKU-42");   // SMTP: Order placed: SKU-42
```

ALWAYS prefer constructor injection: dependencies are explicit, immutable, and the
compiler enforces that none is missing. Use it unless you have a specific reason not to.

### 4. Property / setter injection (optional dependencies only)

The dependency is set through a settable property after construction. Use ONLY for
truly optional collaborators that have a safe default, e.g. a logger that defaults to a
no-op. The risk is a valid-looking object whose dependency was never set.

```csharp
public interface IAuditLog { void Write(string entry); }

public sealed class NullAuditLog : IAuditLog
{
    public void Write(string entry) { /* no-op */ }
}

public sealed class PaymentService(IMessageSink sink)
{
    // Optional: defaults to a no-op so the object is valid without it.
    public IAuditLog Audit { get; set; } = new NullAuditLog();

    public void Charge(decimal amount)
    {
        Audit.Write($"Charged {amount:C}");
        sink.Send($"Payment of {amount:C} processed");
    }
}
```

NEVER use property injection for a *required* dependency: nothing forces the caller to
set it, so the object can be constructed in an invalid state and fail later with an NRE.

### 5. Method / interface injection (per-call dependency)

The dependency is passed to the single method that needs it, not stored on the object.
Use when a collaborator varies per call or is needed by exactly one operation. "Interface
injection" is the GoF variant: an interface declares a setter the injector calls.

```csharp
public interface IClock { DateTime UtcNow { get; } }

public sealed class SystemClock : IClock
{
    public DateTime UtcNow => DateTime.UtcNow;
}

public sealed class ReportService
{
    // The clock is needed only here, and may differ per call (e.g. a test clock).
    public string Stamp(IClock clock, string report) =>
        $"[{clock.UtcNow:O}] {report}";
}

// GoF "interface injection": the type advertises that it accepts the dependency.
public interface ISinkAware
{
    void SetSink(IMessageSink sink);
}
```

### 6. The .NET built-in container: IServiceCollection / IServiceProvider

`Microsoft.Extensions.DependencyInjection` is the framework container. Register
abstractions to implementations on an `IServiceCollection`, build an `IServiceProvider`,
and resolve. The container performs constructor injection automatically by inspecting the
constructor's parameters and resolving each in turn.

```csharp
using Microsoft.Extensions.DependencyInjection;

var services = new ServiceCollection();
services.AddSingleton<IMessageSink, SmtpEmailSink>();
services.AddTransient<OrderService>();          // its IMessageSink is auto-injected

using ServiceProvider provider = services.BuildServiceProvider();

// GetRequiredService throws if unregistered; GetService returns null.
OrderService svc = provider.GetRequiredService<OrderService>();
svc.Place("SKU-7");                             // SMTP: Order placed: SKU-7
```

`OrderService` has no idea a container exists — it just declares `IMessageSink`. This is
why DI keeps classes container-agnostic and testable.

### 7. ActivatorUtilities: mixing container services with explicit arguments

`ActivatorUtilities.CreateInstance<T>` builds a type that is NOT registered, pulling the
*registered* constructor parameters from the provider and supplying the rest yourself.
Useful for factories that need both DI services and runtime values.

```csharp
using Microsoft.Extensions.DependencyInjection;

public sealed class Invoice(IMessageSink sink, string customer)
{
    public void Notify() => sink.Send($"Invoice ready for {customer}");
}

var services = new ServiceCollection();
services.AddSingleton<IMessageSink, SmtpEmailSink>();
using var provider = services.BuildServiceProvider();

// "Acme" is the explicit arg; IMessageSink comes from the container.
Invoice inv = ActivatorUtilities.CreateInstance<Invoice>(provider, "Acme");
inv.Notify();                                   // SMTP: Invoice ready for Acme
```

### 8. Service lifetimes: Singleton, Scoped, Transient

| Lifetime | Registration | One instance per | Typical use |
| --- | --- | --- | --- |
| Singleton | `AddSingleton` | The whole application / root provider | Stateless or thread-safe shared services (caches, config) |
| Scoped | `AddScoped` | One `IServiceScope` (e.g. one web request) | Per-request state: `DbContext`, the current user/unit-of-work |
| Transient | `AddTransient` | Every single resolution | Lightweight, stateless, cheap-to-build helpers |

```csharp
using Microsoft.Extensions.DependencyInjection;

var services = new ServiceCollection();
services.AddSingleton<ICache, MemoryCache>();
services.AddScoped<IUnitOfWork, EfUnitOfWork>();
services.AddTransient<IPriceCalculator, PriceCalculator>();
using var provider = services.BuildServiceProvider();

// Scoped instances differ between scopes, identical within one scope.
using IServiceScope s1 = provider.CreateScope();
using IServiceScope s2 = provider.CreateScope();
var a = s1.ServiceProvider.GetRequiredService<IUnitOfWork>();
var b = s1.ServiceProvider.GetRequiredService<IUnitOfWork>();
var c = s2.ServiceProvider.GetRequiredService<IUnitOfWork>();
// ReferenceEquals(a, b) == true ; ReferenceEquals(a, c) == false
```

### 9. The captive-dependency pitfall

A Singleton lives forever, so any Scoped or Transient service it captures via constructor
injection is *promoted* to the Singleton's lifetime — it is created once and never
refreshed. A captured `DbContext` (Scoped) leaks across requests and corrupts state.

```csharp
// WRONG: Singleton capturing a Scoped dependency.
services.AddScoped<IUnitOfWork, EfUnitOfWork>();
services.AddSingleton<ReportGenerator>();       // takes IUnitOfWork in its ctor → captive

// The single ReportGenerator pins ONE IUnitOfWork for the whole app lifetime.
```

Fixes: make the consumer Scoped too; or inject `IServiceScopeFactory`/`IServiceProvider`
and create a fresh scope per operation; or inject a factory `Func<IUnitOfWork>`. In
development, `BuildServiceProvider(new ServiceProviderOptions { ValidateScopes = true })`
(the ASP.NET Core default) throws when a Singleton resolves a Scoped service so you catch
this at startup. NEVER inject a Scoped/Transient stateful service directly into a Singleton.

### 10. Pure DI (a manual composition root) vs a container

You do not *need* a container to do DI. "Pure DI" wires the graph by hand in one place —
the composition root, typically `Main`. It is the clearest option for small apps and
libraries, has zero framework dependencies, and fails at compile time if a dependency is
missing.

```csharp
public static class Program
{
    public static void Main()
    {
        // The composition root: the ONE place that knows concrete types.
        IMessageSink sink = new SmtpEmailSink();
        var orders = new OrderService(sink);
        orders.Place("SKU-1");                  // SMTP: Order placed: SKU-1
    }
}
```

Prefer Pure DI when the graph is small and stable. Reach for a container once lifetimes,
plug-in discovery, or a large graph make manual wiring tedious and error-prone. Either
way, keep object construction confined to the composition root — NEVER scatter `new`
calls for services through your domain code.

## .NET in the wild

- `Microsoft.Extensions.DependencyInjection` — the framework's IoC container:
  `IServiceCollection` for registration, `IServiceProvider` for resolution. Used across
  ASP.NET Core, Worker Service, Generic Host, MAUI, and Blazor.
- ASP.NET Core constructor injection — controllers, Razor components, minimal-API
  handlers, and `IHostedService`/`BackgroundService` all receive dependencies via their
  constructors; per-request services are resolved from a request `IServiceScope`.
- `IServiceProvider` — the resolution abstraction; the closest thing in .NET to a
  Service Locator, deliberately kept at the edges (the composition root) not in domain code.
- `IOptions<T>` / `IOptionsSnapshot<T>` / `IOptionsMonitor<T>` — strongly-typed config
  injected as a dependency rather than read from a global; bound from configuration and
  registered with `services.Configure<T>(...)`.
- `IHttpClientFactory` typed clients — `services.AddHttpClient<IGitHubClient, GitHubClient>()`
  injects a correctly-pooled `HttpClient` into your typed client, solving socket
  exhaustion while keeping the client testable.

## Anti-patterns (summary)

- NEVER conflate DIP, DI, and the IoC container — they are a principle, a technique, and a
  tool. Saying "we use IoC" tells you nothing about which.
- NEVER use the Service Locator form (injecting `IServiceProvider` and pulling services in
  method bodies) in domain code — it hides dependencies and defeats compile-time checks.
- NEVER inject a Scoped or Transient stateful service into a Singleton — it becomes captive
  and leaks across operations. Use a scope factory or a `Func<T>`.
- NEVER use property/setter injection for a required dependency — the object can exist in an
  invalid state and fail later with a null reference.
- NEVER scatter `new` calls for services through business logic — confine construction to
  the composition root.
- NEVER register a service with a lifetime longer than the dependencies it holds (the
  captive-dependency rule); enable `ValidateScopes`/`ValidateOnBuild` to catch it.
- NEVER reach for a container when two classes and a `new` would do — Pure DI is simpler.
- NEVER let constructors do real work (I/O, network) — they should only store injected
  dependencies, so the container can build the graph cheaply.

See `references/anti-patterns.md` for symptoms, wrong code, the .NET reason, and fixes.

## Cross-references

- dotnet-pattern-creational-singleton — the modern "register as a DI singleton" approach
  replaces the hand-rolled GoF Singleton; see also the captive-dependency rule here.
- dotnet-pattern-creational-factory-method — a `Func<T>` or factory registration is how you
  defer/parameterize construction inside a container.
- dotnet-pattern-behavioral-strategy — injecting an interface so behavior can be swapped is
  Strategy realized through DI.
- dotnet-pattern-core-overview — where DI/IoC sits among the architectural patterns.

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
- Microsoft Learn, `ActivatorUtilities`:
  https://learn.microsoft.com/dotnet/api/microsoft.extensions.dependencyinjection.activatorutilities
- Microsoft Learn, `IOptions<T>` / Options pattern:
  https://learn.microsoft.com/dotnet/core/extensions/options
- Microsoft Learn, `IHttpClientFactory`:
  https://learn.microsoft.com/dotnet/core/extensions/httpclient-factory

Verified 2026-06-20.
