---
name: dotnet-pattern-creational-singleton
description: >
  Use when you need exactly one shared instance of a class for the lifetime of a
  process and a single global access point to it, e.g. "I want one configuration
  object", "I need a single shared cache/connection-pool/logger", or "how do I stop
  more than one of this being created". Prevents the global-mutable-god-object trap,
  broken naive lazy initialization (the double-checked-locking race), and confusing
  Singleton with a static class. Covers Singleton basics, thread-safe variants (lock,
  double-checked locking with volatile, Lazy<T>, static-readonly/static-constructor),
  lazy vs eager loading, Singleton vs static class, why the class is sealed, and the
  modern "register as a DI singleton instead" approach. Targets C# 13 / .NET 10.
  Keywords: singleton, single instance, one instance only, global access point,
  private constructor static instance, thread-safe singleton, double-checked locking,
  Lazy<T> singleton, eager vs lazy initialization, singleton vs static class,
  why is singleton sealed, AddSingleton, DI singleton, shared instance,
  how do I ensure only one object is ever created.
license: MIT
compatibility: "Designed for Claude Code. C# 13 / .NET 10 examples."
metadata:
  author: Systonova
  version: "1.0"
---

# Singleton Design Pattern

Ensure a class has only one instance, and provide a global point of access to it.

## Quick Reference

| Role (GoF) | C# construct |
| --- | --- |
| Singleton | A `sealed` class with a `private` constructor |
| Unique instance | A `private static` field holding the one instance |
| Global access point | A `public static` property/method returning that instance |
| Modern access point | A DI container registration via `services.AddSingleton<T>()` |

| Use when | Avoid when |
| --- | --- |
| Exactly one instance must coordinate a shared resource (config, cache, ID generator) | The "one instance" rule is just convenience — prefer DI lifetime instead |
| You need controlled, possibly lazy, creation with a single access point | The object holds mutable per-request/per-user state (use Scoped/Transient) |
| The instance is effectively immutable or internally thread-safe | You need to unit-test code in isolation against a fake (static access blocks mocking) |
| You are inside a library that cannot assume a DI container exists | A DI container is available — register it as a singleton instead |

## Decision Tree

```
Should I use Singleton here?
├─ Is a DI container (IServiceCollection) available?
│  └─ YES → Register a normal class with services.AddSingleton<T>().
│           Do NOT hand-roll the GoF static-instance form. (Modern default.)
├─ Am I writing a library with no DI assumption, and one instance is a HARD
│  invariant (not just convenience)?
│  └─ YES → Hand-roll a Singleton. Prefer Lazy<T> or static readonly.
├─ Is the instance stateless (only methods, no fields)?
│  └─ Consider a static class instead — but you lose interfaces, DI, and lazy init.
└─ Does it hold mutable state shared across threads/requests?
   └─ STOP. This is likely a global-mutable-state anti-pattern. Rethink ownership.

Singleton vs Static class?
├─ Need to implement an interface / be polymorphic / be mocked? → Singleton.
├─ Need lazy (on-first-use) initialization?                     → Singleton.
├─ Need to pass the instance as a dependency / argument?        → Singleton.
└─ Pure stateless utility helpers, no instance identity needed? → Static class.
```

## Structure

- Singleton (role) → a `sealed class Foo` whose constructor is `private`.
- Unique-instance field (role) → `private static Foo? _instance` or `Lazy<Foo>`.
- Access point (role) → `public static Foo Instance { get; }`.
- Client (role) → calls `Foo.Instance`, never `new Foo()` (it cannot — the ctor is private).

The constructor is private so no caller can create a second instance. The class is
`sealed` so no subclass can add a second construction path (see Pattern 7).

## Patterns

### 1. Classic Singleton (GoF, NOT thread-safe)

The textbook form: private constructor, static field, static access point with naive
lazy initialization. Shown for understanding only — it is broken under concurrency.

```csharp
public sealed class AppConfig
{
    private static AppConfig? _instance;

    private AppConfig() => LoadedAt = DateTime.UtcNow;

    public DateTime LoadedAt { get; }

    public static AppConfig Instance
    {
        get
        {
            // RACE: two threads can both see null and both run the constructor.
            _instance ??= new AppConfig();
            return _instance;
        }
    }
}
```

NEVER ship Pattern 1. Under two concurrent first-callers, both can observe `_instance`
as null and each construct a separate object, violating the single-instance invariant.

### 2. Thread-safe Singleton with `lock`

Serialize access so only one thread can run the construction check at a time.

