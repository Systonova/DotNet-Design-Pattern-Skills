---
name: dotnet-pattern-structural-decorator
description: >
  Use when you need to attach extra responsibilities to a single object dynamically
  without changing its class or subclassing, e.g. "I want to add logging/caching/retry
  around a service but keep the same interface" or "I need to layer optional behaviors
  on one instance and mix them at runtime".
  Prevents the subclass explosion you get when every combination of optional features
  becomes its own derived type, and prevents confusing Decorator with Proxy (controls
  access) or Adapter (changes the interface).
  Covers the Decorator pattern (Component/ConcreteComponent/Decorator/ConcreteDecorator),
  stacking decorators and order sensitivity, Decorator vs inheritance, Decorator vs Proxy
  vs Adapter, and idiomatic .NET registration via a DI factory wrap or Scrutor Decorate.
  Targets C# 13 / .NET 10.
  Keywords: decorator pattern, wrapper, wrap an object, add behavior dynamically,
  cross-cutting concerns, logging decorator, caching decorator, retry decorator,
  Stream BufferedStream GZipStream, Scrutor Decorate, register decorator in DI,
  how do I add behavior to an object without changing its class, how do I layer
  optional features at runtime, alternative to subclassing.
license: MIT
compatibility: "Designed for Claude Code. C# 13 / .NET 10 examples."
metadata:
  author: Systonova
  version: "1.0"
---

# Decorator Design Pattern

Attach additional responsibilities to an object dynamically. Decorators provide a
flexible alternative to subclassing for extending functionality.

## Quick Reference

| GoF role          | C# construct                                                      |
| ----------------- | ---------------------------------------------------------------- |
| Component         | `interface INotifier` (or an abstract base) — the shared contract |
| ConcreteComponent | `sealed class EmailNotifier : INotifier` — the core object       |
| Decorator         | `abstract class NotifierDecorator(INotifier inner) : INotifier`  |
| ConcreteDecorator | `sealed class SmsNotifier(INotifier inner) : NotifierDecorator`  |
| Client            | Builds the wrap stack, talks only to `INotifier`                 |

| Use when                                                       | Avoid when                                              |
| -------------------------------------------------------------- | ------------------------------------------------------- |
| You need optional behaviors that combine in many permutations  | There is exactly one fixed behavior — just write it     |
| You must add behavior at runtime, per instance                 | Behavior is chosen once at compile time for the whole type |
| You want to keep the SAME interface and stay transparent       | You need to CHANGE the interface (use Adapter)          |
| Cross-cutting concerns (logging, caching, retry) wrap a service | You only control object lifecycle/access (use Proxy)    |
| Subclassing would explode into N×M feature combinations         | A single `switch`/flags field is simpler and clearer    |

## Decision Tree

```
Should I use Decorator here?
|
+-- Do I want to ADD behavior while keeping the same interface?
|     NO  -> different interface needed? use Adapter. Control access/lifecycle? use Proxy.
|     YES -> continue
|
+-- Do the behaviors combine in many optional permutations (log + cache + retry ...)?
|     NO  -> one fixed extension -> just subclass once or edit the class.
|     YES -> continue
|
+-- Must the combination be chosen at runtime / per instance?
      NO  -> compile-time-only choice -> a single derived type may be enough.
      YES -> use Decorator: wrap the component in a chain of decorators.
```

```
Decorator vs Proxy vs Adapter? (all wrap one object, same shape, different intent)
|
+-- Does the wrapper expose a DIFFERENT interface than the wrappee?
|     YES -> Adapter (convert interface A to interface B).
|
+-- Does the wrapper control ACCESS to the wrappee (lazy, remote, guard, cache-as-stand-in)?
|     YES -> Proxy (same interface, governs IF/WHEN the real call happens).
|
+-- Does the wrapper ADD responsibilities while forwarding the real call?
      YES -> Decorator (same interface, augments WHAT happens around the call).
```

## Structure

- **Component** -> `interface INotifier` (or an `abstract` class): the operation both the
  core object and every decorator implement, so they are interchangeable.
- **ConcreteComponent** -> a `sealed class` doing the real base work.
- **Decorator** -> an `abstract class` that *holds a Component* (`INotifier inner`) and, by
  default, forwards every call to it. It is the base for all concrete decorators.
- **ConcreteDecorator** -> a `sealed class` that overrides the operation to add behavior
  *before*, *after*, or *around* the forwarded call to `inner`.
- **Client** -> constructs the stack (`new B(new A(new Core()))`) and depends only on
  `INotifier`, unaware of how deep the wrap goes.

## Patterns

### 1. Classic GoF Decorator (abstract Decorator base)

The classic form uses an abstract `Decorator` that stores the wrapped `Component` and
forwards to it; each `ConcreteDecorator` adds work around the forwarded call.

```csharp
// Component: the shared contract.
public interface INotifier
{
    void Send(string message);
}

// ConcreteComponent: the core behavior.
public sealed class EmailNotifier : INotifier
{
    public void Send(string message) => Console.WriteLine($"Email: {message}");
}

// Decorator: abstract base that wraps a Component and forwards by default.
public abstract class NotifierDecorator(INotifier inner) : INotifier
{
    protected INotifier Inner { get; } = inner;
    public virtual void Send(string message) => Inner.Send(message);
}

// ConcreteDecorator: adds behavior around the forwarded call.
public sealed class SmsNotifier(INotifier inner) : NotifierDecorator(inner)
{
    public override void Send(string message)
    {
        base.Send(message);                       // forward to the wrapped component
        Console.WriteLine($"SMS: {message}");     // added responsibility
    }
}

public sealed class SlackNotifier(INotifier inner) : NotifierDecorator(inner)
{
    public override void Send(string message)
    {
        base.Send(message);
        Console.WriteLine($"Slack: {message}");
    }
}
```

```csharp
// Client builds the stack; it only ever sees INotifier.
INotifier notifier = new SlackNotifier(new SmsNotifier(new EmailNotifier()));
notifier.Send("Build passed");
// Email: Build passed
// SMS: Build passed
// Slack: Build passed
```

### 2. Stacking decorators and order sensitivity

Each decorator wraps the previous one, so the wrap order determines the call order. Where a
decorator transforms the data (encode, compress, encrypt) the order changes the *result*,
not just the logging sequence — so order is part of the contract.

```csharp
public interface IText { string Render(); }

public sealed class PlainText(string value) : IText
{
    public string Render() => value;
}

public abstract class TextDecorator(IText inner) : IText
{
    protected IText Inner { get; } = inner;
    public abstract string Render();
}

public sealed class Upper(IText inner) : TextDecorator(inner)
{
    public override string Render() => Inner.Render().ToUpperInvariant();
}

public sealed class Exclaim(IText inner) : TextDecorator(inner)
{
    public override string Render() => Inner.Render() + "!";
}
```

```csharp
IText a = new Exclaim(new Upper(new PlainText("hi")));   // Upper runs first
IText b = new Upper(new Exclaim(new PlainText("hi")));   // Exclaim runs first
Console.WriteLine(a.Render()); // HI!
Console.WriteLine(b.Render()); // HI!  -> here same, but Upper("hi!") == "HI!"
// For transforms like compress-then-encrypt vs encrypt-then-compress, order is critical.
```

ALWAYS document the intended wrap order for transforming decorators (e.g. compress *then*
encrypt on write; decrypt *then* decompress on read).

### 3. Decorator vs inheritance (why runtime composition wins)

Subclassing fixes behavior at compile time and combinations multiply: features {Log, Cache,
Retry} as subclasses force `LogRepo`, `CacheRepo`, `LogCacheRepo`, `RetryCacheRepo`, ... —
the N×M class explosion. Decorators compose the same features at runtime from one class each.

```csharp
// NEVER: a subclass per combination (explodes combinatorially).
// public class LoggingCachingRetryingRepository : Repository { ... }

// PREFER: one decorator per concern, composed at runtime.
IRepository repo =
    new RetryRepository(
        new CachingRepository(
            new LoggingRepository(
                new SqlRepository())));   // pick exactly the layers you want, in order
```

You can also enable a decorator conditionally (`if (config.UseCache) repo = new CachingRepository(repo);`)
— impossible with a fixed inheritance chain.

### 4. Decorator vs Proxy vs Adapter (same shape, different intent)

All three wrap one object. The difference is intent, not structure:

```csharp
// Adapter: CHANGES the interface (incompatible -> expected).
public sealed class StripeAdapter(StripeClient client) : IPaymentGateway
{
    public void Charge(decimal amount) => client.CreatePayment((long)(amount * 100));
}

// Proxy: SAME interface, controls ACCESS (here: lazy creation of the real subject).
public sealed class LazyImageProxy(string path) : IImage
{
    private RealImage? _real;
    public void Display() => (_real ??= new RealImage(path)).Display();
}

// Decorator: SAME interface, ADDS behavior around the real call.
public sealed class BorderedImage(IImage inner) : IImage
{
    public void Display() { Console.WriteLine("[border]"); inner.Display(); }
}
```

Rule of thumb: Adapter makes things *work together*, Proxy controls *whether/when* the real
call runs, Decorator augments *what happens around* a call that always runs.

### 5. Idiomatic .NET: registering decorators in DI (manual factory wrap)

The framework `IServiceCollection` has no built-in decorate method, so register the inner
type, then resolve it inside a factory and wrap it. The consumer injects `IGreetingService`
and is oblivious to the layering.