```csharp
public sealed class AppConfig
{
    private static AppConfig? _instance;
    private static readonly object _gate = new();

    private AppConfig() { }

    public static AppConfig Instance
    {
        get
        {
            lock (_gate)
            {
                return _instance ??= new AppConfig();
            }
        }
    }
}
```

Correct, but every single access takes the lock even after the instance exists. That
is needless contention on a hot path. Pattern 3 fixes the cost.

### 3. Double-checked locking (and why `volatile` matters)

Check without the lock first; only lock when the instance is still null. The field is
`volatile` so the write that publishes the new instance is not reordered before its
constructor finishes — without it another thread could read a non-null reference to a
partially constructed object on a weak memory model.

```csharp
public sealed class AppConfig
{
    private static volatile AppConfig? _instance;
    private static readonly object _gate = new();

    private AppConfig() { }

    public static AppConfig Instance
    {
        get
        {
            if (_instance is null)            // 1st check: no lock, fast path
            {
                lock (_gate)
                {
                    if (_instance is null)    // 2nd check: inside lock, authoritative
                    {
                        _instance = new AppConfig();
                    }
                }
            }
            return _instance;
        }
    }
}
```

This works, but it is fiddly and easy to get subtly wrong. In real .NET code prefer
Pattern 4 or 5, which delegate the correctness to the runtime.

### 4. `Lazy<T>` Singleton (recommended hand-rolled approach)

`Lazy<T>` gives you thread-safe, lazy, one-time initialization with no hand-written
locking. Its default `LazyThreadSafetyMode.ExecutionAndPublication` guarantees the
factory runs at most once even under concurrent first access.

```csharp
public sealed class AppConfig
{
    private static readonly Lazy<AppConfig> _lazy = new(() => new AppConfig());

    private AppConfig() { }

    public static AppConfig Instance => _lazy.Value;
}
```

ALWAYS prefer this over hand-rolled double-checked locking when you must hand-roll a
Singleton: it is correct by construction and reads clearly.

### 5. Eager Singleton via `static readonly` / static constructor

The CLR guarantees a type's static initializer runs exactly once, before first use,
in a thread-safe way. So a `static readonly` field IS a correct Singleton with zero
locking code.

```csharp
public sealed class AppConfig
{
    // CLR initializes this once, thread-safely, on first type use.
    public static AppConfig Instance { get; } = new();

    private AppConfig() { }
}
```

Adding an explicit (even empty) static constructor changes WHEN initialization runs:
without one the runtime may use `beforefieldinit` and initialize earlier/lazily at its
discretion; with one, initialization is deferred until the type is actually touched.

```csharp
public sealed class AppConfig
{
    public static AppConfig Instance { get; } = new();
    private AppConfig() { }

    // Suppresses beforefieldinit: defers init until the type is first referenced.
    static AppConfig() { }
}
```

### 6. Lazy loading vs eager loading in Singleton

| | Eager (Pattern 5, `static readonly`) | Lazy (Pattern 4, `Lazy<T>`) |
| --- | --- | --- |
| When created | At/just before first use of the type | At first read of `Instance` |
| Thread safety | Guaranteed by the CLR | Guaranteed by `Lazy<T>` |
| Cost paid | Even if `Instance` is never read but the type is touched | Only if `Instance` is actually used |
| Best when | Construction is cheap and the instance is almost always needed | Construction is expensive and may be skipped |
| Exceptions | A throwing initializer faults the type forever (`TypeInitializationException`) | A throwing factory rethrows the cached exception (in the default mode) |

Choose eager for cheap, always-needed objects; choose lazy when creation is costly and
might never happen.

### 7. Why the Singleton class is `sealed`

Mark the Singleton `sealed`. If it could be subclassed, a derived class introduces a
second construction path that defeats the single-instance invariant:

```csharp
public class BadSingleton                       // NOT sealed
{
    protected BadSingleton() { }                // protected to allow the static factory
    public static BadSingleton Instance { get; } = new();
}

// A subclass can now exist alongside Instance — there are effectively two "the" objects.
public class SneakyDerived : BadSingleton { public SneakyDerived() { } }
```

A `protected` constructor is reachable by subclasses, and a nested derived class can
even reach a `private` one. `sealed` closes both holes: no subclass, no second path.
ALWAYS declare a hand-rolled Singleton `sealed`.

### 8. Modern .NET default: register as a DI singleton

In any app with `Microsoft.Extensions.DependencyInjection` (ASP.NET Core, Worker, MAUI,
Generic Host), do NOT hand-roll the GoF form. Write an ordinary class, register it once
with `AddSingleton`, and inject it. The container owns the single instance and its
thread-safe lazy creation; consumers depend on an interface, so they stay testable.