```csharp
using Microsoft.Extensions.DependencyInjection;

public interface IGreetingService { string Greet(string name); }

public sealed class GreetingService : IGreetingService
{
    public string Greet(string name) => $"Hello, {name}";
}

public sealed class LoggingGreetingService(IGreetingService inner) : IGreetingService
{
    public string Greet(string name)
    {
        Console.WriteLine($"[log] Greet({name})");
        return inner.Greet(name);
    }
}

var services = new ServiceCollection();
services.AddSingleton<GreetingService>();                 // register the concrete inner
services.AddSingleton<IGreetingService>(sp =>             // factory wraps it
    new LoggingGreetingService(sp.GetRequiredService<GreetingService>()));
```

### 6. Idiomatic .NET: Scrutor `.Decorate<>()`

The Scrutor NuGet package adds `Decorate<TService, TDecorator>()`, which wraps whatever is
already registered for `TService` — clean, order-explicit, and composable. Call it once per
layer; the last `Decorate` call is the outermost wrapper.

```csharp
using Microsoft.Extensions.DependencyInjection;
using Scrutor; // dotnet add package Scrutor

var services = new ServiceCollection();
services.AddSingleton<IGreetingService, GreetingService>();   // the ConcreteComponent
services.Decorate<IGreetingService, LoggingGreetingService>();// wrap with logging
// services.Decorate<IGreetingService, CachingGreetingService>(); // outermost if added last

var provider = services.BuildServiceProvider();
var svc = provider.GetRequiredService<IGreetingService>();    // a LoggingGreetingService
Console.WriteLine(svc.Greet("Ada"));
// [log] Greet(Ada)
// Hello, Ada
```

PREFER Scrutor when you have several layers or want decoration to be declarative; use the
manual factory wrap for a single layer or when you cannot add the dependency.

## .NET in the wild

- **`System.IO.Stream` chains**: `BufferedStream`, `GZipStream`, `CryptoStream`, and
  `StreamReader`/`StreamWriter` all wrap an inner `Stream` and add buffering, compression,
  encryption, or text encoding — the canonical BCL Decorator. `new CryptoStream(new GZipStream(new FileStream(...)))`
  layers encryption over compression over file IO, and read order mirrors the inverse.
- **ASP.NET Core middleware pipeline**: each middleware wraps the next `RequestDelegate`,
  adding behavior before/after `await next(context)` — a Decorator chain over the request
  handler (closely related to Chain of Responsibility).
- **Decorated cache/repository services**: wrapping `IDistributedCache` or a repository with
  logging, caching, or retry decorators is the standard way to apply cross-cutting concerns
  without touching the core implementation, typically wired with Scrutor `.Decorate<>()`.
- **`DelegatingHandler` in `HttpClient`**: each handler wraps the inner handler and augments
  the request/response (auth headers, retries, logging) — Decorator over the message pipeline.

## Anti-patterns (summary)

- NEVER let a decorator change the interface — that is an Adapter; a Decorator MUST stay
  transparent so clients keep depending only on the Component type.
- NEVER use a Decorator to control access/lifecycle (lazy init, remoting, guarding) — that
  intent is Proxy; mislabeling it hides the real responsibility.
- NEVER forget to forward to the inner component (call `base`/`Inner`), or you silently drop
  the core behavior and break transparency.
- NEVER subclass-per-combination to get feature mixes — that is the explosion Decorator
  exists to remove.
- NEVER ignore wrap order for transforming decorators (compress/encrypt) — the order is part
  of the contract and the wrong order corrupts data.
- NEVER store mutable shared state in a decorator that the chain assumes is per-call — a
  pooled/singleton decorator with instance state causes data bleed across requests.
- NEVER stack so many decorators that the call path is unreadable; collapse trivial layers.

Full detail with WRONG/FIX code in `references/anti-patterns.md`.

## Cross-references

- `dotnet-pattern-structural-proxy` — same wrapper shape, but controls access to the subject
  rather than adding behavior.
- `dotnet-pattern-structural-adapter` — same wrapper shape, but converts one interface into
  another instead of keeping it identical.
- `dotnet-pattern-structural-composite` — Decorator is a degenerate Composite with a single
  child; both rely on recursive wrapping/containment.
- `dotnet-pattern-behavioral-chain-of-responsibility` — a related chain of wrappers where each
  link may stop the call; ASP.NET Core middleware blends both.
- `dotnet-pattern-core-overview` — the catalog and how the structural patterns relate.

## Sources

- DotNetTutorials, Decorator Design Pattern in C#:
  https://dotnettutorials.net/lesson/decorator-design-pattern/
- Microsoft Learn, `System.IO.Stream`:
  https://learn.microsoft.com/dotnet/api/system.io.stream
- Microsoft Learn, `System.Security.Cryptography.CryptoStream`:
  https://learn.microsoft.com/dotnet/api/system.security.cryptography.cryptostream
- Microsoft Learn, ASP.NET Core Middleware:
  https://learn.microsoft.com/aspnet/core/fundamentals/middleware/
- Microsoft Learn, Dependency injection in .NET:
  https://learn.microsoft.com/dotnet/core/extensions/dependency-injection

Verified 2026-06-20.