```csharp
public interface IAppConfig { DateTime LoadedAt { get; } }

public sealed class AppConfig : IAppConfig            // ordinary class, public ctor
{
    public DateTime LoadedAt { get; } = DateTime.UtcNow;
}

var services = new ServiceCollection();
services.AddSingleton<IAppConfig, AppConfig>();       // one instance per container
var provider = services.BuildServiceProvider();

// Injected anywhere; same instance every resolution.
IAppConfig a = provider.GetRequiredService<IAppConfig>();
IAppConfig b = provider.GetRequiredService<IAppConfig>();
// ReferenceEquals(a, b) == true
```

Why this is preferred over the static-instance form:

- Testable and mockable: consumers depend on `IAppConfig`, so a test injects a fake.
  The static `AppConfig.Instance` form hard-wires a global and cannot be substituted.
- No hidden global access: dependencies are explicit constructor parameters, not a
  reach-out to a static property buried inside a method.
- Lifetime is policy, not code: switching to Scoped/Transient is a one-line change, not
  a rewrite of construction plumbing.
- The container already provides thread-safe, lazy, single creation — you write none.

This is the modern default. Reserve the hand-rolled Singleton for library code that
cannot assume a container, and even then keep it stateless or internally immutable.

## .NET in the wild

- `services.AddSingleton<T>()` — the container holds one instance for the app lifetime;
  the framework-blessed way to "do Singleton" in modern .NET.
- `Lazy<T>` — the BCL primitive for thread-safe, one-time, lazy initialization that
  Pattern 4 builds on.
- `HttpClient` — designed to be created once and shared (long-lived) rather than per
  call; treating it as a Singleton (or via `IHttpClientFactory`) avoids socket
  exhaustion.
- `ArrayPool<T>.Shared` — a process-wide shared pool exposed as a single static
  instance: a Singleton-style global access point in the BCL.
- `Console.Out` — a single shared `TextWriter` for the process's standard output, a
  classic global-access-point Singleton.

## Anti-patterns (summary)

- NEVER ship the naive `_instance ??= new()` form in concurrent code — it can construct
  two instances (the lazy-init race).
- NEVER omit `volatile` if you hand-write double-checked locking — the publish write can
  be reordered, exposing a half-built object.
- NEVER leave the Singleton non-`sealed` — a subclass or nested class defeats the single
  instance.
- NEVER use a Singleton as a global mutable god-object — shared mutable state across
  threads/requests is a bug magnet; prefer DI with the right lifetime.
- NEVER reach for a static class when you need interfaces, lazy init, DI, or mockability.
- NEVER hand-roll the GoF static-instance form when a DI container is available — use
  `AddSingleton` so the type stays injectable and testable.
- NEVER store per-request/per-user data on a Singleton — that data leaks across requests.

See `references/anti-patterns.md` for symptoms, wrong code, the .NET reason, and fixes.

## Cross-references

- dotnet-pattern-architectural-dependency-injection — the modern replacement: register
  the type with `AddSingleton` and inject it instead of hand-rolling global access.
- dotnet-pattern-core-overview — where Singleton sits among the creational patterns.

## Sources

- DotNetTutorials, "Singleton Design Pattern in C#":
  https://dotnettutorials.net/lesson/singleton-design-pattern/
- DotNetTutorials, "Thread Safe Singleton Design Pattern in C#":
  https://dotnettutorials.net/lesson/thread-safe-singleton-design-pattern/
- DotNetTutorials, "Singleton Design Pattern Real-Time Example":
  https://dotnettutorials.net/lesson/singleton-design-pattern-real-time-example/
- DotNetTutorials, "Singleton vs Static Class in C#":
  https://dotnettutorials.net/lesson/singleton-vs-static-class-in-csharp/
- Microsoft Learn, `Lazy<T>`: https://learn.microsoft.com/dotnet/api/system.lazy-1
- Microsoft Learn, `LazyThreadSafetyMode`:
  https://learn.microsoft.com/dotnet/api/system.threading.lazythreadsafetymode
- Microsoft Learn, `volatile` keyword:
  https://learn.microsoft.com/dotnet/csharp/language-reference/keywords/volatile
- Microsoft Learn, Dependency injection service lifetimes (`AddSingleton`):
  https://learn.microsoft.com/dotnet/core/extensions/dependency-injection
- Microsoft Learn, `HttpClient` guidelines:
  https://learn.microsoft.com/dotnet/fundamentals/networking/http/httpclient-guidelines
- Microsoft Learn, `ArrayPool<T>`:
  https://learn.microsoft.com/dotnet/api/system.buffers.arraypool-1

Verified 2026-06-20.
